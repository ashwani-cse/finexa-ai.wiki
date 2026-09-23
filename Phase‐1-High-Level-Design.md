# Finexa AI

## Phase 1 High-Level Design

**Document Version:** 1.0  
**Document Type:** High-Level Design  
**Phase:** Phase 1, Generative AI and Agentic AI MVP  
**Status:** Architecture Baseline  
**Related Document:** Finexa AI Requirement Document v1.0

---

## 1. Purpose

This document defines the High-Level Design for Phase 1 of Finexa AI.

Phase 1 will deliver a working, dashboard-based Generative AI and Agentic AI showcase for a personal financial manager. It will demonstrate how a user can interact with one Financial Manager Agent that retrieves the user's financial context, invokes deterministic financial tools, uses RAG for financial knowledge, runs multi-step workflows, and returns structured results to the dashboard.

This HLD defines:

- System context and architecture
- Separation of concerns
- Major components and responsibilities
- Programming languages and frameworks
- Data stores
- LLM integration
- LangChain and LangGraph usage
- MCP architecture
- RAG architecture
- LangSmith observability
- Security and guardrails
- Deployment model
- Phase 1 implementation increments
- Journey-level interaction flows
- Architectural decisions and boundaries

Detailed class design, API payloads, schemas, prompts, graph-state definitions, tool contracts, tests, and sequence-level implementation will be covered separately in journey-wise LLD documents.

---

## 2. Phase 1 Architecture Goals

Phase 1 must prove that Finexa AI can:

1. Maintain a seeded financial profile for one demo user.
2. Present financial health, goals, alerts, and recent decisions in a dashboard.
3. Accept natural-language requests through an AI Manager interface.
4. Route requests through a stateful LangGraph workflow.
5. Retrieve required financial context through tools.
6. expose financial capabilities through MCP.
7. Use deterministic services for all numerical calculations.
8. Use RAG only for financial knowledge and educational questions.
9. Return validated, structured results for dashboard rendering.
10. Trace agent execution, retrieval, model calls, and tools in LangSmith.
11. Apply guardrails and prevent execution of financial transactions.
12. Remain simple enough to demonstrate reliably with seeded data.

---

## 3. Scope Boundary

### 3.1 Included in Phase 1

- Responsive web dashboard
- One seeded demo user
- Seeded assets, liabilities, income, expenses, goals, priorities, and alerts
- One Financial Manager Agent
- LangGraph orchestration
- LangChain model, tools, retrieval, and structured-output components
- Financial MCP server
- Deterministic financial calculation services
- RAG knowledge base
- Vector search
- LangSmith tracing and evaluation
- Structured response contracts
- Goal-status analysis
- Goal-risk investigation
- Purchase-decision analysis
- Goal-priority change analysis
- SIP-change scenario
- Basic proactive alert demonstration using seeded or scheduled evaluation
- Local containerized execution

### 3.2 Excluded from Phase 1

- Live bank or brokerage integration
- Real-time portfolio synchronization
- Live market-price dependency
- Payment or transaction execution
- Investment order placement
- Loan application execution
- Complex tax engine
- Monte Carlo simulation
- Production notification infrastructure
- Multi-agent architecture
- Full financial-advisory platform
- Native mobile application
- Production cloud deployment as a mandatory deliverable

---

## 4. Architecture Principles

### 4.1 One Agent, Multiple Capabilities

Phase 1 will use one Financial Manager Agent. Goal analysis, scenario analysis, RAG, and priority handling will be implemented as graph routes, nodes, and tools rather than separate autonomous agents.

### 4.2 LLM Does Not Calculate Financial Numbers

The LLM may understand intent, select tools, synthesize results, and explain trade-offs. All goal projections, gaps, cash-flow impacts, and scenario values must come from deterministic services.

### 4.3 RAG Is for Knowledge, Not User State

Financial concepts and curated educational documents belong in the RAG knowledge base. User assets, liabilities, goals, and calculated results belong in the operational database and deterministic services.

### 4.4 Structured Output First

The agent must return validated response objects. The UI must render fields from those objects instead of parsing unstructured prose.

### 4.5 User Remains in Control

The system provides analysis, scenarios, and explanations. It does not execute financial transactions or present its output as an instruction to transact.

### 4.6 Demo Reliability Over Premature Scale

Phase 1 must be repeatable and easy to run locally. Seeded data and controlled assumptions are preferred over fragile external integrations.

### 4.7 Clear Component Boundaries

UI, API, agent orchestration, MCP tools, financial calculations, retrieval, data persistence, and observability must remain independently testable.

---

## 5. System Context Diagram

```mermaid
flowchart LR
    U[Demo User] --> UI[Finexa AI Web Dashboard]
    UI --> API[Application API and BFF]
    API --> AGENT[Financial Manager Agent]

    AGENT --> MCP[Financial MCP Server]
    AGENT --> RAG[RAG Knowledge Service]
    AGENT --> LLM[LLM Provider]

    MCP --> FIN[Deterministic Financial Services]
    MCP --> DATA[(Financial PostgreSQL)]
    RAG --> VDB[(Vector Store)]
    RAG --> KB[Curated Financial Documents]

    AGENT -. traces .-> LS[LangSmith]
    API -. metrics and logs .-> OBS[Application Observability]
    MCP -. metrics and logs .-> OBS
    RAG -. metrics and logs .-> OBS
```

### Context Summary

- The user interacts only with the web dashboard.
- The dashboard calls the Application API.
- The Application API delegates AI requests to the Financial Manager Agent.
- The agent uses the LLM for intent understanding, orchestration, and explanation.
- The agent invokes financial capabilities through MCP.
- Deterministic services perform financial calculations.
- RAG provides grounded financial knowledge.
- PostgreSQL stores operational financial state.
- The vector store contains embeddings for curated knowledge documents.
- LangSmith captures AI execution traces.

---

## 6. Logical Architecture

```mermaid
flowchart TB
    subgraph Presentation_Layer[Presentation Layer]
        WEB[React or Next.js Dashboard]
        CHAT[AI Manager Chat]
        CARDS[Goal and Alert Cards]
        SCENARIO[Scenario Comparison View]
    end

    subgraph Application_Layer[Application and BFF Layer]
        BFF[FastAPI Application API]
        AUTH[Demo User Context]
        VALIDATE[Request and Response Validation]
        SESSION[Conversation and Request Session]
    end

    subgraph Agent_Layer[Agent Orchestration Layer]
        GRAPH[LangGraph Financial Manager Workflow]
        INTENT[Intent and Route Classification]
        PLAN[Tool Selection and Execution Planning]
        VERIFY[Result Validation and Guardrails]
        RESPONSE[Structured Response Generation]
    end

    subgraph Capability_Layer[Capability and Integration Layer]
        MCPCLIENT[MCP Client]
        RETRIEVER[LangChain Retriever]
        MODEL[LLM Adapter]
        MEMORY[Phase 1 Conversation State]
    end

    subgraph MCP_Layer[Financial MCP Server]
        PROFILETOOLS[Profile and Goal Tools]
        CALCTOOLS[Calculation Tools]
        SCENARIOTOOLS[Scenario Tools]
        STATETOOLS[Priority and Demo State Tools]
    end

    subgraph Domain_Layer[Financial Domain Layer]
        PROFILE[Financial Profile Service]
        GOALS[Goal Service]
        CALC[Financial Calculation Engine]
        SCENARIOS[Scenario Engine]
        ALERTS[Alert and Severity Service]
    end

    subgraph Knowledge_Layer[Knowledge and RAG Layer]
        INGEST[Document Ingestion]
        CHUNK[Chunking and Metadata]
        EMBED[Embedding Service]
        SEARCH[Vector Retrieval]
        GROUND[Grounded Answer Context]
    end

    subgraph Data_Layer[Data Layer]
        PG[(PostgreSQL)]
        PGVECTOR[(pgvector)]
        DOCS[Markdown and PDF Knowledge Files]
    end

    subgraph Observability_Layer[Observability Layer]
        LANGSMITH[LangSmith Traces and Evaluations]
        LOGS[Structured Logs]
        METRICS[Prometheus Metrics]
        DASH[Grafana Dashboard]
    end

    WEB --> BFF
    CHAT --> BFF
    CARDS --> BFF
    SCENARIO --> BFF

    BFF --> AUTH
    BFF --> VALIDATE
    BFF --> SESSION
    BFF --> GRAPH

    GRAPH --> INTENT
    GRAPH --> PLAN
    GRAPH --> VERIFY
    GRAPH --> RESPONSE

    PLAN --> MCPCLIENT
    PLAN --> RETRIEVER
    PLAN --> MODEL
    GRAPH --> MEMORY

    MCPCLIENT --> PROFILETOOLS
    MCPCLIENT --> CALCTOOLS
    MCPCLIENT --> SCENARIOTOOLS
    MCPCLIENT --> STATETOOLS

    PROFILETOOLS --> PROFILE
    PROFILETOOLS --> GOALS
    CALCTOOLS --> CALC
    SCENARIOTOOLS --> SCENARIOS
    STATETOOLS --> GOALS
    STATETOOLS --> ALERTS

    PROFILE --> PG
    GOALS --> PG
    CALC --> PG
    SCENARIOS --> PG
    ALERTS --> PG

    RETRIEVER --> SEARCH
    DOCS --> INGEST
    INGEST --> CHUNK
    CHUNK --> EMBED
    EMBED --> PGVECTOR
    SEARCH --> PGVECTOR
    SEARCH --> GROUND

    GRAPH -.-> LANGSMITH
    BFF -.-> LOGS
    MCPCLIENT -.-> LOGS
    RETRIEVER -.-> LOGS
    BFF -.-> METRICS
    MCPCLIENT -.-> METRICS
    METRICS --> DASH
```

---

## 7. Separation of Concerns

## 7.1 Presentation Layer

### Responsibilities

- Render the financial dashboard.
- Display goals, alerts, financial summary, and recent decisions.
- Provide the AI Manager chat interface.
- Render structured goal-analysis, purchase-impact, scenario, and RAG response cards.
- Display citations for RAG answers.
- Preserve conversation identifiers in the browser session.
- Show loading, partial, success, and controlled-error states.

### Must Not

- Perform financial calculations.
- Call the LLM directly.
- Contain prompt logic.
- Access the database directly.
- Decide which tools should be invoked.

### Technology

- **Language:** TypeScript
- **Framework:** React with Next.js
- **UI:** Tailwind CSS and a reusable component library
- **Charts:** Recharts, used only where charts add value
- **API Client:** Fetch or Axios
- **Validation:** TypeScript types generated or aligned with backend contracts

---

## 7.2 Application API and BFF Layer

### Responsibilities

- Provide APIs required by the dashboard.
- Resolve the seeded demo-user context.
- Validate requests and responses.
- Create correlation and trace identifiers.
- Invoke the Financial Manager Agent.
- Stream agent responses when enabled.
- Provide non-agent dashboard read APIs for goals, alerts, and summary cards.
- Convert internal errors into consistent API error responses.

### Must Not

- Implement agent reasoning.
- Perform vector retrieval.
- Put financial formulas in controllers.
- Expose database tables directly to the UI.

### Technology

- **Language:** Python 3.12
- **Framework:** FastAPI
- **Validation:** Pydantic v2
- **Server:** Uvicorn
- **API Style:** REST for Phase 1, with optional Server-Sent Events for streamed chat output

### Recommended API Groups

```text
/api/v1/dashboard
/api/v1/goals
/api/v1/alerts
/api/v1/manager/chat
/api/v1/manager/conversations
/api/v1/scenarios
/api/v1/health
```

Exact endpoints and contracts will be defined in journey-wise LLDs.

---

## 7.3 Financial Manager Agent Layer

### Responsibilities

- Understand the request.
- Classify the request into a supported intent.
- Decide whether financial context, scenario tools, RAG, or a combination is required.
- Maintain workflow state.
- Invoke MCP tools.
- Invoke retrieval for knowledge questions.
- Verify tool-backed values.
- Apply output and safety guardrails.
- Generate a validated structured response.

### Must Not

- Access PostgreSQL directly.
- Implement financial formulas.
- Store knowledge embeddings.
- Execute financial transactions.
- Allow free-form numerical claims without tool evidence.

### Technology

- **Language:** Python 3.12
- **Orchestration:** LangGraph
- **AI Components:** LangChain
- **Schemas:** Pydantic
- **Model Access:** Provider-neutral LLM adapter configured through environment
- **Tracing:** LangSmith

---

## 7.4 MCP Client Layer

### Responsibilities

- Connect the agent to the Financial MCP server.
- Discover approved financial tools.
- Invoke tools using validated inputs.
- Normalize MCP errors.
- Return structured tool outputs to LangGraph.
- Apply timeouts and correlation identifiers.

### Must Not

- Contain domain formulas.
- Generate natural-language answers.
- Bypass MCP to access financial services directly from the agent.

### Technology

- **Language:** Python 3.12
- **Protocol:** Model Context Protocol
- **Transport for local MVP:** Streamable HTTP or supported local transport
- **Data Contracts:** JSON Schema and Pydantic models

---

## 7.5 Financial MCP Server

### Responsibilities

- Expose financial capabilities as discoverable tools.
- Validate input and output schemas.
- Map tool calls to domain services.
- Enforce read versus controlled demo-state-update boundaries.
- Return deterministic data.
- Record tool latency, success, and errors.

### Initial Tool Categories

#### Profile and State Tools

```text
get_financial_profile
get_assets
get_liabilities
get_cashflow
get_goals
get_goal
```

#### Calculation Tools

```text
calculate_net_worth
calculate_goal_projection
calculate_goal_gap
calculate_required_contribution
```

#### Scenario Tools

```text
simulate_purchase
simulate_sip_change
compare_scenarios
```

#### Controlled Demo Update Tools

```text
update_goal_priority
set_goal_protection
```

### Technology

- **Language:** Python 3.12
- **MCP SDK:** Official or compatible Python MCP SDK
- **Validation:** Pydantic and JSON Schema
- **Domain Access:** Service interfaces, not direct SQL inside tool handlers

---

## 7.6 Financial Domain Services

### Responsibilities

- Retrieve financial-state data.
- Apply deterministic financial formulas.
- Evaluate goal status.
- Simulate changes.
- Compare scenarios.
- Detect basic goal conflicts.
- Produce machine-readable results.

### Initial Services

- Financial Profile Service
- Asset Service
- Liability Service
- Cash Flow Service
- Goal Service
- Financial Calculation Engine
- Scenario Engine
- Alert and Severity Service

### Technology

- **Language:** Python 3.12
- **Numerical Operations:** Python standard library and Decimal for currency-safe calculations
- **Persistence Access:** SQLAlchemy 2.x
- **Database Migration:** Alembic

### Phase 1 Formula Boundary

Only formulas required for the MVP journeys will be implemented. The exact formulas, assumptions, rounding behavior, validation rules, and tests will be specified in the journey-wise LLD.

---

## 7.7 RAG and Knowledge Layer

### Responsibilities

- Ingest approved financial documents.
- Extract text and metadata.
- Split content into retrievable chunks.
- Generate embeddings.
- Store embeddings and metadata.
- Retrieve relevant chunks.
- Return sources to the agent.
- Support grounded answers.

### Initial Knowledge Areas

- Emergency funds
- Mutual funds
- Asset allocation
- Retirement planning
- Inflation
- Financial glossary

### Must Not

- Store the user's operational financial profile.
- Calculate goal projections.
- Replace market-data APIs.
- Return uncited knowledge answers in supported RAG flows.

### Technology

- **Language:** Python 3.12
- **Framework Components:** LangChain document loaders, splitters, embeddings, and retrievers
- **Vector Store:** PostgreSQL with pgvector
- **Source Documents:** Curated Markdown and approved PDF documents
- **Metadata:** Source name, section, version, ingestion timestamp, and chunk identifier

---

## 7.8 Operational Data Layer

### Responsibilities

- Store seeded financial state.
- Store goals, priorities, and protected flags.
- Store demo alerts and analyzed decisions.
- Store conversation and request metadata where required.
- Support repeatable reset of the seeded demo profile.

### Technology

- **Database:** PostgreSQL 16
- **Vector Extension:** pgvector
- **ORM:** SQLAlchemy 2.x
- **Migration:** Alembic

### Logical Data Domains

```text
users
financial_profiles
assets
liabilities
cash_flows
goals
goal_priorities
alerts
financial_decisions
scenario_runs
conversation_sessions
knowledge_documents
knowledge_chunks
```

The physical schema, columns, indexes, constraints, and seed scripts will be defined in LLDs.

---

## 7.9 LLM Layer

### Responsibilities

- Interpret natural-language intent.
- Select appropriate graph routes and tools.
- Produce explanations grounded in supplied context.
- Generate output conforming to the requested schema.

### Provider Strategy

The HLD remains provider-neutral. Phase 1 shall use a configurable chat model supported by LangChain and LangGraph. The active provider, model name, endpoint, credentials, temperature, and token limits will be environment configuration.

### Required Model Capabilities

- Tool calling
- Structured output or JSON-schema adherence
- Sufficient context window for the selected financial context and retrieved chunks
- Reliable instruction following
- Traceable model invocation

### Recommended Phase 1 Configuration

- Temperature close to deterministic for analytical journeys
- Explicit structured-output schema
- Tool-backed numerical values only
- Bounded retrieved context
- Provider timeout and retry policy
- No model credentials committed to source control

---

## 7.10 Observability Layer

### AI Observability

LangSmith will capture:

- Trace identifier
- LangGraph nodes traversed
- Model calls
- Tool calls
- Tool inputs and outputs with redaction
- Retrieval queries and selected chunks
- Latency
- Token usage
- Errors
- Evaluation results

### Application Observability

The local MVP should also include:

- Structured JSON logs
- Correlation identifiers
- HTTP request metrics
- Agent-run duration
- MCP tool latency and error count
- Retrieval latency
- Health endpoints

### Technology

- **Tracing:** LangSmith
- **Metrics:** Prometheus-compatible metrics
- **Dashboard:** Grafana
- **Application Metrics:** OpenTelemetry or framework-compatible instrumentation
- **Logs:** Structured console logs for Docker-based local execution

---

## 8. Technology Stack

| Concern | Selected Technology | Purpose |
|---|---|---|
| Web UI | Next.js and React | Dashboard and AI Manager interface |
| UI Language | TypeScript | Type-safe frontend development |
| Styling | Tailwind CSS | Consistent dashboard styling |
| Charts | Recharts | Goal and scenario visualizations |
| Application API | FastAPI | Dashboard and agent-facing APIs |
| Backend Language | Python 3.12 | Common runtime for API, agent, MCP, RAG, and tools |
| Validation | Pydantic v2 | Request, tool, state, and response schemas |
| Agent Framework | LangGraph | Stateful, conditional workflow orchestration |
| AI Components | LangChain | Models, tools, prompts, retrievers, and structured output |
| Tool Protocol | MCP | Standardized financial-capability access |
| MCP Runtime | Python MCP SDK | MCP server and client implementation |
| Operational Database | PostgreSQL 16 | User financial state and demo data |
| Vector Store | pgvector | Embedding storage and similarity search |
| ORM | SQLAlchemy 2.x | Persistence abstraction |
| Migration | Alembic | Database schema versioning |
| LLM | Configurable provider-supported chat model | Intent, orchestration, and explanation |
| Embedding Model | Configurable embedding provider | Knowledge-base embeddings |
| AI Observability | LangSmith | Agent tracing and evaluation |
| Metrics | Prometheus | Service and workflow metrics |
| Visualization | Grafana | Local operational dashboards |
| Packaging | Docker | Reproducible local services |
| Local Orchestration | Docker Compose | Start the complete Phase 1 environment |
| Testing | Pytest, Vitest, Playwright | Unit, integration, UI, and journey tests |
| Code Quality | Ruff, MyPy, ESLint, Prettier | Static checks and formatting |

### Technology Decision Rationale

A Python-first backend is selected for Phase 1 because LangChain, LangGraph, MCP, RAG, and LangSmith can be integrated within one consistent runtime. This reduces integration effort and keeps the MVP focused on demonstrating the required GenAI capabilities. Service boundaries remain explicit so that a later phase can move deterministic financial services to Java or another runtime without changing the dashboard or agent contracts.

---

## 9. Container and Deployment View

```mermaid
flowchart TB
    BROWSER[Browser]

    subgraph Docker_Compose[Local Docker Compose Environment]
        UI[finexa-web
Next.js]
        API[finexa-api
FastAPI]
        AGENT[finexa-agent
LangGraph and LangChain]
        MCP[finexa-mcp
MCP Server]
        WORKER[finexa-rag-worker
Knowledge Ingestion]
        DB[(postgres
PostgreSQL and pgvector)]
        PROM[prometheus]
        GRAF[grafana]
    end

    LLM[Configured LLM and Embedding Provider]
    LSMITH[LangSmith]

    BROWSER --> UI
    UI --> API
    API --> AGENT
    AGENT --> MCP
    MCP --> DB
    WORKER --> DB
    AGENT --> DB
    AGENT --> LLM
    WORKER --> LLM
    AGENT -. trace .-> LSMITH
    API -. metrics .-> PROM
    AGENT -. metrics .-> PROM
    MCP -. metrics .-> PROM
    PROM --> GRAF
```

### Suggested Repository Structure

```text
finexa-ai/
  apps/
    web/
    api/
    agent/
    mcp-server/
    rag-worker/
  packages/
    contracts/
    financial-domain/
    observability/
    common/
  knowledge/
    source/
    processed/
  database/
    migrations/
    seeds/
  tests/
    unit/
    integration/
    journeys/
    evaluation/
  infra/
    docker/
    prometheus/
    grafana/
  docs/
    requirements/
    hld/
    lld/
  docker-compose.yml
  .env.example
  README.md
```

Packaging may be simplified during the earliest increment, but logical boundaries must be preserved.

---

## 10. LangGraph High-Level Workflow

```mermaid
stateDiagram-v2
    [*] --> ReceiveRequest
    ReceiveRequest --> ApplyInputGuardrails
    ApplyInputGuardrails --> ClassifyIntent

    ClassifyIntent --> LoadFinancialContext: financial or scenario request
    ClassifyIntent --> RetrieveKnowledge: knowledge request
    ClassifyIntent --> RejectOrClarify: unsupported or transaction request

    LoadFinancialContext --> SelectFinancialTools
    SelectFinancialTools --> ExecuteMCPTools
    ExecuteMCPTools --> NeedScenario

    NeedScenario --> ExecuteScenarioTools: yes
    NeedScenario --> ValidateEvidence: no
    ExecuteScenarioTools --> ValidateEvidence

    RetrieveKnowledge --> ValidateSources
    ValidateSources --> ValidateEvidence

    ValidateEvidence --> GenerateStructuredResponse: valid
    ValidateEvidence --> ControlledFailure: invalid or incomplete

    GenerateStructuredResponse --> ApplyOutputGuardrails
    ApplyOutputGuardrails --> PersistRunMetadata
    PersistRunMetadata --> [*]

    RejectOrClarify --> [*]
    ControlledFailure --> [*]
```

### Core Graph State

At HLD level, the graph state will carry:

- Request identifier
- Conversation identifier
- User identifier
- User message
- Classified intent
- Required context
- Retrieved financial data
- Tool calls and outputs
- Retrieved knowledge chunks
- Scenario results
- Validation status
- Sources
- Structured final response
- Error information

The exact typed state model will be defined in the agent LLD.

---

## 11. Journey Routing

| Intent | Primary Route | Core Dependencies | Response Type |
|---|---|---|---|
| Goal status | Financial context and projection tools | MCP, goal service, calculation engine | Goal analysis |
| Goal risk explanation | Multi-tool investigation | MCP, calculation engine, LangGraph | Goal investigation |
| Purchase decision | Financial context and scenario tools | MCP, scenario engine | Purchase impact |
| Priority change | Controlled state update and recalculation | MCP, goal service, scenario engine | Priority impact |
| SIP change | Scenario comparison | MCP, calculation engine | Scenario comparison |
| Financial knowledge | RAG route | Retriever, pgvector, LLM | Knowledge answer with sources |
| Transaction execution request | Guardrail route | Policy and safe response | Rejected action |

---

## 12. Primary Runtime Flows

## 12.1 Goal-Risk Investigation Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web Dashboard
    participant API as Application API
    participant Graph as LangGraph Agent
    participant MCP as Financial MCP Server
    participant Engine as Financial Engine
    participant DB as PostgreSQL
    participant LLM as LLM
    participant Trace as LangSmith

    User->>UI: Why is my retirement goal at risk?
    UI->>API: Submit message
    API->>Graph: Invoke agent with user and conversation context
    Graph->>LLM: Classify intent and required evidence
    LLM-->>Graph: Goal-risk investigation
    Graph->>MCP: get_goal and get_cashflow
    MCP->>DB: Read seeded financial state
    DB-->>MCP: Goal and cash-flow data
    MCP-->>Graph: Structured context
    Graph->>MCP: calculate_goal_projection and calculate_goal_gap
    MCP->>Engine: Execute deterministic calculations
    Engine-->>MCP: Projection, gap, and factors
    MCP-->>Graph: Structured calculation result
    Graph->>LLM: Explain validated tool results using response schema
    LLM-->>Graph: Structured goal investigation
    Graph-->>API: Validated response
    API-->>UI: Dashboard response
    UI-->>User: Status, reasons, and possible actions
    Graph-->>Trace: Trace nodes, tools, latency, and result
```

## 12.2 Purchase-Decision Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web Dashboard
    participant Graph as Financial Manager Agent
    participant MCP as Financial MCP Server
    participant Scenario as Scenario Engine
    participant DB as PostgreSQL
    participant LLM as LLM

    User->>UI: Can I buy a Rs. 25 lakh car?
    UI->>Graph: Purchase-decision request through API
    Graph->>LLM: Extract purchase intent, amount, and horizon
    LLM-->>Graph: Structured purchase request
    Graph->>MCP: get_financial_profile, get_goals, get_liabilities, get_cashflow
    MCP->>DB: Load financial state
    DB-->>MCP: Structured state
    MCP-->>Graph: Financial context
    Graph->>MCP: simulate_purchase
    MCP->>Scenario: Run buy-now, buy-later, and lower-budget scenarios
    Scenario-->>MCP: Scenario impacts
    MCP-->>Graph: Structured comparison
    Graph->>LLM: Explain impacts and trade-offs
    LLM-->>Graph: Purchase-impact response
    Graph-->>UI: Structured response through API
    UI-->>User: Affordability, impacts, and scenarios
```

## 12.3 RAG Knowledge Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web Dashboard
    participant Graph as Financial Manager Agent
    participant Retriever as RAG Retriever
    participant Vector as pgvector
    participant LLM as LLM

    User->>UI: What is an emergency fund?
    UI->>Graph: Knowledge question through API
    Graph->>LLM: Classify intent
    LLM-->>Graph: Financial knowledge request
    Graph->>Retriever: Retrieve approved knowledge
    Retriever->>Vector: Similarity search with filters
    Vector-->>Retriever: Relevant chunks and metadata
    Retriever-->>Graph: Context and sources
    Graph->>LLM: Generate grounded answer using retrieved context
    LLM-->>Graph: Structured answer with source references
    Graph-->>UI: Knowledge response through API
    UI-->>User: Explanation and sources
```

---

## 13. Data Flow and Data Ownership

```mermaid
flowchart LR
    SEED[Seed Scripts] --> PG[(Operational PostgreSQL)]
    UI[Dashboard] --> API[Application API]
    API --> AGENT[Manager Agent]
    AGENT --> MCP[MCP Server]
    MCP --> PG
    MCP --> CALC[Calculation Engine]
    CALC --> MCP

    DOCS[Curated Documents] --> INGEST[RAG Ingestion]
    INGEST --> VECTOR[(pgvector Knowledge Index)]
    AGENT --> RETRIEVE[Retriever]
    RETRIEVE --> VECTOR

    AGENT --> RESULT[Structured Agent Response]
    RESULT --> API
    API --> UI
```

### Data Ownership Rules

- Operational financial state is owned by PostgreSQL domain tables.
- Vector embeddings and knowledge metadata are owned by the RAG subsystem.
- Financial formulas are owned by the deterministic financial engine.
- Conversation workflow state is owned by LangGraph during execution.
- Long-term agent memory is not a Phase 1 requirement.
- LangSmith owns trace copies subject to configured redaction.
- The UI owns only view state and browser-session state.

---

## 14. Structured Response Model

The agent will return a common envelope with journey-specific details.

```json
{
  "requestId": "string",
  "conversationId": "string",
  "type": "GOAL_ANALYSIS",
  "status": "AT_RISK",
  "summary": "string",
  "details": {},
  "reasons": [],
  "impacts": [],
  "scenarios": [],
  "actions": [],
  "assumptions": [],
  "sources": [],
  "disclaimer": "string",
  "traceId": "string"
}
```

### Response Types

```text
DASHBOARD_BRIEFING
GOAL_ANALYSIS
GOAL_INVESTIGATION
PURCHASE_IMPACT
PRIORITY_IMPACT
SCENARIO_COMPARISON
KNOWLEDGE_ANSWER
CONTROLLED_ERROR
ACTION_REJECTED
```

Exact schemas will be versioned and defined in the relevant LLD.

---

## 15. Security, Privacy, and Guardrails

### 15.1 Secrets

- LLM, embedding, LangSmith, and database credentials will be supplied through environment variables.
- `.env.example` will contain names only, never real values.
- Secrets will not be committed to source control.

### 15.2 Data Minimization

- The agent will retrieve only the context required for the active journey.
- Financial values included in logs and traces will be minimized or redacted.
- RAG documents will not contain personal user financial state.

### 15.3 Input Guardrails

- Detect unsupported requests.
- Detect requests to execute financial transactions.
- Validate amounts, dates, goals, and required parameters.
- Reject malformed tool arguments.

### 15.4 Tool Guardrails

- Allowlist MCP tools available to the agent.
- Validate every tool request and response.
- Separate read-only tools from demo-state mutation tools.
- Apply timeouts.
- Reject unrecognized operations.

### 15.5 Output Guardrails

- Require schema validation.
- Disallow unsupported numerical values.
- Require sources for RAG answers.
- Include assumptions for scenario responses.
- Include decision-support disclaimer.
- Return controlled failure if evidence is missing.

### 15.6 Transaction Boundary

No Phase 1 tool will place an order, transfer funds, apply for a loan, make a payment, or execute an external financial action.

---

## 16. Reliability and Error Handling

### Failure Categories

- Invalid user input
- Unsupported intent
- Missing financial data
- LLM timeout or invalid structured output
- MCP discovery or tool-call failure
- Calculation failure
- Retrieval failure
- Database failure
- Observability-service failure

### Expected Behavior

- Do not fabricate a result when a dependency fails.
- Return a stable error code and user-friendly message.
- Preserve request and trace identifiers.
- Log technical details without exposing secrets.
- Retry only transient model or network failures with bounded attempts.
- Do not retry deterministic validation failures.
- Keep dashboard read-only summary endpoints available where possible if the AI path is unavailable.

---

## 17. Testing Strategy

### 17.1 Unit Tests

- Financial formulas
- Goal-status rules
- Scenario calculations
- Pydantic schemas
- Graph routing functions
- Guardrails
- Retrieval filters
- UI components

### 17.2 Integration Tests

- API to agent
- Agent to MCP server
- MCP server to financial services
- Financial services to PostgreSQL
- Ingestion to pgvector
- Retriever to agent
- LangSmith instrumentation configuration

### 17.3 Contract Tests

- MCP tool schemas
- API response schemas
- Agent structured outputs
- UI and API compatibility

### 17.4 Journey Tests

- Retirement status
- Retirement risk investigation
- Car purchase analysis
- Priority change
- SIP increase
- Emergency-fund RAG answer
- Transaction-action rejection

### 17.5 RAG Evaluation

- Correct source retrieval
- Context relevance
- Grounded answer checks
- Citation presence
- Unsupported-answer rejection

### 17.6 Agent Evaluation

- Correct intent route
- Correct tool selection
- No calculation without tools
- Schema validity
- Evidence consistency
- Safe action handling

---

## 18. Gradual Phase 1 Implementation Plan

Phase 1 will be implemented in increments. Each increment must leave a runnable and testable system. Journey-level LLDs will define the implementation details within the relevant increment.

```mermaid
flowchart LR
    I0[Increment 0
Architecture and Contracts]
    I1[Increment 1
Foundation and Seeded Data]
    I2[Increment 2
Dashboard Read Model]
    I3[Increment 3
Deterministic Financial Tools]
    I4[Increment 4
LLM and Structured Output]
    I5[Increment 5
LangGraph Manager Agent]
    I6[Increment 6
MCP Integration]
    I7[Increment 7
RAG Knowledge Flow]
    I8[Increment 8
Decision and Priority Journeys]
    I9[Increment 9
LangSmith and Evaluations]
    I10[Increment 10
End-to-End Demo Hardening]

    I0 --> I1 --> I2 --> I3 --> I4 --> I5 --> I6 --> I7 --> I8 --> I9 --> I10
```

## 18.1 Increment 0 - Architecture and Contracts

### Objective

Create the technical baseline before implementing journeys.

### Deliverables

- Repository structure
- Docker Compose skeleton
- Environment-variable contract
- Coding and formatting standards
- Common response envelope
- Initial intent types
- Initial MCP tool catalogue
- Architecture Decision Records
- CI checks for linting and tests

### Exit Criteria

- All services start with placeholder health endpoints.
- Shared schemas can be imported or generated.
- Local environment setup is documented.

---

## 18.2 Increment 1 - Foundation and Seeded Data

### Objective

Create the operational data foundation for the demo user.

### Deliverables

- PostgreSQL and pgvector container
- Alembic migrations
- Seeded demo user
- Seeded assets, liabilities, cash flow, goals, priorities, and alerts
- Repository and service abstractions
- Demo-data reset command

### Exit Criteria

- Seed scripts produce the same baseline state.
- Domain services can retrieve the seeded profile and goals.
- No AI dependency is required yet.

---

## 18.3 Increment 2 - Dashboard Read Model

### Objective

Build a usable dashboard before connecting the agent.

### Deliverables

- Next.js shell and navigation
- Financial summary cards
- Goal cards
- Alert cards
- Recent-decision placeholder
- Dashboard read APIs
- Loading and error states

### Exit Criteria

- The dashboard renders seeded data end to end.
- The UI does not access the database directly.
- API responses are schema validated.

---

## 18.4 Increment 3 - Deterministic Financial Tools

### Objective

Implement the trusted calculation foundation needed by all AI journeys.

### Deliverables

- Net-worth calculation
- Cash-flow summary
- Goal projection required by MVP
- Goal-gap calculation
- Required-contribution calculation if required by selected demo
- Purchase simulation
- SIP-change simulation
- Scenario comparison
- Unit and golden-data tests

### Exit Criteria

- Calculations are repeatable for seeded data.
- Currency calculations use defined precision and rounding.
- Each tool returns structured data with assumptions.

---

## 18.5 Increment 4 - LLM and Structured Output Foundation

### Objective

Connect the configurable LLM without building the full graph.

### Deliverables

- Provider-neutral model configuration
- Prompt templates
- Pydantic response schemas
- Structured-output validation
- Input and output guardrails
- Controlled model-error handling

### Exit Criteria

- A model request returns a valid supported response type.
- Invalid model output is rejected or repaired in a bounded way.
- No financial number is accepted without corresponding tool evidence.

---

## 18.6 Increment 5 - LangGraph Financial Manager

### Objective

Implement one stateful Financial Manager Agent.

### Deliverables

- Typed graph state
- Input-guardrail node
- Intent-routing node
- Financial-context node
- Tool-selection node
- Validation node
- Response-generation node
- Controlled-error node
- Initial goal-status and goal-risk journeys

### Exit Criteria

- The retirement-status journey works end to end.
- The retirement-risk journey invokes multiple tools.
- Graph routes can be observed in local logs.

---

## 18.7 Increment 6 - MCP Integration

### Objective

Decouple agent orchestration from financial service implementation.

### Deliverables

- Financial MCP server
- Tool discovery
- Profile, goal, calculation, scenario, and priority tool groups
- MCP client within the agent service
- Input and output schema validation
- Timeout and error mapping
- MCP contract tests

### Exit Criteria

- The agent uses MCP for approved financial capabilities.
- Direct agent access to financial repositories is removed.
- MCP tools can be listed and demonstrated.

---

## 18.8 Increment 7 - RAG Knowledge Flow

### Objective

Implement grounded financial education answers.

### Deliverables

- Curated source documents
- Ingestion pipeline
- Chunking and metadata strategy
- Embedding generation
- pgvector storage
- Retriever
- RAG route in LangGraph
- Source rendering in UI
- Retrieval evaluation set

### Exit Criteria

- Emergency-fund questions return grounded answers.
- Sources are visible in the response.
- If relevant context is not found, the system does not invent an answer.

---

## 18.9 Increment 8 - Decision, Priority, and Scenario Journeys

### Objective

Complete the high-impact agentic demo flows.

### Deliverables

- Car-purchase decision journey
- Buy-now, buy-later, and lower-budget scenarios
- Goal-priority change journey
- Cross-goal impact presentation
- SIP-change scenario
- Scenario comparison UI
- Relevant journey tests

### Exit Criteria

- All selected MVP journeys work from dashboard to deterministic tools and back.
- Trade-offs are rendered from structured responses.
- Protected-goal constraints are respected by the demo logic.

---

## 18.10 Increment 9 - LangSmith, Metrics, and Evaluation

### Objective

Make the GenAI flow observable and measurable.

### Deliverables

- LangSmith project configuration
- Trace propagation
- Node and tool metadata
- Redaction rules
- Goal, decision, and RAG evaluation datasets
- Basic evaluators
- Prometheus metrics
- Grafana dashboard

### Exit Criteria

- A presenter can open a trace for each primary journey.
- Tool calls and retrieval steps are visible.
- Evaluation results can be shown for selected test cases.

---

## 18.11 Increment 10 - End-to-End Demo Hardening

### Objective

Prepare a stable, repeatable Phase 1 demonstration.

### Deliverables

- Complete Docker Compose startup
- Seed and reset process
- Demo-script prompts
- Graceful failure messages
- UI polish
- Automated journey tests
- Security and secret review
- HLD and LLD links
- Known limitations

### Exit Criteria

- The complete environment starts from documented commands.
- All demo journeys pass against seeded data.
- No external financial transaction can be executed.
- All values shown in demos are tool-backed or clearly identified assumptions.

---

## 19. LLD Decomposition Plan

Journey-wise LLDs will be produced after this HLD. Each LLD should include sequence details, APIs, graph nodes, state changes, tool schemas, database access, formulas, prompts, validation, test cases, and error paths.

### Proposed LLD Set

1. **LLD-01: Platform Foundation and Seeded Financial Profile**
2. **LLD-02: Dashboard and Financial Briefing**
3. **LLD-03: Deterministic Financial Calculation Tools**
4. **LLD-04: Goal Status and Goal-Risk Investigation Journey**
5. **LLD-05: Financial MCP Server and Tool Contracts**
6. **LLD-06: RAG Knowledge Ingestion and Question-Answering Journey**
7. **LLD-07: Purchase Decision and Scenario Comparison Journey**
8. **LLD-08: Goal Priority Change and Cross-Goal Impact Journey**
9. **LLD-09: SIP Change What-If Journey**
10. **LLD-10: LangSmith Tracing, Evaluation, Guardrails, and Demo Hardening**

This sequence keeps the HLD stable while allowing each journey to be implemented and documented independently.

---

## 20. Key Architecture Decisions

### ADR-01: Python-First Phase 1 Backend

Use Python for the API, agent, MCP server, RAG, and financial tools to minimize cross-runtime integration during the GenAI showcase.

### ADR-02: One Financial Manager Agent

Use one LangGraph-based agent with modular nodes and tools. Do not create multiple autonomous agents in Phase 1.

### ADR-03: MCP as the Financial Capability Boundary

The agent accesses financial capabilities through MCP. It does not call repositories or calculation services directly.

### ADR-04: PostgreSQL Plus pgvector

Use one PostgreSQL deployment for operational data and vector storage in the local MVP while maintaining logical schema separation.

### ADR-05: Deterministic Calculation Boundary

All numerical financial values must be produced by deterministic tools, not generated by the LLM.

### ADR-06: Provider-Neutral LLM Adapter

Model and embedding providers are selected through configuration. Domain and UI components do not depend directly on a provider SDK.

### ADR-07: Structured Responses

The UI consumes versioned response schemas. Free-form model text is not used as the sole dashboard contract.

### ADR-08: External Observability With Data Minimization

Use LangSmith for AI traces and Prometheus/Grafana for application metrics. Redact sensitive financial data where it is not required.

---

## 21. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| LLM invents financial values | Incorrect or misleading output | Require deterministic evidence and schema validation |
| Agent picks the wrong tool | Incorrect workflow | Explicit intent routes, tool allowlist, and evaluation cases |
| MCP adds implementation complexity | Delays MVP | Introduce MCP after deterministic tools are stable |
| RAG retrieves weak context | Poor knowledge answer | Curated corpus, metadata filters, retrieval tests, and no-answer behavior |
| Sensitive data appears in traces | Privacy concern | Redaction, data minimization, and trace review |
| Too many technologies reduce demo stability | Unreliable showcase | Incremental implementation with exit criteria |
| UI becomes coupled to model prose | Fragile rendering | Versioned structured-response contracts |
| Seeded results change unexpectedly | Non-repeatable demo | Fixed assumptions, golden test data, and reset scripts |
| External model is unavailable | AI journeys fail | Controlled error handling and documented dependency |
| Scope expands into a full fintech product | MVP delay | Keep live integrations and advanced finance outside Phase 1 |

---

## 22. Phase 1 Completion Criteria

Phase 1 architecture is complete when:

- The dashboard, API, agent, MCP server, RAG worker, database, and observability components run locally.
- The dashboard displays seeded financial state.
- One Financial Manager Agent handles all supported intents.
- LangGraph controls routing and workflow state.
- LangChain provides model, tool, retrieval, and structured-output integrations.
- All financial capabilities used by the agent are exposed through MCP.
- Financial calculations are deterministic and tested.
- RAG answers include sources.
- The primary journeys return validated structured responses.
- LangSmith shows traces for primary journeys.
- Prometheus and Grafana show local service metrics.
- Guardrails reject transaction-execution requests.
- The demo can be reset and replayed against the same seeded profile.
- Known assumptions and limitations are documented.

---

## 23. Final Architecture Summary

Finexa AI Phase 1 will be a modular, Python-first Agentic AI MVP with a Next.js dashboard. The Financial Manager Agent will use LangGraph for orchestration, LangChain for model and retrieval components, MCP for standardized financial tools, deterministic services for numerical calculations, PostgreSQL for operational state, pgvector for financial knowledge retrieval, and LangSmith for AI observability.

Implementation will proceed incrementally from contracts and seeded data to dashboard, deterministic tools, LLM integration, LangGraph, MCP, RAG, decision journeys, observability, and final demo hardening. Journey-specific LLDs will define the implementation details without changing the high-level separation of concerns established in this document.
