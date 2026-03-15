# Developer Architecture and Extensibility

[Back to Home](Home)

## High-Level Execution Flow

### Process entrypoint

1. `main` builds `ProgramConfig` from arguments.
2. Logger is configured.
3. Branch:
   - `ipc == serve` -> `run_server(config)`
   - otherwise -> `run_cli_analysis(config)`

### CLI path (`run_cli_analysis`)

1. Resolve source files (`resolveSourceFiles`).
2. Instantiate `ToolInvoker` (thread pool size from hardware concurrency).
3. Execute selected groups:
   - static group
   - dynamic group
   - specific invoked tools

### Server path (`run_server` + HTTP layer)

1. Build `HttpServer` with `ApiHandler`.
2. Receive `POST /api` JSON requests.
3. Build request config and run same internal tool orchestration.
4. Return structured result + captured per-tool outputs.

## Core Architectural Patterns (Current Design)

- Strategy pattern:
  - `IAnalysisTool` for pluggable analysis tool implementations
  - `IpcStrategy` for output transport modes
- Factory pattern:
  - `ProcessFactory` selects platform process implementation
  - parser factory selects CLI backend (`CLI11` vs `getopt`)
- Template Method style:
  - `Process::execute()` enforces `prepare -> run -> cleanup`

### Why this approach

- Tools are integrated independently, without coupling each tool to global orchestration code.
- Orchestration remains centralized (`ToolInvoker`), while tool behavior remains localized.
- Process execution and IPC are replaceable without changing tool interfaces.

## Tool Scheduling Model (`ToolInvoker`)

- Registers all known tools in constructor.
- Maintains two default groups:
  - static tools
  - dynamic tools
- Supports two execution modes:
  - deferred/sequential (`std::launch::deferred`)
  - async parallel (`std::launch::async`) using internal thread pool

### Per-file vs batch

- Default tools run per file via `execute(file, config)`.
- Tools may opt into batch execution by overriding:
  - `supportsBatchExecution() -> true`
  - `executeBatch(files, config)`
- Current batch-enabled tool: `ctrace_stack_analyzer`.

### Exclusive capture rule

- `ctrace_stack_analyzer` is marked as requiring exclusive process capture.
- When mixed with other tools in async mode, non-exclusive tools run first in parallel, then exclusive tool runs separately.

### Diagnostics summary pipeline

- `IAnalysisTool` exposes optional `lastDiagnosticsSummary()`.
- `ToolInvoker` logs summary per tool after execution.

## IPC and Output Capture

- `standardIO`: tool output printed to console.
- `socket`: `UnixSocketStrategy` forwards tool output to UNIX socket.
- `serve`: HTTP server mode; analysis requests normalize internal IPC to `standardIO` and capture outputs into per-tool buffers for JSON response.

Captured line format:

- `stream`: `stdout` or `stderr`
- `message`: raw string, or parsed JSON when valid JSON text

## Extending with a New Tool (Checklist)

1. Implement a new class deriving `IAnalysisTool` (or `AnalysisToolBase`).
2. Implement at minimum:
   - `execute(const std::string&, ProgramConfig) const`
   - `name() const`
3. Optional but recommended:
   - `supportsBatchExecution()` / `executeBatch()` if tool handles multi-file input efficiently
   - `lastDiagnosticsSummary()` if structured severity counters are available
4. Register the tool in `ToolInvoker` constructor (`registerTool("tool_name", ...)`).
5. Add tool name to static or dynamic default list if needed.
6. Wire CLI mapping for `--invoke` in `ConfigProcessor` if it must be invokable by name from CLI parsing logic.
7. Validate behavior through:
   - CLI (`--invoke tool_name`)
   - HTTP API (`params.invoke`)
8. Update wiki pages (CLI + Architecture) so behavior remains discoverable.

## Current Architecture Caveats

- Some tool launcher paths are environment-specific/hardcoded.
- CLI parser/help text has known mismatches for some options.
- Unknown `--invoke` names are filtered in CLI mapping, while API can pass unknown names to runtime (reported as unknown at execution stage).

[Back to Home](Home)
