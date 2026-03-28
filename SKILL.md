---
name: jdbg
description: Debug Java applications using the jdbg scriptable CLI debugger - set breakpoints, inspect variables, evaluate expressions, control execution, and automate debugging workflows
---

# Java Debugging with JDBG

JDBG is a non-interactive, scriptable Java debugger CLI. Each debugging operation is a standalone command — no interactive REPL. It is designed for automation, scripting, and agent-driven debugging workflows.

Architecture: `CLI (Rust) --[gRPC]--> Server (Java) --[JDI]--> Target JVM`

## Prerequisites

- JDBG installed (`jdbg` binary on PATH)
- Java 17+ (for the server)
- Target JVM started with JDWP debugging enabled:
  ```bash
  java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:8000 -jar app.jar
  ```

## Session Lifecycle

```bash
# 1. Start the JDBG server (runs in background)
jdbg server start

# 2. Attach to a running JVM
jdbg session attach --host localhost --port 8000 --name myapp

# 3. ... perform debugging operations ...

# 4. Detach when done (application continues running)
jdbg session detach

# 5. Stop the server
jdbg server stop
```

Server management:
- `jdbg server start` — start the gRPC server
- `jdbg server stop` — stop the server
- `jdbg server status` — check if server is running

Session management:
- `jdbg session attach --host <HOST> --port <PORT> --name <NAME>` — attach to remote JVM
- `jdbg session attach-pid --pid <PID> --name <NAME>` — attach to local JVM by PID
- `jdbg session detach` — detach from current session
- `jdbg session list` — list active sessions
- `jdbg session select --name <NAME>` — switch active session
- `jdbg session rename --name <NEW_NAME>` — rename current session
- `jdbg session info` — show session details

## Status

```bash
jdbg status
```

Shows JVM state, suspended threads, and active breakpoints at a glance.

## Breakpoints

```bash
# Line breakpoint
jdbg bp add --class com.example.MyService --line 42

# Method breakpoint
jdbg bp add --class com.example.MyService --method processRequest

# Conditional breakpoint
jdbg bp add --class com.example.MyService --line 42 --condition "count > 10"

# Thread-specific breakpoint
jdbg bp add --class com.example.Worker --line 30 \
  --condition "Thread.currentThread().getName().equals(\"worker-1\")"

# List breakpoints
jdbg bp list

# Enable/disable
jdbg bp enable <BREAKPOINT_ID>
jdbg bp disable <BREAKPOINT_ID>

# Remove one or clear all
jdbg bp remove <BREAKPOINT_ID>
jdbg bp clear
```

Deferred breakpoints: if the class is not yet loaded, the breakpoint activates automatically when the class loads.

## Execution Control

```bash
# Resume all threads
jdbg exec continue

# Suspend all threads
jdbg exec suspend

# Resume all threads (same as continue but does not clear step requests)
jdbg exec resume

# Suspend/resume a specific thread
jdbg exec suspend --thread <THREAD_ID>
jdbg exec resume --thread <THREAD_ID>

# Stepping (operates on the selected thread)
jdbg exec step --over    # step over (default)
jdbg exec step --into    # step into method calls
jdbg exec step --out     # step out of current method

# Step a specific thread
jdbg exec step --into --thread <THREAD_ID>
```

## Threads

```bash
# List all threads with state (RUNNING, SLEEPING, MONITOR, WAIT)
jdbg thread list

# Select a thread for subsequent commands
jdbg thread select --id <THREAD_ID>

# Suspend/resume individual threads
jdbg thread suspend --id <THREAD_ID>
jdbg thread resume --id <THREAD_ID>
```

## Stack Frames

```bash
# List frames for selected thread
jdbg frame list

# Select a frame (0 = top of stack)
jdbg frame select --index <INDEX>

# Show frame details
jdbg frame info
```

## Variables

Requires a suspended thread. Variable kinds: `[this]`, `[argument]`, `[local]`, `[field]`, `[static]`.

```bash
# List all variables in current frame
jdbg var list

# List variables in a specific thread/frame
jdbg var list --thread <THREAD_ID> --frame <INDEX>

# Get a specific variable
jdbg var get count

# Set a variable
jdbg var set count 100
jdbg var set name "Jane"
jdbg var set obj null
```

## Expression Evaluation

Requires a suspended thread. Method invocations require breakpoint suspension.

```bash
# Variables and fields
jdbg eval count
jdbg eval "this.name"
jdbg eval "person.address.city"

# Method calls
jdbg eval "list.size()"
jdbg eval "str.substring(0, 5)"
jdbg eval "name.toUpperCase()"

# Static methods and fields
jdbg eval "java.lang.Math.sqrt(4.0)"
jdbg eval "Integer.parseInt(\"123\")"
jdbg eval "java.lang.Integer.MAX_VALUE"

# Arithmetic and comparisons
jdbg eval "a + b"
jdbg eval "price * quantity * (1 + taxRate)"
jdbg eval "x > 0 && y > 0"

# Object creation
jdbg eval "new StringBuilder()"
jdbg eval "new String(\"hello\")"

# Type operations
jdbg eval "(int) value"
jdbg eval "obj instanceof String"

# Array access
jdbg eval "arr[0]"
jdbg eval "matrix[i][j]"

# String concatenation
jdbg eval '"Hello, " + name'
```

## Exception Breakpoints

```bash
# Break on a specific exception
jdbg exception catch java.lang.NullPointerException

# Break only on uncaught exceptions
jdbg exception catch java.lang.RuntimeException --caught=false

# Break on all exceptions
jdbg exception catch java.lang.Throwable

# List active exception breakpoints
jdbg exception list

# Remove an exception breakpoint
jdbg exception ignore <ID>
```

## Events

Events (breakpoint hits, exceptions, step completions, thread starts/deaths, VM death/disconnect) are buffered on the server.

```bash
# Wait for a breakpoint hit (blocks up to timeout)
jdbg events wait -t breakpoint --timeout 30000

# Wait for any of multiple event types
jdbg events wait -t breakpoint -t exception --timeout 60000

# Poll buffered events (non-blocking)
jdbg events poll
jdbg events poll -t breakpoint -n 5

# Show event buffer info
jdbg events info

# Clear buffered events
jdbg events clear

# Stream events in real-time (blocks indefinitely)
jdbg events subscribe
```

Event types: `breakpoint`, `step`, `exception`, `thread_start`, `thread_death`, `vm_death`, `vm_disconnect`.

## JSON Output

Use `-f json` or `--json` for machine-readable output on any command. Parse with `jq`:

```bash
# Get suspended threads at breakpoints
jdbg -f json status | jq '.suspended_threads[] | select(.at_breakpoint)'

# Get session state
jdbg -f json status | jq -r '.data.state'

# List variable names and values
jdbg -f json var list | jq '.data[] | {name, type, value}'

# Get breakpoint details
jdbg -f json bp list | jq '.data[] | {id, location: .location_string, hits: .hit_count}'

# Get thread IDs of suspended threads
jdbg -f json thread list | jq -r '.data[] | select(.suspended) | .id'
```

## Common Debugging Workflows

### Find a bug

1. Set breakpoint at suspected entry point:
   ```bash
   jdbg bp add --class com.example.UserController --method createUser
   ```
2. Trigger the bug, then wait:
   ```bash
   jdbg events wait -t breakpoint --timeout 30000
   ```
3. Inspect inputs, step through code:
   ```bash
   jdbg var list
   jdbg exec step --into
   jdbg var list
   ```
4. Catch exceptions to find where things go wrong:
   ```bash
   jdbg exception catch java.lang.NullPointerException
   jdbg exec continue
   jdbg events wait -t exception --timeout 60000
   jdbg frame list
   jdbg var list
   ```

### Debug multi-threaded code

1. List threads and identify threads of interest:
   ```bash
   jdbg thread list
   ```
2. Suspend all, inspect each thread:
   ```bash
   jdbg exec suspend
   jdbg thread select --id 1
   jdbg frame list
   jdbg var list
   jdbg thread select --id 2
   jdbg frame list
   ```
3. Look for deadlocks: threads stuck in MONITOR state waiting for locks held by each other.

### Automate data collection

```bash
jdbg bp add --class com.example.Service --line 42
jdbg exec continue
jdbg events wait -t breakpoint --timeout 30000
jdbg -f json status > snapshot-status.json
jdbg -f json frame list > snapshot-frames.json
jdbg -f json var list > snapshot-vars.json
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `JDBG_SERVER` | Server address | `tcp://127.0.0.1:5005` |
| `JDBG_SERVER_JAR` | Path to server JAR | Auto-detected |
| `JAVA_HOME` | Java installation | Auto-detected |

## File Locations

| File | Location |
|------|----------|
| Server JAR | `~/.local/share/jdbg/jdbg-server.jar` |
| Server log | `~/.local/share/jdbg/server.log` |
| PID file | `$XDG_RUNTIME_DIR/jdbg-server.pid` |

## Important Notes

- The target JVM must be started with JDWP agent enabled before attaching
- Variable inspection and evaluation require suspended threads
- Method invocation in `eval` executes in the target JVM and may have side effects
- Deferred breakpoints resolve when the target class is loaded
- Always use `-f json` when parsing output programmatically
- Always clean up: detach sessions and stop the server when done
