# terminal-server

A minimal Python MCP server that exposes a `run_command` tool for executing shell commands in a fixed workspace directory.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended)

## Project layout

- `main.py` – MCP server definition and `run_command` tool
- `src/terminal_server/__init__.py` – package entry function
- `pyproject.toml` – project metadata and dependencies

## Install

```bash
uv sync
```

## Run

Start the MCP server over stdio:

```bash
python main.py
```

## Flowchart: how this MCP server works

```mermaid
flowchart TD
    A[Developer starts server<br/>python main.py] --> B[FastMCP app created<br/>FastMCP('terminal')]
    B --> C[Server runs on stdio<br/>mcp.run transport=stdio]
    C --> D[MCP Host connects to server process]
    D --> E[Host discovers tools<br/>run_command]
    E --> F[User asks for terminal task in host UI]
    F --> G[Host sends tool call to MCP server]
    G --> H[run_command receives command string]
    H --> I[subprocess.run executes command<br/>cwd=~/mcp/workspace]
    I --> J{Command produced stdout?}
    J -->|Yes| K[Return stdout to host]
    J -->|No| L[Return stderr to host]
    I --> M[If exception occurs<br/>return error text]
    K --> N[Host shows tool result to user]
    L --> N
    M --> N
```

## Mermaid sequence diagram (Host ↔ Client/Server)

```mermaid
sequenceDiagram
    participant User
    participant Host as MCP Host (IDE/Client)
    participant Server as terminal-server (FastMCP)
    participant Shell as Local Shell

    User->>Host: Ask to run a terminal task
    Host->>Server: Start server process (stdio)
    Host->>Server: Discover tools
    Server-->>Host: run_command available
    Host->>Server: tool call: run_command(command)
    Server->>Shell: subprocess.run(command, cwd=~/mcp/workspace)
    alt success with stdout
        Shell-->>Server: stdout
        Server-->>Host: stdout
    else no stdout / stderr
        Shell-->>Server: stderr
        Server-->>Host: stderr
    else exception
        Server-->>Host: error text
    end
    Host-->>User: Show tool result
```

### Step-by-step flow

1. You create a custom MCP server in [main.py](/Users/jojo/Downloads/mcp/terminal_server/main.py) using `FastMCP("terminal")`.
2. You register a tool (`run_command`) with `@mcp.tool()`.
3. You start the server with `python main.py`.
4. The server begins listening over **stdio** via `mcp.run(transport="stdio")`.
5. An MCP host (for example, an IDE integration) launches/connects to this server process.
6. The MCP host discovers available tools and sees `run_command`.
7. A user request in the host leads to a tool invocation.
8. The host sends the tool call payload (including `command`) to your server.
9. `run_command` executes the shell command using `subprocess.run(...)` in `~/mcp/workspace`.
10. The server returns `stdout` if present; otherwise it returns `stderr`.
11. If execution throws an exception, the server returns the exception text.
12. The host receives that output and displays it back to the user.

## Tool behavior

`run_command(command: str) -> str`

- Executes the command with `subprocess.run(..., shell=True)`
- Runs inside this workspace by default:
  - `~/mcp/workspace`
- Returns stdout first, otherwise stderr

## Notes

- The package script `terminal-server` currently points to `terminal_server:main`, which prints a hello message from `src/terminal_server/__init__.py`.
- The MCP server implementation currently lives in `main.py`.