# MCP Servers Using Docker

This folder documents how to run MCP servers inside Docker containers.

## Prerequisites

- Docker installed
- Docker daemon running

Verify:

```bash
docker --version
docker compose version
```

docker_MCP_Servers/
├── main.py (or server.js)
├── requirements.txt (or package.json)
├── Dockerfile
├── docker-compose.yml   # optional
└── .env                 # optional (local only)


Step-by-step workflow
Add your MCP server source code in this folder.
Create a Dockerfile.
Build the Docker image.
Run the container.
Connect your MCP client/host to the server transport (stdio or http).
Validate with tools/list and one tools/call.

## Python MCP server example

FROM python:3.12-slim

WORKDIR /app
COPY . /app

RUN pip install --no-cache-dir -r requirements.txt

CMD ["python", "main.py"]



cd /Users/jojo/Downloads/mcp/Complete-Model-Context-Protocol-MCP-Bootcamp/docker_MCP_Servers
docker build -t mcp-server:latest .



docker run --rm -it --name mcp-server mcp-server:latest

Run with environment variables
docker run --rm -it --name mcp-server \
  -e GEMINI_API_KEY=your_key_here \
  mcp-server:latest

Optional: Docker Compose
Create docker-compose.yml:

services:
  mcp-server:
    image: mcp-server:latest
    container_name: mcp-server
    stdin_open: true
    tty: true
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}

docker compose up --build


docker compose down

Troubleshooting
Container exits immediately: check CMD/entrypoint and server logs.
Dependency install errors: verify requirements.txt or package.json.
Missing env vars: pass with -e or .env.
Client connection issues: confirm server/client transport match.
Permission issues: ensure Docker daemon is running and accessible.
