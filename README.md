# CustomerSupport — Amazon Bedrock AgentCore Workshop Project

An end-to-end AI **Customer Support Agent** built with the **Strands Agents SDK**, **Model Context Protocol (MCP)**, and **Amazon Bedrock AgentCore**, deployed via **AWS CDK** and the **AgentCore CLI**.

> **Official Workshop Reference:** This project follows the hands-on architecture and concepts from the AWS Workshop Studio guide: **[Getting Started with Amazon Bedrock AgentCore](https://catalog.workshops.aws/agentcore-getting-started/en-US)**.

---

## Table of Contents

- [What is Amazon Bedrock AgentCore?](#what-is-amazon-bedrock-agentcore)
- [AWS Architecture Icon Diagram](#aws-architecture-icon-diagram)
- [Interactive AgentCore Architecture Diagram](#interactive-agentcore-architecture-diagram)
- [Core Components of Amazon Bedrock AgentCore](#core-components-of-amazon-bedrock-agentcore)
- [Dynamic Request Flow (CustomerSupport Agent)](#dynamic-request-flow-customersupport-agent)
- [Observability & Evaluations with Amazon CloudWatch Omni](#observability--evaluations-with-amazon-cloudwatch-omni)
- [About This Project](#about-this-project)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [AgentCore CLI Reference](#agentcore-cli-reference)
- [Workshop & Documentation Links](#workshop--documentation-links)

---

## What is Amazon Bedrock AgentCore?

**Amazon Bedrock AgentCore** is a modular, fully managed AWS platform designed to take AI agents from prototype to secure, enterprise-scale production. It is:

- **Framework-Agnostic:** Works with Strands Agents, LangGraph, LangChain, CrewAI, LlamaIndex, Google ADK, OpenAI Agents SDK, AutoGen, or custom Python/TypeScript loops.
- **Model-Agnostic:** Supports foundation models in Amazon Bedrock (such as Anthropic Claude, Amazon Nova, Meta Llama) as well as external model providers.
- **Modular by Design:** Adopt only the capabilities you need—Runtime, Memory, Gateway, Identity, Policy, Observability, Evaluations, and Built-in Tools—each independently configurable.

---

## AWS Architecture Icon Diagram

![Amazon Bedrock AgentCore — CustomerSupport AWS Architecture](docs/images/agentcore-aws-architecture.jpg)

---

## Interactive AgentCore Architecture Diagram

The interactive Mermaid diagram below illustrates how **Amazon Bedrock AgentCore** components interact from user invocation through runtime execution, tool routing, governance, memory, and observability.

```mermaid
flowchart TB
    User["User / Client Application"]

    subgraph Security["Security & Access Layer"]
        Identity["AgentCore Identity<br/>OIDC / OAuth / Cognito / Token Vault"]
        Policy["AgentCore Policy<br/>Cedar Authorization Guardrails"]
    end

    subgraph Execution["Serverless Execution Layer"]
        Runtime["AgentCore Runtime<br/>Isolated MicroVMs - HTTP / MCP / A2A"]
        Agent["CustomerSupport Agent<br/>Strands SDK + Custom Tools"]
        Runtime --> Agent
    end

    subgraph Intelligence["Models & Context Layer"]
        Bedrock["Amazon Bedrock<br/>Claude Haiku 4.5 / Foundation Models"]
        Memory["AgentCore Memory<br/>Short-Term & Long-Term State"]
    end

    subgraph ToolsLayer["Tooling & Integrations Layer"]
        Gateway["AgentCore Gateway<br/>Unified MCP Server & Tool Router"]
        LocalTools["Local Agent Tools<br/>get_return_policy, get_product_info"]
        ExtMCP["External MCP Servers<br/>Exa AI Web Search"]
        BuiltIn["Built-in Tools<br/>Code Interpreter & Cloud Browser"]
        Enterprise["Enterprise Targets<br/>AWS Lambda, REST/OpenAPI, API Gateway"]
    end

    subgraph Ops["Operations & Quality Layer"]
        Observability["AgentCore Observability<br/>OpenTelemetry / ADOT + CloudWatch"]
        Evaluations["AgentCore Evaluations<br/>LLM-as-a-Judge & Online Evals"]
    end

    User -->|"1. Prompt + Session"| Identity
    Identity -->|"2. Verified Workload & User Context"| Runtime
    Agent <-->|"3. Reasoning & Tool Selection"| Bedrock
    Agent <-->|"4. Recall & Persist Context"| Memory
    Agent -->|"5a. Direct Tool Call"| LocalTools
    Agent -->|"5b. Streamable HTTP MCP"| ExtMCP
    Agent -->|"5c. Governed Tool Invocation"| Gateway
    Gateway -->|"Policy Check"| Policy
    Policy -->|"Allow / Deny"| Gateway
    Gateway --> Enterprise
    Agent -.->|"Sandboxed Execution"| BuiltIn

    Runtime -.->|"Traces, Spans & Logs"| Observability
    Gateway -.->|"Tool Telemetry"| Observability
    Observability -.->|"Live Traces"| Evaluations
```

---

## Core Components of Amazon Bedrock AgentCore

| Component | Category | Role & Key Capabilities |
| :--- | :--- | :--- |
| **AgentCore Runtime** | Execution | Serverless execution environment built specifically for agents. Runs each session in an isolated microVM with fast cold starts, extended execution support, streaming responses, and native support for **HTTP**, **MCP**, and **A2A** protocols via **CodeZip** or **ARM64 Container** builds. |
| **AgentCore Memory** | Context & State | Fully managed memory layer handling both **short-term memory** (multi-turn conversation history) and **long-term memory** (extracted user preferences, facts, and cross-session summaries) without managing vector stores or databases manually. |
| **AgentCore Gateway** | Tool Integration | Centralized MCP gateway that exposes AWS Lambda functions, OpenAPI/REST APIs, Smithy services, API Gateway endpoints, and external MCP servers as standardized, discoverable tools for agents. |
| **AgentCore Identity** | Security & Auth | Provisions dedicated agent workload identities and integrates with OIDC/OAuth identity providers (Amazon Cognito, Okta, Microsoft Entra ID). Includes a **Token Vault** for secure outbound API keys and OAuth tokens on behalf of users. |
| **AgentCore Policy** | Governance | Deterministic authorization guardrails authored in natural language or **Cedar** policy language. Intercepts tool invocations at the Gateway to enforce fine-grained allow/deny boundaries outside of agent code. |
| **AgentCore Observability** | Monitoring | Native telemetry powered by **AWS Distro for OpenTelemetry (ADOT)** and **Amazon CloudWatch**. Captures end-to-end distributed traces, prompts, tool calls, latency, token usage, and structured logs for debugging and auditing. |
| **AgentCore Evaluations** | Quality | Automated quality testing using **LLM-as-a-Judge** and code-based evaluators. Supports both offline CI/CD benchmark suites and continuous **online evaluations** on live production traffic. |
| **Code Interpreter** | Built-in Tool | Managed, isolated sandbox where agents can dynamically write and execute Python, JavaScript, or TypeScript code for data analysis, calculations, and file processing. |
| **Browser** | Built-in Tool | Managed cloud web browser allowing agents to securely navigate websites, interact with web UIs, fill forms, and extract live web content in an isolated environment. |
| **AgentCore Harness** | Managed Loop | Config-driven managed agent loop (model, tools, skills, and memory declared in config) for teams that want a production agent without maintaining custom orchestration code. |

---

## Dynamic Request Flow (CustomerSupport Agent)

The sequence diagram below traces how an incoming customer query flows dynamically through this project's `CustomerSupport` runtime, Amazon Bedrock model, local tools, external MCP web search, and observability pipeline.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as User / CLI Client
    participant Runtime as AgentCore Runtime (BedrockAgentCoreApp)
    participant Agent as Strands Agent (main.py)
    participant Bedrock as Amazon Bedrock (Claude Haiku 4.5)
    participant Local as Local Tools (Return Policy / Products)
    participant MCP as Exa AI MCP Server (Streamable HTTP)
    participant OTEL as CloudWatch & OTEL Observability

    Customer->>Runtime: POST /invocations {"prompt": "..."}
    activate Runtime
    Runtime->>Agent: invoke(payload, context)
    activate Agent

    Agent->>Bedrock: Stream prompt + system instructions + tool schemas
    activate Bedrock
    Bedrock-->>Agent: Tool call decision (local tool or MCP search)
    deactivate Bedrock

    alt Product Catalog or Return Policy Query
        Agent->>Local: get_product_info() / get_return_policy()
        activate Local
        Local-->>Agent: Structured policy or product details
        deactivate Local
    else External / Web Knowledge Query
        Agent->>MCP: Streamable HTTP MCP request (https://mcp.exa.ai/mcp)
        activate MCP
        MCP-->>Agent: Live web search results
        deactivate MCP
    end

    Agent->>Bedrock: Synthesize final response with tool results
    activate Bedrock
    Bedrock-->>Agent: Token stream
    deactivate Bedrock

    Agent-->>Runtime: Async event chunks (stream_async)
    deactivate Agent
    Runtime-->>Customer: Streamed customer support answer
    deactivate Runtime

    Runtime-->>OTEL: Emit OpenTelemetry traces, spans & structured logs
```

---

## Observability & Evaluations with Amazon CloudWatch Omni

**Amazon CloudWatch Omni** is AWS's unified, AI-powered observability workspace (**Space** + interactive **Canvas**) that correlates OpenTelemetry distributed traces, logs, metrics, agent dependencies, and LLM-as-a-Judge evaluation scores in a single view.

### How CloudWatch Omni Works with This Project

- **Zero-Boilerplate Telemetry:** Because `app/CustomerSupport/pyproject.toml` includes `aws-opentelemetry-distro` and `agentcore deploy` automatically enables **CloudWatch Transaction Search**, every invocation of `CustomerSupport` emits structured OpenTelemetry traces and spans to CloudWatch with no manual tracing code required.
- **End-to-End Span Correlation:** Omni stitches together every hop of an agent turn — `POST /invocations`, **AgentCore Memory** calls (`ListEvents`, `CreateEvent`, `RetrieveMemoryRecords` on `CustomerSupport_SharedMemory`), **AgentCore Gateway** MCP calls (`mcp tools/list`, `check_warranty`, `WebSearch`), and **Strands / Bedrock** LLM inference (`chat`).
- **Continuous Quality Monitoring:** The deployed `CustomerSupport_QualityMonitor` online evaluation config (`100%` sampling in `agentcore/agentcore.json`) continuously scores live traces with four built-in evaluators — `GoalSuccessRate`, `Correctness`, `ToolSelectionAccuracy`, and `Conciseness` — and streams results directly into the CloudWatch Omni **Agent evaluations** canvas.

### Live CloudWatch Omni Dashboards & Trace Walkthrough

#### 1. Agents Overview Canvas
High-level operational KPIs for `CustomerSupport_CustomerSupport.DEFAULT` showing active agents, sessions, traces, token consumption (`1.8k` tokens), `0.0%` error rate, `2.6s` average latency, and `4` active evaluators.

![CloudWatch Omni Agents Overview Dashboard](docs/images/omni/omni-agents-overview.jpg)

#### 2. Agent Detail Drawer
Focused health and performance view for `CustomerSupport_CustomerSupport.DEFAULT` combining total token usage, evaluator score trends over time, traces & sessions, and latency/error charts.

![CloudWatch Omni Agent Detail Panel](docs/images/omni/omni-agent-details.jpg)

#### 3. Distributed Trace Timeline & Input/Output Inspector
Full 15-span trace (`2.57s`, `1,775 tokens`) breaking down `POST /invocations` into Memory operations (`Bedrock AgentCore.ListEvents`, `CreateEvent`, `RetrieveMemoryRecords`), MCP discovery (`mcp tools/list`), Strands orchestration (`invoke_agent Strands Agents`), and Bedrock `chat` inference alongside the live Input/Output inspector.

![CloudWatch Omni Trace Timeline and Input/Output Inspector](docs/images/omni/omni-trace-timeline.jpg)

#### 4. Trace Execution Graph & Memory Span Deep-Dive
Interactive span execution graph highlighting the `Bedrock AgentCore.RetrieveMemoryRecords` span (`220.22ms`) targeting `CustomerSupport_SharedMemory` via `opentelemetry.instrumentation.botocore.bedrock-agentcore`.

![CloudWatch Omni Trace Execution Graph and Memory Span Details](docs/images/omni/omni-trace-graph-memory-span.jpg)

#### 5. Online Evaluations — Score Trends (`CustomerSupport_QualityMonitor`)
Time-series quality tracking (`0–1` scale) for `CustomerSupport_QualityMonitor` with interactive filters for Agent, Online Evaluation config, Evaluator, Producer (`AgentCore` / `Custom`), and Score range.

![CloudWatch Omni Online Evaluation Score Trends](docs/images/omni/omni-evals-trends.png)

#### 6. Evaluator Statistics & Numeric Score Distributions
Aggregated quality metrics across 21 live evaluations (`ToolSelectionAccuracy: 1.00`, `GoalSuccessRate: 1.00`, `Correctness: 0.92`, `Conciseness: 0.42`) with P50/P99 percentiles, standard deviation, and per-evaluator score distribution histograms.

![CloudWatch Omni Evaluator Statistics and Score Histograms](docs/images/omni/omni-evals-stats-distribution.png)

---

## About This Project

This repository implements the **CustomerSupport** e-commerce assistant deployed on **Amazon Bedrock AgentCore**:

- **Agent Framework:** [Strands Agents SDK](https://github.com/strands-agents/sdk-python) (`strands-agents`) wrapped in `BedrockAgentCoreApp` (`bedrock-agentcore`).
- **Foundation Model:** Anthropic **Claude Haiku 4.5** (`us.anthropic.claude-haiku-4-5-20251001-v1:0`) via cross-region inference in Amazon Bedrock (`app/CustomerSupport/model/load.py`).
- **In-Process Custom Tools (`app/CustomerSupport/main.py`):**
  - `get_return_policy(product_category)` — Looks up return windows, conditions, and refund rules for `electronics`, `accessories`, and `audio`.
  - `get_product_info(query)` — Searches the product catalog (`PROD-001` through `PROD-005`) by ID, name, category, or keyword.
- **AgentCore Memory (`SharedMemory`):** Configured with `SEMANTIC` (`/users/{actorId}/facts`) and `SUMMARIZATION` (`/summaries/{actorId}/{sessionId}`) strategies (30-day expiry), wired per `(session_id, user_id)` in `app/CustomerSupport/memory/session.py`.
- **AgentCore Gateway (`my-gateway-secure`):** Streamable HTTP MCP client (`app/CustomerSupport/mcp_client/client.py`) connecting to two managed Gateway targets:
  - `WarrantyCheck` — AWS Lambda (`workshop-warranty-check`) with schema `app/CustomerSupport/tool/warranty_schema.json` (`check_warranty`).
  - `WebSearch` — Managed `web-search` connector target.
- **AgentCore Identity (Cognito `CUSTOM_JWT`):** Both the `CustomerSupport` Runtime and `my-gateway-secure` Gateway enforce the same Amazon Cognito OIDC JWT authorizer. `extract_user_id()` (`PyJWT`) derives the Memory `actor_id` from the verified JWT `sub` claim and forwards the caller's `Authorization` Bearer token to the Gateway.
- **Observability & Evaluations:** Instrumented with `aws-opentelemetry-distro` for **Amazon CloudWatch Omni** traces/logs, plus `QualityMonitor` online evaluation (`GoalSuccessRate`, `Correctness`, `ToolSelectionAccuracy`, `Conciseness` at 100% sampling).
- **Infrastructure as Code:** Managed with **AWS CDK** (`@aws/agentcore-cdk`) in `agentcore/cdk/` using `CodeZip` packaging on `PYTHON_3_13` (`HTTP` protocol, `us-east-1`).

---

## Project Structure

```text
CustomerSupport/
├── README.md                              # Project documentation, AgentCore & CloudWatch Omni guide
├── AGENTS.md                              # AI coding assistant instructions
├── .gitattributes                         # Excludes generated schema files from GitHub language stats
├── docs/
│   └── images/
│       ├── agentcore-aws-architecture.jpg # AWS icon architecture diagram
│       └── omni/                          # CloudWatch Omni dashboard, trace & evaluation screenshots
├── agentcore/
│   ├── agentcore.json                     # Declarative AgentCore project spec (Runtime, Memory, Gateway, Identity, Online Evals)
│   ├── aws-targets.json                   # AWS deployment targets (account & region)
│   ├── .cli/
│   │   └── deployed-state.json            # Deployed runtime ID, ARN, and stack state
│   ├── .env.local                         # Local secrets (gitignored)
│   ├── .llm-context/                      # TypeScript schema references
│   └── cdk/                               # AWS CDK stack (@aws/agentcore-cdk)
│       ├── bin/cdk.ts                     # CDK app entrypoint
│       ├── lib/cdk-stack.ts               # AgentCoreStack definition
│       └── package.json                   # CDK dependencies
└── app/
    └── CustomerSupport/
        ├── main.py                        # AgentCore entrypoint, JWT user extraction, Strands agent & @tool definitions
        ├── memory/
        │   └── session.py                 # AgentCore Memory session manager (SEMANTIC + SUMMARIZATION)
        ├── model/
        │   ├── load.py                    # BedrockModel (Claude Haiku 4.5) loader
        │   └── mantle_compat.py           # Bedrock Mantle compatibility helper
        ├── mcp_client/
        │   └── client.py                  # Authenticated Streamable HTTP MCP client for AgentCore Gateway
        ├── tool/
        │   └── warranty_schema.json       # Tool input schema for WarrantyCheck Lambda target
        ├── skills/
        │   └── fetcher.py                 # S3 / Git dynamic skill fetcher
        ├── pyproject.toml                 # Python dependencies & project metadata
        └── uv.lock                        # Locked dependency tree
```

---

## Getting Started

### Prerequisites

- **AWS Account & Credentials** configured (`aws configure` or `aws login`) with Amazon Bedrock model access enabled for Claude Haiku 4.5 in `us-east-1`
- **Node.js** 20.x or later
- **Python 3.10+** (Python 3.13 recommended for runtime parity) and **[uv](https://docs.astral.sh/uv/getting-started/installation/)**
- **AgentCore CLI** installed (`npm install -g @aws/agentcore-cli` or per workshop instructions)

### 1. Run Locally (Hot-Reload Dev Server)

Start the local AgentCore development server on `0.0.0.0:8080`:

```bash
agentcore dev
```

In a second terminal, invoke the local agent:

```bash
agentcore invoke --dev "What is the return policy for electronics?"
agentcore invoke --dev "Tell me about PROD-002"
```

### 2. Deploy to Amazon Bedrock AgentCore

Synthesize and deploy the CDK stack and `CodeZip` runtime bundle to AWS:

```bash
agentcore deploy
```

### 3. Invoke & Monitor the Deployed Agent

```bash
# Check deployed runtime status
agentcore status

# Invoke the deployed AgentCore Runtime
agentcore invoke "Can you find wireless headphones and tell me their return policy?"

# Inspect runtime logs and OpenTelemetry traces
agentcore logs
agentcore traces
```

---

## AgentCore CLI Reference

| Command | Description |
| :--- | :--- |
| `agentcore create` | Scaffold a new AgentCore project |
| `agentcore add` | Add resources (`agent`, `memory`, `credential`, `gateway`, `evaluator`, `policy`) |
| `agentcore remove` | Remove resources from `agentcore.json` |
| `agentcore dev` | Run the agent locally with hot-reload |
| `agentcore deploy` | Deploy infrastructure and agent code via AWS CDK |
| `agentcore status` | Display deployed runtime ARNs and stack status |
| `agentcore invoke` | Invoke a local (`--dev`) or deployed agent |
| `agentcore logs` | Stream CloudWatch logs for the agent |
| `agentcore traces` | Inspect OpenTelemetry execution traces |
| `agentcore eval` | Run automated evaluations against the agent |
| `agentcore validate` | Validate `agentcore.json` and target configuration |

---

## Workshop & Documentation Links

- **Hands-On Workshop:** [Getting Started with Amazon Bedrock AgentCore Workshop](https://catalog.workshops.aws/agentcore-getting-started/en-US)
- **AWS Product Page:** [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- **Developer Guide:** [Amazon Bedrock AgentCore Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- **CLI & Constructs:** [AgentCore CLI](https://github.com/aws/agentcore-cli) | [AgentCore L3 CDK Constructs](https://github.com/aws/agentcore-l3-cdk-constructs)
- **Agent Framework:** [Strands Agents SDK](https://github.com/strands-agents/sdk-python)
