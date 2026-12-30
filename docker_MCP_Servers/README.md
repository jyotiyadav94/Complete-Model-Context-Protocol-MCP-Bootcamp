# MCP Servers Using Docker

This folder documents how to run **Model Context Protocol (MCP) servers inside Docker containers**.

## Prerequisites

Make sure you have the following installed:

- Docker Desktop
- Docker CLI
- Docker Compose
- A running Docker daemon

### Verify Docker installation

Run these commands in your terminal:

```bash
docker --version
docker compose version
```

## Project Structure

Organize your project folder as follows:

```text
docker_MCP_Servers/
├── main.py                 # MCP server source code
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker image instructions
├── docker-compose.yml      # Optional Docker Compose configuration
└── .env                    # Optional environment variables (local only)
```

For Node.js MCP servers, use `server.js` and `package.json` instead.

## Step-by-Step Workflow

1. Add your MCP server source code to this folder.
2. Create a `Dockerfile`.
3. Build the Docker image.
4. Run the Docker container.
5. Connect your MCP client or host using the appropriate transport (STDIO or Streamable HTTP).
6. Validate the connection using `tools/list` and test execution using `tools/call`.

## 1. Create a Dockerfile

For a Python MCP server, create a file named `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . /app

RUN pip install --no-cache-dir -r requirements.txt

CMD ["python", "main.py"]
```

**Explanation:**

- `FROM`: Uses a lightweight Python 3.12 base image.
- `WORKDIR`: Sets `/app` as the working directory inside the container.
- `COPY`: Copies the project files into the container.
- `RUN`: Installs Python dependencies.
- `CMD`: Starts the MCP server when the container runs.

## 2. Build the Docker Image

Navigate to your project directory:

```bash
cd /Users/jojo/Downloads/mcp/Complete-Model-Context-Protocol-MCP-Bootcamp/docker_MCP_Servers
```

Build the Docker image:

```bash
docker build -t mcp-server:latest .
```

**Explanation:**

- `docker build`: Builds a Docker image.
- `-t`: Assigns a name and tag to the image.
- `mcp-server:latest`: Image name and tag.
- `.`: Uses the current directory as the build context.

## 3. Run the Docker Container

Run the container:

```bash
docker run --rm -it --name mcp-server mcp-server:latest
```

**Explanation:**

- `docker run`: Creates and starts a container.
- `--rm`: Automatically removes the container after it exits.
- `-it`: Enables interactive terminal input/output.
- `--name`: Assigns a container name.
- `mcp-server:latest`: Specifies the image to run.

## 4. Run with Environment Variables

If your MCP server requires environment variables, pass them when starting the container:

```bash
docker run --rm -it --name mcp-server \
  -e GEMINI_API_KEY=your_key_here \
  mcp-server:latest
```

**Security note:** Avoid putting real API keys directly into terminal commands or committing them to Git. Use a local `.env` file or another secure secrets-management method.

## 5. Optional: Docker Compose

Docker Compose makes it easier to configure and run containers.

Create a file named `docker-compose.yml`:

```yaml
services:
  mcp-server:
    image: mcp-server:latest
    container_name: mcp-server
    stdin_open: true
    tty: true
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
```

Start the service:

```bash
docker compose up --build
```

Stop the service:

```bash
docker compose down
```

Before starting, make sure `GEMINI_API_KEY` is available in your environment or defined in a local `.env` file.

## 6. Troubleshooting

| Problem | Possible solution |
|---|---|
| Container exits immediately | Check the `CMD`, entrypoint and server logs. |
| Dependency installation errors | Verify `requirements.txt` and package versions. |
| Missing environment variables | Pass variables using `-e` or a local `.env` file. |
| Client connection issues | Confirm that the MCP client and server use compatible transports. |
| Permission issues | Ensure Docker Desktop is running and the Docker daemon is accessible. |

Useful Docker commands:

```bash
# List running containers
docker ps

# List all containers
docker ps -a

# List Docker images
docker images

# View container logs
docker logs mcp-server

# Stop a running container
docker stop mcp-server
```

## Important: MCP Transport Considerations

An MCP server using **STDIO** communicates through standard input and output. It is generally launched as a subprocess by the MCP client.

For Docker-based STDIO communication, the client must launch the container and communicate through its standard input/output streams.

An MCP server using **Streamable HTTP** exposes an HTTP endpoint. The client connects to that endpoint over the network, so Docker port mapping and network configuration are required.

For example:

```bash
docker run -p 8000:8000 mcp-server:latest
```

The server must also be configured to listen on `0.0.0.0` inside the container.

**Remember:** Building a Docker image does not automatically make an MCP server accessible to an MCP client. The transport and connection configuration must also match.
