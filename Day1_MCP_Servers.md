# Model Context Protocol (MCP) | Course Notes

> Personal learning notes covering MCP fundamentals, its components, and how they communicate.

## Table of Contents
1. [Introduction](#1-introduction)
2. [Why MCP?](#2-why-mcp)
3. [Background: APIs and AI Applications](#3-background-apis-and-ai-applications)
4. [Important Components of MCP](#4-important-components-of-mcp)
5. [Communication Between MCP Components](#5-communication-between-mcp-components)
6. [MCP vs REST API](#6-mcp-vs-rest-api)
7. [Key Takeaways](#7-key-takeaways)
8. [Resources](#8-resources)

## 1. Introduction

**MCP (Model Context Protocol)** is an open protocol that standardizes how AI applications connect to external data sources, tools, and workflows.

Think of MCP as a **USB-C port for AI applications**: instead of building a different integration for every AI application and every tool, MCP provides a common interface.

For example, an AI assistant could use MCP to access a company knowledge base, query a database, or call an approved internal service.

**Important:** MCP is not itself an LLM or an AI agent. It is a protocol for connecting applications with context and capabilities.

## 2. Why MCP?

Without a common protocol, each AI application may need custom code to integrate with every external system. MCP helps make these integrations more reusable and consistent.

Benefits:
- **Standardization:** Common conventions for exposing tools and context.
- **Interoperability:** MCP-compatible clients can connect to MCP-compatible servers.
- **Modularity:** Add or replace integrations without redesigning the whole assistant.
- **Agent workflows:** Provide agents with structured access to tools and information.

MCP does **not** automatically make a tool safe or grant permissions. Authentication, authorization, user consent, and validation still matter.

## 3. Background: APIs and AI Applications

3. **Important components in MCP (Host/Client/Server) — Part 1**
   ![Important components in MCP part 1](<images/image.png (2).png>)

4. **Important components in MCP (servers and service providers) — Part 2**
   ![Important components in MCP part 2](<images/image.png (3).png>)

### Traditional client-server communication

In a typical REST API interaction:

1. A **client** sends an HTTP request to a **server**.
2. The server processes the request.
3. The server returns an HTTP response, often containing JSON.

```text
Client -- HTTP request (GET /courses) --> REST API server
Client <-- HTTP response (JSON) ------- REST API server
```

Common HTTP methods include `GET`, `POST`, `PUT`, and `DELETE`. An API may expose endpoints such as `/login`, `/courses`, or `/users`.

1. **MCP protocol idea with REST-style request/response basics**
   ![MCP protocol idea](<images/image.png.png>)

### Generative AI vs Agentic AI

2. **Generative AI vs Agentic AI application flow**
   ![Generative AI and Agentic AI](<images/image.png (1).png>)

| Generative AI application | Agentic AI application |
|---|---|
| Primarily generates an answer or content from input and context. | Uses a model to decide steps and potentially invoke tools. |
| May call predefined tools or APIs. | May coordinate multiple tool calls in a workflow. |
| Example: summarize a document. | Example: search documents, retrieve details, and draft a report. |

**Note:** These are not mutually exclusive categories. An agentic application often uses generative AI as its reasoning component. Frameworks such as LangGraph can help orchestrate agent workflows, but are not required to use MCP.

## 4. Important Components of MCP

5. **Communication between MCP components**
   ![Communication between MCP components](<images/image.png (4).png>)

MCP uses a **host-client-server architecture**.

| Component | Meaning | Example |
|---|---|---|
| **MCP Host** | AI application that manages the user experience and MCP connections. | An MCP-capable AI desktop app or IDE |
| **MCP Client** | Component inside the host that maintains a connection to one MCP server. | Client connection created by the host |
| **MCP Server** | Program that exposes tools, resources, or prompts through MCP. | Internal database MCP server |
| **Tools** | Executable operations the model/application can request. | `search_drawings(part_number)` |
| **Resources** | Data or content made available to clients. | A drawing specification or reference document |
| **Prompts** | Reusable prompt templates exposed by a server. | A drawing-analysis prompt |

### Host vs Client: the distinction

- The **host** is the application the user interacts with.
- The **client** is the protocol component that connects to a particular MCP server.
- One host can manage multiple clients, each connected to a different server.

```text
                 MCP HOST (AI application)
                  /                 \
             MCP Client A       MCP Client B
                  |                 |
             MCP Server A       MCP Server B
              (drawings)         (database)
```

## 5. Communication Between MCP Components

### Typical flow

1. A user asks the **host** a question.
2. The host determines which connected server capabilities are available and relevant.
3. The **MCP client** communicates with the selected **MCP server**.
4. The server executes an allowed tool or provides a resource/prompt.
5. The server sends a structured response to the client.
6. The host uses the result as context for the model's answer.

```text
User
  |
  v
MCP Host (AI assistant + model)
  |
  v
MCP Client
  |   MCP request
  v
MCP Server ----> External system / API / database
  ^                          |
  |       MCP result         |
  +--------------------------+
  |
  v
MCP Host -> Answer to user
```

The server may call an ordinary REST API behind the scenes. MCP standardizes the interaction between the MCP client and server; it does not replace every existing API.

### Protocol and transport

- **Message format:** MCP uses **JSON-RPC 2.0** messages for protocol communication.
- **Local communication:** **stdio** lets a host launch a local server process and exchange messages through standard input/output.
- **Remote communication:** **Streamable HTTP** supports client-server communication over HTTP.
- **Lifecycle:** Connections include initialization and capability negotiation before normal operations.
- **Discovery and invocation:** Clients can discover available tools and call them, subject to host policies and user permissions.

### Example: tool discovery and execution

A client can request the list of tools using the JSON-RPC method `tools/list`. If the server advertises a tool named `search_drawings`, the client may invoke it with `tools/call`:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "search_drawings",
    "arguments": { "part_number": "EXAMPLE-123" }
  }
}
```

*Illustrative request only. The tool name and part number are fictional; the server must actually expose the named tool for the call to work.*

## 6. MCP vs REST API

| REST API | MCP |
|---|---|
| General-purpose interface to application functionality or data. | Standardized protocol for exposing context and capabilities to AI applications. |
| Often uses HTTP endpoints and verbs such as `GET` and `POST`. | Uses JSON-RPC methods such as `tools/list` and `tools/call`. |
| Integrations are usually designed around a service-specific API. | Clients can discover server-provided tools, resources, and prompts. |
| Can be used by any kind of application. | Specifically designed for AI application integrations. |

**Relationship:** An MCP server can wrap an existing REST API. They are complementary, not direct replacements.

## 7. Key Takeaways

- **MCP = Model Context Protocol.**
- It standardizes connections between AI applications and external capabilities.
- The three architectural roles are **Host, Client, and Server**.
- MCP servers can expose **Tools, Resources, and Prompts**.
- Communication uses **JSON-RPC 2.0**, carried over transports such as **stdio** or **Streamable HTTP**.
- MCP supports agentic workflows, but does not itself decide what an agent should do.
- Security and access control remain essential when exposing tools or private data.

### Next topics to study

- Build a local MCP server using the Python or TypeScript SDK.
- Connect a host to a local server over stdio.
- Explore tool discovery (`tools/list`) and invocation (`tools/call`).
- Compare resources, prompts, and tools with hands-on examples.
- Learn remote server authentication and authorization.

## 8. Resources

- [Official MCP documentation](https://modelcontextprotocol.io/)
- [MCP introduction](https://modelcontextprotocol.io/introduction)
- [MCP specification](https://modelcontextprotocol.io/specification/)
- [MCP GitHub organization](https://github.com/modelcontextprotocol)

---

*Course notes based on the supplied screenshots, with additional explanations and illustrative examples. Update these notes as the course progresses.*

## 9. Course Notes: MCP Components and Their Communication

### The three important components

1. **MCP Host:** The application that the user interacts with, such as an MCP-enabled IDE or desktop assistant. It manages model interaction and connections to MCP servers.
2. **MCP Client:** A protocol client created by the host. Typically, each client maintains a dedicated connection to one MCP server.
3. **MCP Server:** A service or local process that exposes capabilities to the host through MCP.

> **Clarification from the lecture diagrams:** The host *contains* MCP clients; the host and client are not interchangeable. An LLM is generally used by the host, not necessarily hosted inside an MCP server.

### One host, multiple servers

```text
                  MCP Host (IDE / AI application)
                     |                 |
                MCP Client 1      MCP Client 2       ...
                     |                 |
                 MCP Server 1     MCP Server 2       ...
                     |                 |
                Code repository    RAG database
```

![Host with MCP client connected to multiple MCP servers and local/remote data sources](images/mcp-host-multi-server-diagram.png)

Other MCP servers might connect to ordinary APIs or an enterprise search service. These back-end systems are **not automatically MCP servers**: an MCP server provides the MCP-facing interface to them.

### What can an MCP server expose?

- **Tools:** Actions, such as searching a repository, querying a database, or calling an API.
- **Resources:** Readable context, such as documents or structured records.
- **Prompts:** Reusable templates for a task or workflow.

A server may expose one or several of these capabilities. A tool can internally call an external service provider.

### Lecture diagram: communication between MCP components

![Handwritten course diagram showing MCP host, client, server, LLM, and external services](mcp-communication.png)

### Communication between components: example

**User request:** "Find the engineering drawing for part EXAMPLE-123 and summarize its specifications."

1. **User → Host:** The user enters the request in the IDE or AI application.
2. **Host ↔ MCP Server:** The host's MCP client connects to the configured server, initializes the session, and discovers available capabilities such as `tools/list`.
3. **Host ↔ LLM:** The host supplies the user request and available tool descriptions to the model.
4. **LLM → Host:** The model indicates that an available search tool should be used, with appropriate arguments.
5. **Host/MCP Client → MCP Server:** The client sends a `tools/call` request.
6. **MCP Server → Back-end service:** The server queries an approved drawing repository or API.
7. **MCP Server → Client → Host:** The result returns through MCP.
8. **Host ↔ LLM:** The host gives the retrieved information to the model as context.
9. **Host → User:** The application displays the final answer, ideally grounded in the returned drawing data.

```text
User --> MCP Host <------------------> LLM
              |
         MCP Client
              |  MCP (JSON-RPC)
              v
         MCP Server <-------------> API / DB / Search
              |
         Tool result
              v
         MCP Client --> Host --> LLM --> Host --> User
```

**Important distinction:** The LLM normally does not directly make MCP protocol calls to the server. The host orchestrates model requests and MCP client communication. The exact sequence depends on the host implementation and permissions.

### Practical points to remember

- **MCP is a protocol, not a database, LLM, or agent framework.**
- **The host can connect to several MCP servers**, typically using separate clients.
- **MCP servers can wrap existing services**, including REST APIs, databases, repositories, and search platforms.
- **Tool selection** may be proposed by the LLM, but the host controls whether and how to execute it.
- **Security:** Limit tool permissions, validate inputs, and require appropriate authorization for sensitive actions.

*These notes expand the course screenshots while clarifying the distinction between host, client, server, LLM, and external service providers.*

## 10. Getting Started with Smithery AI

**Smithery AI** is a marketplace/catalog for MCP servers. It helps you discover ready-made integrations you can connect to MCP-capable hosts.

From the screenshot, key observations:
- Servers are grouped into categories such as **Featured**, **Popular**, and **Web Search**.
- Each card shows a server name, provider/owner, short description, and usage/popularity count.
- Some servers are marked **Remote** and some **Local**, indicating where the server runs.
- Examples shown include GitHub, Slack, Supabase, Exa Search, Redis, and DuckDuckGo search servers.

### Why this matters for MCP learning

- It shows the MCP ecosystem is modular: you can pick servers based on your workflow.
- You can combine multiple servers in one host (for example: GitHub + Search + Database).
- It reinforces the host/client/server model: Smithery helps you find the **servers**, while your AI app acts as the **host** with MCP **clients**.

### Practical setup flow

1. Choose an MCP server in Smithery based on your use case.
2. Read its setup instructions (auth requirements, environment variables, scopes/permissions).
3. Add it to your host configuration (for example, Claude Desktop, Cursor, or another MCP-enabled IDE).
4. Restart/reload the host and verify the server appears in `tools/list`.
5. Test with one safe tool call before enabling broader permissions.

### Security notes

- Prefer least-privilege tokens and narrow API scopes.
- Review what data a server can access before enabling it.
- Keep secrets in environment variables or a secure secret manager, not in source files.








