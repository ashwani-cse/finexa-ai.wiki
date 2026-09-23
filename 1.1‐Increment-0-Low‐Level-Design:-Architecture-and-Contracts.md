# Finexa AI

## Increment 0 Low-Level Design: Architecture and Contracts

**Document Version:** 1.0  
**Document Type:** Low-Level Design  
**Phase:** Phase 1, GenAI and Agentic AI MVP  
**Increment:** 0, Architecture and Contracts  
**Status:** Implementation Baseline  
**Parent Document:** Finexa AI Phase 1 HLD v1.0

---

## 1. Purpose

This document defines the implementation-level design for Increment 0 of Finexa AI Phase 1.

Increment 0 creates the repository, service skeletons, shared contracts, local development environment, quality gates, and architectural rules required by later journeys. It intentionally does **not** implement financial calculations, database entities, LangGraph journeys, RAG ingestion, or real MCP tools.

When Increment 0 is complete, every planned service will start locally, expose a health endpoint, use the same request-correlation conventions, pass automated quality checks, and provide stable contract placeholders for subsequent LLDs.

---

## 2. Increment Objective

Create a runnable engineering foundation that allows later increments to be developed independently without repeatedly changing project structure or cross-service conventions.

### Increment 0 must deliver

- Monorepo structure
- Frontend skeleton
- FastAPI application API skeleton
- Agent service skeleton
- MCP server skeleton
- RAG worker skeleton
- Shared Python contracts package
- Shared TypeScript contracts package or generated types
- Docker Compose development baseline
- Environment-variable contract
- Health and readiness conventions
- Correlation and trace identifiers
- Error-response contract
- Agent-response envelope
- Initial intent and response type enumerations
- Initial MCP tool catalogue
- Logging and minimal metrics conventions
- Test directory and starter tests
- CI quality gates
- Architecture Decision Records
- Developer commands and Definition of Done

---

## 3. Out of Scope

Increment 0 will not include:

- PostgreSQL tables or migrations
- Seeded financial data
- Financial formulas
- Goal projection logic
- LangGraph workflow implementation
- LLM provider calls
- Actual MCP financial tools
- RAG chunking, embeddings, or vector search
- LangSmith production traces
- Dashboard business widgets
- Authentication or authorization
- Financial transaction execution
- Cloud deployment

Placeholders may exist for these capabilities, but they must not contain speculative business logic.

---

## 4. Implementation Principles

1. **Runnable from the first increment:** Every service must start and report health.
2. **Contracts before business logic:** Shared envelopes and enums are created before journeys.
3. **Independent boundaries:** UI, API, agent, MCP, and RAG worker remain separate deployable processes.
4. **No direct UI-to-database access:** The UI communicates only with the Application API.
5. **No direct agent-to-database access:** Future financial capability access will occur through MCP.
6. **Provider neutrality:** No LLM provider SDK is coupled to domain contracts in Increment 0.
7. **Configuration from environment:** No environment-specific value is hardcoded.
8. **Safe defaults:** Optional external integrations remain disabled until configured.
9. **Versioned APIs and contracts:** Public paths use `/api/v1` and envelopes include a schema version.
10. **Implementation simplicity:** Avoid frameworks or infrastructure not required by the Phase 1 HLD.

---

## 5. Increment 0 Component Diagram

```mermaid
flowchart LR
    DEV[Developer] --> COMPOSE[Docker Compose]

    COMPOSE --> WEB[finexa-web\nNext.js and TypeScript]
    COMPOSE --> API[finexa-api\nFastAPI]
    COMPOSE --> AGENT[finexa-agent\nFastAPI placeholder]
    COMPOSE --> MCP[finexa-mcp\nMCP server placeholder]
    COMPOSE --> RAG[finexa-rag-worker\nWorker placeholder]

    WEB -->|GET /api/v1/health| API
    API -->|GET /internal/health| AGENT
    AGENT -. future MCP connection .-> MCP

    CONTRACTS[Shared Contracts] --> WEB
    CONTRACTS --> API
    CONTRACTS --> AGENT
    CONTRACTS --> MCP

    TESTS[Automated Tests] --> WEB
    TESTS --> API
    TESTS --> AGENT
    TESTS --> MCP

    CI[CI Quality Gates] --> TESTS
```

### Increment 0 behavior

- The browser loads the frontend shell.
- The frontend checks the Application API health endpoint.
- The Application API checks its own liveness and can optionally include downstream readiness.
- The agent service exposes placeholder health and metadata endpoints.
- The MCP server starts with zero business tools or a single non-business diagnostic tool.
- The RAG worker starts in no-op mode and verifies configuration only.

---

## 6. Repository Design

### 6.1 Final Increment 0 structure

```text
finexa-ai/
├── apps/
│   ├── web/
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   └── health/page.tsx
│   │   ├── components/
│   │   │   ├── app-shell.tsx
│   │   │   └── service-status.tsx
│   │   ├── lib/
│   │   │   ├── api-client.ts
│   │   │   ├── config.ts
│   │   │   └── contracts.ts
│   │   ├── tests/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── next.config.mjs
│   │   ├── eslint.config.mjs
│   │   └── Dockerfile
│   │
│   ├── api/
│   │   ├── src/finexa_api/
│   │   │   ├── main.py
│   │   │   ├── config.py
│   │   │   ├── dependencies.py
│   │   │   ├── middleware/
│   │   │   │   ├── correlation.py
│   │   │   │   └── error_handler.py
│   │   │   ├── routers/
│   │   │   │   ├── health.py
│   │   │   │   └── metadata.py
│   │   │   └── services/
│   │   │       └── downstream_health.py
│   │   ├── tests/
│   │   ├── pyproject.toml
│   │   └── Dockerfile
│   │
│   ├── agent/
│   │   ├── src/finexa_agent/
│   │   │   ├── main.py
│   │   │   ├── config.py
│   │   │   ├── routers/
│   │   │   │   ├── health.py
│   │   │   │   └── metadata.py
│   │   │   └── graph/
│   │   │       └── README.md
│   │   ├── tests/
│   │   ├── pyproject.toml
│   │   └── Dockerfile
│   │
│   ├── mcp-server/
│   │   ├── src/finexa_mcp/
│   │   │   ├── server.py
│   │   │   ├── config.py
│   │   │   ├── registry.py
│   │   │   └── tools/
│   │   │       └── README.md
│   │   ├── tests/
│   │   ├── pyproject.toml
│   │   └── Dockerfile
│   │
│   └── rag-worker/
│       ├── src/finexa_rag_worker/
│       │   ├── main.py
│       │   ├── config.py
│       │   └── pipeline/
│       │       └── README.md
│       ├── tests/
│       ├── pyproject.toml
│       └── Dockerfile
│
├── packages/
│   ├── python/
│   │   ├── finexa_contracts/
│   │   │   ├── pyproject.toml
│   │   │   └── src/finexa_contracts/
│   │   │       ├── __init__.py
│   │   │       ├── common.py
│   │   │       ├── enums.py
│   │   │       ├── errors.py
│   │   │       ├── health.py
│   │   │       ├── requests.py
│   │   │       └── responses.py
│   │   └── finexa_observability/
│   │       ├── pyproject.toml
│   │       └── src/finexa_observability/
│   │           ├── logging.py
│   │           └── context.py
│   └── typescript/
│       └── contracts/
│           ├── src/index.ts
│           ├── package.json
│           └── tsconfig.json
│
├── tests/
│   ├── contracts/
│   ├── integration/
│   └── smoke/
│
├── docs/
│   ├── requirements/
│   ├── hld/
│   ├── lld/
│   └── adr/
│       ├── 0001-python-first-backend.md
│       ├── 0002-single-manager-agent.md
│       ├── 0003-mcp-capability-boundary.md
│       ├── 0004-postgresql-pgvector.md
│       ├── 0005-structured-response-contracts.md
│       └── 0006-monorepo-and-service-boundaries.md
│
├── infra/
│   ├── docker/
│   ├── prometheus/
│   └── grafana/
│
├── scripts/
│   ├── bootstrap.sh
│   ├── check.sh
│   ├── test.sh
│   └── smoke-test.sh
│
├── .github/workflows/ci.yml
├── .env.example
├── .gitignore
├── .editorconfig
├── docker-compose.yml
├── Makefile
├── pyproject.toml
├── package.json
├── README.md
└── CONTRIBUTING.md
```

### 6.2 Naming conventions

| Item | Convention | Example |
|---|---|---|
| Repository | kebab-case | `finexa-ai` |
| Python packages | snake_case | `finexa_contracts` |
| Python classes | PascalCase | `AgentResponse` |
| Python functions | snake_case | `get_health_status` |
| TypeScript files | kebab-case | `service-status.tsx` |
| React components | PascalCase | `ServiceStatus` |
| Environment variables | upper snake case | `FINEXA_ENV` |
| API JSON fields | camelCase | `requestId` |
| Internal Python fields | snake_case with aliases | `request_id` |
| Docker services | kebab-case | `finexa-agent` |
| Trace attributes | dot notation | `finexa.request.id` |

---

## 7. Service Responsibilities

## 7.1 `finexa-web`

### Increment 0 responsibility

- Render a Finexa AI application shell.
- Show the service name, environment, version, and API connectivity.
- Call only the Application API.
- Display controlled loading and connection-failure states.

### Initial routes

```text
/           Application landing shell
/health     UI view of Application API health
```

### Dependencies

- Next.js
- React
- TypeScript
- Tailwind CSS
- Vitest
- React Testing Library

---

## 7.2 `finexa-api`

### Increment 0 responsibility

- Act as the only public backend entry point for the web application.
- Expose health, readiness, and metadata endpoints.
- Add request and correlation identifiers.
- Return the common error contract.
- Provide a placeholder internal client for the agent service.

### Initial routes

```text
GET /api/v1/health/live
GET /api/v1/health/ready
GET /api/v1/metadata
```

### Dependencies

- FastAPI
- Uvicorn
- Pydantic Settings
- HTTPX
- Pytest

---

## 7.3 `finexa-agent`

### Increment 0 responsibility

- Start as an independent internal service.
- Expose liveness, readiness, and metadata.
- Define the future graph package boundary.
- Load agent-related configuration without invoking an LLM.
- Return `NOT_IMPLEMENTED` for future chat invocation if a placeholder endpoint is retained.

### Initial routes

```text
GET /internal/health/live
GET /internal/health/ready
GET /internal/metadata
```

No public chat endpoint is required in Increment 0.

---

## 7.4 `finexa-mcp`

### Increment 0 responsibility

- Start an MCP-compatible process.
- Define tool registry and tool naming conventions.
- Return server information during protocol initialization.
- Expose no financial business implementation.
- Optionally expose `get_system_status` as a diagnostic-only tool.

### Initial tool catalogue status

| Tool | Increment 0 state |
|---|---|
| `get_system_status` | Optional diagnostic implementation |
| `get_financial_profile` | Declared for later implementation |
| `get_goals` | Declared for later implementation |
| `calculate_goal_projection` | Declared for later implementation |
| `simulate_purchase` | Declared for later implementation |
| `compare_scenarios` | Declared for later implementation |

Business placeholders must not return fabricated financial data.

---

## 7.5 `finexa-rag-worker`

### Increment 0 responsibility

- Start in configuration-validation or no-op mode.
- Define the future ingestion-pipeline package boundary.
- Validate that source and processed directories are accessible.
- Exit successfully in `validate` mode when configuration is valid.

### Initial commands

```text
python -m finexa_rag_worker.main validate
python -m finexa_rag_worker.main noop
```

No document ingestion occurs in Increment 0.

---

## 8. Shared Contract Design

## 8.1 Contract version

All public response envelopes will carry:

```json
{
  "schemaVersion": "1.0"
}
```

Breaking contract changes require a new major schema version. Additive fields may remain within the same major version when consumers tolerate unknown fields.

## 8.2 Core identifiers

All identifiers are strings at API boundaries.

| Field | Source | Format |
|---|---|---|
| `requestId` | API | UUID |
| `correlationId` | Caller or API | UUID or validated caller value |
| `conversationId` | UI or future API | UUID |
| `traceId` | Observability integration | Provider trace identifier |
| `userId` | Demo context | Stable configured identifier |

## 8.3 Initial enums

```python
from enum import StrEnum

class Environment(StrEnum):
    LOCAL = "local"
    TEST = "test"
    DEVELOPMENT = "development"

class ServiceStatus(StrEnum):
    UP = "UP"
    DEGRADED = "DEGRADED"
    DOWN = "DOWN"

class IntentType(StrEnum):
    GOAL_STATUS = "GOAL_STATUS"
    GOAL_INVESTIGATION = "GOAL_INVESTIGATION"
    PURCHASE_DECISION = "PURCHASE_DECISION"
    PRIORITY_CHANGE = "PRIORITY_CHANGE"
    SIP_SCENARIO = "SIP_SCENARIO"
    FINANCIAL_KNOWLEDGE = "FINANCIAL_KNOWLEDGE"
    UNSUPPORTED = "UNSUPPORTED"

class AgentResponseType(StrEnum):
    DASHBOARD_BRIEFING = "DASHBOARD_BRIEFING"
    GOAL_ANALYSIS = "GOAL_ANALYSIS"
    GOAL_INVESTIGATION = "GOAL_INVESTIGATION"
    PURCHASE_IMPACT = "PURCHASE_IMPACT"
    PRIORITY_IMPACT = "PRIORITY_IMPACT"
    SCENARIO_COMPARISON = "SCENARIO_COMPARISON"
    KNOWLEDGE_ANSWER = "KNOWLEDGE_ANSWER"
    CONTROLLED_ERROR = "CONTROLLED_ERROR"
    ACTION_REJECTED = "ACTION_REJECTED"
```

These values establish vocabulary only. They do not imply implemented journeys in Increment 0.

## 8.4 Health response

```json
{
  "schemaVersion": "1.0",
  "service": "finexa-api",
  "status": "UP",
  "version": "0.1.0",
  "environment": "local",
  "timestamp": "2026-09-23T09:30:00Z",
  "checks": [
    {
      "name": "process",
      "status": "UP",
      "message": "Service process is running"
    }
  ]
}
```

### Rules

- Liveness verifies the process can respond.
- Readiness verifies mandatory configured dependencies.
- An optional dependency failure may return `DEGRADED`.
- A required dependency failure returns `DOWN` with HTTP 503.
- Timestamps use UTC ISO 8601.

## 8.5 Error response

```json
{
  "schemaVersion": "1.0",
  "requestId": "0fb24877-3b14-4522-9bb8-4d5fb4495572",
  "correlationId": "0fb24877-3b14-4522-9bb8-4d5fb4495572",
  "error": {
    "code": "FINEXA-API-VALIDATION-001",
    "category": "VALIDATION",
    "message": "The request is invalid.",
    "details": [
      {
        "field": "message",
        "reason": "Field is required"
      }
    ],
    "retryable": false
  },
  "timestamp": "2026-09-23T09:30:00Z"
}
```

### Error categories

```text
VALIDATION
AUTHENTICATION
AUTHORIZATION
NOT_FOUND
CONFLICT
DEPENDENCY
TIMEOUT
RATE_LIMIT
INTERNAL
NOT_IMPLEMENTED
```

### Error-code pattern

```text
FINEXA-<SERVICE>-<CATEGORY>-<NUMBER>
```

Examples:

```text
FINEXA-API-VALIDATION-001
FINEXA-AGENT-NOT_IMPLEMENTED-001
FINEXA-MCP-DEPENDENCY-001
```

## 8.6 Agent response envelope

The complete journey-specific schemas will be defined later. Increment 0 creates only the stable envelope.

```json
{
  "schemaVersion": "1.0",
  "requestId": "string",
  "correlationId": "string",
  "conversationId": "string",
  "type": "CONTROLLED_ERROR",
  "status": "NOT_IMPLEMENTED",
  "summary": "This journey has not been implemented in Increment 0.",
  "details": {},
  "reasons": [],
  "impacts": [],
  "scenarios": [],
  "actions": [],
  "assumptions": [],
  "sources": [],
  "disclaimer": "Finexa AI provides decision support and does not execute financial transactions.",
  "traceId": null,
  "timestamp": "2026-09-23T09:30:00Z"
}
```

### Validation rules

- Unknown response types are rejected.
- `requestId`, `correlationId`, `type`, `status`, `summary`, and `timestamp` are mandatory.
- Lists default to empty lists, not `null`.
- `details` defaults to an empty object.
- `sources` may be populated only by source-backed flows in later increments.
- Currency values must not be represented as binary floating-point numbers in future contracts.

---

## 9. API Design

## 9.1 Public Application API

### `GET /api/v1/health/live`

Purpose: Container and process liveness.

Responses:

```text
200 UP
```

No downstream call is made.

### `GET /api/v1/health/ready`

Purpose: Readiness for UI traffic.

Increment 0 checks:

- API configuration loaded
- Agent service reachable when `AGENT_REQUIRED=true`

Responses:

```text
200 UP or DEGRADED
503 DOWN
```

### `GET /api/v1/metadata`

Purpose: Non-sensitive build and runtime metadata.

```json
{
  "schemaVersion": "1.0",
  "service": "finexa-api",
  "version": "0.1.0",
  "environment": "local",
  "buildCommit": "unknown",
  "capabilities": [
    "health",
    "metadata"
  ]
}
```

## 9.2 Internal Agent API

### `GET /internal/health/live`

No dependency check.

### `GET /internal/health/ready`

Checks configuration only. LLM is not required in Increment 0.

### `GET /internal/metadata`

Returns declared future capabilities without claiming implementation.

```json
{
  "service": "finexa-agent",
  "version": "0.1.0",
  "implementedCapabilities": [
    "health",
    "metadata"
  ],
  "plannedCapabilities": [
    "intent-routing",
    "mcp-tool-calling",
    "rag-routing",
    "structured-output"
  ]
}
```

## 9.3 Headers

### Accepted request headers

```text
X-Correlation-ID
X-Request-ID
```

### Returned response headers

```text
X-Correlation-ID
X-Request-ID
X-Finexa-Schema-Version
```

### Identifier rules

1. If a valid `X-Correlation-ID` is supplied, preserve it.
2. Otherwise generate a UUID.
3. Always generate a new request ID unless a trusted internal caller supplies one according to policy.
4. Propagate both identifiers to downstream HTTP and MCP metadata where supported.

---

## 10. MCP Contract Catalogue

Increment 0 defines naming, grouping, ownership, and future schemas. Only a diagnostic tool may be executable.

## 10.1 Tool naming convention

```text
verb_noun
```

Examples:

```text
get_financial_profile
calculate_goal_projection
simulate_purchase
compare_scenarios
```

## 10.2 Catalogue

| Tool | Category | Mode | Owner | Planned increment |
|---|---|---|---|---|
| `get_system_status` | Diagnostic | Read | MCP Server | 0 optional |
| `get_financial_profile` | Profile | Read | Profile Service | 6 |
| `get_assets` | Profile | Read | Asset Service | 6 |
| `get_liabilities` | Profile | Read | Liability Service | 6 |
| `get_cashflow` | Profile | Read | Cash Flow Service | 6 |
| `get_goals` | Goal | Read | Goal Service | 6 |
| `get_goal` | Goal | Read | Goal Service | 6 |
| `calculate_net_worth` | Calculation | Read | Calculation Engine | 6 |
| `calculate_goal_projection` | Calculation | Read | Calculation Engine | 6 |
| `calculate_goal_gap` | Calculation | Read | Calculation Engine | 6 |
| `calculate_required_contribution` | Calculation | Read | Calculation Engine | 6 |
| `simulate_purchase` | Scenario | Read | Scenario Engine | 8 |
| `simulate_sip_change` | Scenario | Read | Scenario Engine | 8 |
| `compare_scenarios` | Scenario | Read | Scenario Engine | 8 |
| `update_goal_priority` | Demo state | Controlled write | Goal Service | 8 |
| `set_goal_protection` | Demo state | Controlled write | Goal Service | 8 |

## 10.3 Diagnostic tool example

Input:

```json
{}
```

Output:

```json
{
  "service": "finexa-mcp",
  "status": "UP",
  "version": "0.1.0",
  "businessToolsImplemented": false
}
```

The diagnostic tool must never return seeded or invented financial information.

---

## 11. Configuration Design

## 11.1 `.env.example`

```dotenv
# General
FINEXA_ENV=local
FINEXA_LOG_LEVEL=INFO
FINEXA_SCHEMA_VERSION=1.0
FINEXA_BUILD_COMMIT=unknown

# Web
NEXT_PUBLIC_FINEXA_API_BASE_URL=http://localhost:8000

# Application API
FINEXA_API_HOST=0.0.0.0
FINEXA_API_PORT=8000
FINEXA_AGENT_BASE_URL=http://finexa-agent:8010
FINEXA_AGENT_REQUIRED=false
FINEXA_HTTP_TIMEOUT_SECONDS=10

# Agent
FINEXA_AGENT_HOST=0.0.0.0
FINEXA_AGENT_PORT=8010
FINEXA_MCP_BASE_URL=http://finexa-mcp:8020
FINEXA_LLM_PROVIDER=disabled
FINEXA_LLM_MODEL=
FINEXA_LLM_API_KEY=

# MCP
FINEXA_MCP_HOST=0.0.0.0
FINEXA_MCP_PORT=8020
FINEXA_MCP_TRANSPORT=streamable-http

# RAG worker
FINEXA_KNOWLEDGE_SOURCE_DIR=/app/knowledge/source
FINEXA_KNOWLEDGE_PROCESSED_DIR=/app/knowledge/processed
FINEXA_EMBEDDING_PROVIDER=disabled
FINEXA_EMBEDDING_MODEL=
FINEXA_EMBEDDING_API_KEY=

# Database reserved for Increment 1
FINEXA_DATABASE_URL=postgresql+psycopg://finexa:finexa@postgres:5432/finexa

# LangSmith reserved for Increment 9
LANGSMITH_TRACING=false
LANGSMITH_API_KEY=
LANGSMITH_PROJECT=finexa-ai-local

# Observability
FINEXA_METRICS_ENABLED=true
FINEXA_METRICS_PORT=9090
```

## 11.2 Configuration rules

- Every service uses a typed settings class.
- Startup fails on missing mandatory settings.
- Optional integrations use an explicit `disabled` state.
- Secret values must not appear in logs or metadata endpoints.
- Public browser variables are limited to non-secret values.
- Configuration tests verify defaults and mandatory-field behavior.

---

## 12. Local Runtime Design

## 12.1 Docker Compose services

```yaml
services:
  finexa-web:
    build: ./apps/web
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_FINEXA_API_BASE_URL: http://localhost:8000
    depends_on:
      finexa-api:
        condition: service_healthy

  finexa-api:
    build:
      context: .
      dockerfile: apps/api/Dockerfile
    ports:
      - "8000:8000"
    env_file: .env
    depends_on:
      finexa-agent:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/v1/health/live"]
      interval: 10s
      timeout: 3s
      retries: 5

  finexa-agent:
    build:
      context: .
      dockerfile: apps/agent/Dockerfile
    ports:
      - "8010:8010"
    env_file: .env
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8010/internal/health/live"]
      interval: 10s
      timeout: 3s
      retries: 5

  finexa-mcp:
    build:
      context: .
      dockerfile: apps/mcp-server/Dockerfile
    ports:
      - "8020:8020"
    env_file: .env

  finexa-rag-worker:
    build:
      context: .
      dockerfile: apps/rag-worker/Dockerfile
    env_file: .env
    command: ["python", "-m", "finexa_rag_worker.main", "noop"]
```

The exact MCP health mechanism must use the transport supported by the selected SDK. If an HTTP health route is not appropriate, Compose should use a process-level health check.

## 12.2 Startup sequence

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Compose as Docker Compose
    participant MCP as MCP Server
    participant Agent as Agent Service
    participant API as Application API
    participant Web as Web UI

    Dev->>Compose: docker compose up --build
    Compose->>MCP: Start process
    MCP-->>Compose: Healthy
    Compose->>Agent: Start service
    Agent-->>Compose: Healthy
    Compose->>API: Start service
    API->>Agent: Readiness check
    Agent-->>API: UP
    API-->>Compose: Healthy
    Compose->>Web: Start frontend
    Web->>API: Health request
    API-->>Web: UP
    Web-->>Dev: Finexa shell with service status
```

---

## 13. Logging and Observability Foundation

## 13.1 Structured log fields

Every backend log event should support:

```json
{
  "timestamp": "2026-09-23T09:30:00Z",
  "level": "INFO",
  "service": "finexa-api",
  "environment": "local",
  "event": "http_request_completed",
  "requestId": "string",
  "correlationId": "string",
  "traceId": null,
  "method": "GET",
  "path": "/api/v1/health/live",
  "statusCode": 200,
  "durationMs": 5
}
```

## 13.2 Prohibited log content

Do not log:

- API keys
- Database passwords
- Full authorization headers
- Future user financial profile payloads by default
- Complete model prompts by default
- Raw model responses containing sensitive context by default

## 13.3 Initial metrics

```text
finexa_http_requests_total
finexa_http_request_duration_seconds
finexa_service_info
finexa_downstream_health_status
```

Agent, MCP, RAG, and model-specific metrics will be added in their implementation increments.

---

## 14. Middleware Design

## 14.1 Correlation middleware

Pseudocode:

```python
async def correlation_middleware(request, call_next):
    correlation_id = valid_header_or_new_uuid(request, "X-Correlation-ID")
    request_id = new_uuid()

    bind_context(
        correlation_id=correlation_id,
        request_id=request_id,
    )

    response = await call_next(request)
    response.headers["X-Correlation-ID"] = correlation_id
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Finexa-Schema-Version"] = settings.schema_version
    return response
```

## 14.2 Error-handler middleware

Responsibilities:

- Map validation exceptions to HTTP 422.
- Map not-found exceptions to HTTP 404.
- Map dependency failures to HTTP 502 or 503.
- Map timeouts to HTTP 504.
- Map unexpected failures to HTTP 500.
- Return the common error envelope.
- Preserve request and correlation IDs.
- Log stack traces only on the server.

## 14.3 Request logging middleware

Responsibilities:

- Record method, path template, status, and duration.
- Exclude health endpoints from verbose logging if configured.
- Never log raw request bodies by default.

---

## 15. Frontend Design

## 15.1 Increment 0 page layout

```text
+----------------------------------------------------------+
| Finexa AI                         Environment: Local       |
+----------------------------------------------------------+
| Phase 1 Foundation                                      |
|                                                          |
| Service Connectivity                                     |
|  API       [UP]                                          |
|  Agent     [UP]                                          |
|  MCP       [NOT YET CONNECTED]                           |
|  RAG       [NOT YET IMPLEMENTED]                         |
|                                                          |
| Planned Capabilities                                     |
|  LangGraph | MCP | RAG | LangSmith | Structured Output   |
+----------------------------------------------------------+
```

## 15.2 UI component contracts

### `ServiceStatus`

```ts
type ServiceStatusProps = {
  name: string;
  status: "UP" | "DEGRADED" | "DOWN" | "NOT_IMPLEMENTED";
  message?: string;
};
```

### `ApiClient`

Responsibilities:

- Use configured API base URL.
- Apply request timeout.
- Parse the common error envelope.
- Expose typed health and metadata methods.
- Preserve response correlation IDs for support display.

---

## 16. Testing Design

## 16.1 Unit tests

### Python

- Settings defaults and mandatory validation
- Enum serialization
- Health response serialization
- Error-response serialization
- Correlation ID generation and preservation
- Error mapping

### TypeScript

- Health-response parsing
- API client handling of success and error envelopes
- `ServiceStatus` rendering
- Landing page states

## 16.2 Contract tests

Contract tests must validate that:

- Python health responses match the JSON contract.
- TypeScript can parse the same fixtures.
- Enum values are identical across Python and TypeScript.
- Empty arrays and objects use defined defaults.
- Invalid response types fail validation.

Recommended fixture location:

```text
tests/contracts/fixtures/
  health-up.json
  health-degraded.json
  error-validation.json
  agent-controlled-error.json
```

## 16.3 Integration tests

- API liveness returns HTTP 200.
- API readiness reports agent status.
- API propagates correlation ID.
- API creates request ID.
- Agent liveness returns HTTP 200.
- Frontend API client reads API health.
- MCP process starts and completes protocol initialization.
- RAG worker `validate` command succeeds for valid directories.

## 16.4 Smoke test

`scripts/smoke-test.sh` should:

1. Call API liveness.
2. Call API readiness.
3. Call API metadata.
4. Call agent liveness.
5. Verify expected HTTP codes and service names.
6. Verify correlation and request headers.
7. Return non-zero status on failure.

---

## 17. Code Quality and Tooling

## 17.1 Python

- Formatter and linter: Ruff
- Type checking: MyPy
- Tests: Pytest
- Coverage: pytest-cov
- Packaging: `pyproject.toml`
- Supported runtime: Python 3.12

Suggested root configuration:

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM"]

[tool.mypy]
python_version = "3.12"
strict = true

[tool.pytest.ini_options]
addopts = "-q --strict-markers"
```

## 17.2 TypeScript

- Strict TypeScript mode
- ESLint
- Prettier
- Vitest
- React Testing Library
- No implicit `any`

## 17.3 Commit and branch guidance

Suggested branch pattern:

```text
feature/inc0-repository-foundation
feature/inc0-contracts
feature/inc0-service-skeletons
feature/inc0-ci
```

Suggested commit format:

```text
feat(api): add health endpoints
feat(contracts): add common response envelope
chore(ci): add lint and test workflow
```

---

## 18. CI Pipeline

## 18.1 Pipeline diagram

```mermaid
flowchart LR
    PUSH[Push or Pull Request] --> PY[Python Checks]
    PUSH --> TS[TypeScript Checks]
    PUSH --> SEC[Secret and Dependency Checks]

    PY --> PYLINT[Ruff]
    PY --> TYPE[MyPy]
    PY --> PYTEST[Pytest]

    TS --> ESLINT[ESLint]
    TS --> TSC[Type Check]
    TS --> VITEST[Vitest]

    PYLINT --> BUILD[Build Containers]
    TYPE --> BUILD
    PYTEST --> BUILD
    ESLINT --> BUILD
    TSC --> BUILD
    VITEST --> BUILD
    SEC --> BUILD

    BUILD --> SMOKE[Compose Smoke Test]
    SMOKE --> DONE[Quality Gate Passed]
```

## 18.2 Required CI jobs

1. Python lint
2. Python type check
3. Python unit tests
4. TypeScript lint
5. TypeScript type check
6. TypeScript unit tests
7. Contract tests
8. Container builds
9. Docker Compose smoke test
10. Secret scan

## 18.3 Merge gate

A pull request cannot merge when any required job fails.

---

## 19. Architecture Decision Records

Each ADR uses this template:

```markdown
# ADR-NNNN: Decision title

## Status
Accepted

## Context
Why a decision is required.

## Decision
The selected approach.

## Consequences
Positive and negative consequences.

## Alternatives Considered
Other viable options and why they were not selected.
```

### Required Increment 0 ADRs

| ADR | Decision |
|---|---|
| 0001 | Python-first Phase 1 backend |
| 0002 | One Financial Manager Agent |
| 0003 | MCP as financial capability boundary |
| 0004 | PostgreSQL and pgvector for future operational and vector storage |
| 0005 | Structured response schemas as UI contract |
| 0006 | Monorepo with separate deployable services |

---

## 20. Implementation Tasks

## 20.1 Task 0.1: Initialize repository

- Create root folders.
- Add README, CONTRIBUTING, `.gitignore`, `.editorconfig`, and license decision placeholder.
- Add root Python and Node workspace configuration.
- Add Makefile.

### Acceptance criteria

- Repository structure matches this LLD.
- No generated build output is committed.
- Root README documents bootstrap and start commands.

## 20.2 Task 0.2: Create shared Python contracts

- Implement enums.
- Implement health models.
- Implement error envelope.
- Implement agent-response envelope.
- Add serialization tests.

### Acceptance criteria

- MyPy passes in strict mode.
- Contract tests pass.
- JSON aliases use camelCase externally.

## 20.3 Task 0.3: Create TypeScript contracts

- Define matching enums and interfaces.
- Add parsing or validation strategy.
- Add contract-fixture tests.

### Acceptance criteria

- Strict TypeScript checks pass.
- Shared fixtures parse successfully.

## 20.4 Task 0.4: Implement API skeleton

- Create FastAPI app factory.
- Add settings.
- Add middleware.
- Add liveness, readiness, and metadata routes.
- Add tests.

### Acceptance criteria

- Health endpoints return valid contracts.
- IDs are returned in headers and errors.
- Unexpected errors use the common error envelope.

## 20.5 Task 0.5: Implement agent skeleton

- Create independent FastAPI service.
- Add health and metadata routes.
- Create empty graph package with boundary documentation.
- Keep LLM disabled.

### Acceptance criteria

- Agent starts without an LLM key.
- Readiness identifies LLM as disabled but does not fail Increment 0.

## 20.6 Task 0.6: Implement MCP skeleton

- Initialize MCP server.
- Add registry boundary.
- Add server metadata.
- Optionally add diagnostic status tool.
- Add protocol startup test.

### Acceptance criteria

- MCP client can initialize and list only implemented tools.
- Planned financial tools are documented but not falsely advertised as implemented.

## 20.7 Task 0.7: Implement RAG worker skeleton

- Add typed settings.
- Add `validate` and `noop` modes.
- Validate source directories.
- Add tests.

### Acceptance criteria

- `validate` succeeds with valid directories.
- Missing required directory results in a clear non-zero failure.

## 20.8 Task 0.8: Implement web shell

- Create Next.js application.
- Add Finexa shell.
- Add service-status component.
- Connect API health.
- Add loading and failure states.

### Acceptance criteria

- Browser displays API health.
- API unavailability results in a controlled UI state.

## 20.9 Task 0.9: Add Docker Compose

- Add service Dockerfiles.
- Add Compose dependencies and health checks.
- Add `.env.example`.
- Add local volume strategy where required.

### Acceptance criteria

- `docker compose up --build` starts all Increment 0 services.
- Containers use non-root users where practical.
- Services have bounded startup health checks.

## 20.10 Task 0.10: Add CI and smoke tests

- Implement workflow jobs.
- Add smoke-test script.
- Add container build validation.
- Add secret scan.

### Acceptance criteria

- CI passes from a clean checkout.
- A deliberately failing test blocks merge.

## 20.11 Task 0.11: Add ADRs and documentation

- Create required ADRs.
- Link HLD and LLD from README.
- Document local commands and known limitations.

### Acceptance criteria

- Decisions are discoverable.
- A new developer can start the skeleton using documented commands.

---

## 21. Recommended Developer Commands

```makefile
.PHONY: bootstrap up down logs lint typecheck test check smoke clean

bootstrap:
	./scripts/bootstrap.sh

up:
	docker compose up --build

down:
	docker compose down --remove-orphans

logs:
	docker compose logs -f

lint:
	ruff check .
	npm run lint

typecheck:
	mypy apps packages/python
	npm run typecheck

test:
	pytest
	npm run test

check: lint typecheck test

smoke:
	./scripts/smoke-test.sh

clean:
	docker compose down -v --remove-orphans
```

The exact package-manager commands may be adjusted during implementation, but the developer experience must retain equivalent single-command operations.

---

## 22. Security Baseline

Increment 0 must establish:

- `.env` excluded from Git.
- `.env.example` contains no secrets.
- Secret scanning in CI.
- No secrets in Docker images.
- No raw environment dump in metadata or logs.
- CORS restricted to configured local frontend origins.
- Public API and internal service routes separated by path and deployment boundary.
- Dependency versions pinned through lock files.
- Container processes run as non-root where practical.
- Error responses do not include stack traces.

Authentication is deferred, but the design must not prevent adding an identity provider later.

---

## 23. Traceability Matrix

| Increment 0 deliverable | HLD concern addressed | Verification |
|---|---|---|
| Repository structure | Separation of concerns | Structure review |
| Service skeletons | Deployable component boundaries | Compose smoke test |
| Shared contracts | Structured output first | Contract tests |
| Health endpoints | Reliability | Integration tests |
| Correlation IDs | Observability | Header tests |
| MCP catalogue | MCP capability boundary | Catalogue review |
| Environment contract | Configurability and security | Settings tests |
| CI gates | Maintainability | CI run |
| ADRs | Architecture governance | Documentation review |
| UI service status | Dashboard foundation | UI test and browser smoke test |

---

## 24. Increment 0 Acceptance Test

### Preconditions

- Docker is available.
- Repository has been cloned.
- `.env` has been created from `.env.example` without adding external provider keys.

### Steps

1. Run `make bootstrap`.
2. Run `make check`.
3. Run `make up`.
4. Open the web application.
5. Verify API status is `UP`.
6. Call API liveness and readiness.
7. Call agent liveness and readiness.
8. Verify MCP protocol initialization.
9. Run RAG worker configuration validation.
10. Run `make smoke`.
11. Review logs for request and correlation IDs.
12. Stop services using `make down`.

### Expected result

- All implemented services start successfully.
- The UI displays a controlled foundation screen.
- Health contracts are valid.
- Correlation and request IDs propagate correctly.
- MCP lists only actually implemented tools.
- No LLM, vector database content, financial data, or cloud dependency is required.
- All quality gates pass.

---

## 25. Definition of Done

Increment 0 is complete when:

- [ ] Monorepo folders are committed.
- [ ] Frontend skeleton starts.
- [ ] Application API starts.
- [ ] Agent service starts.
- [ ] MCP server starts.
- [ ] RAG worker `validate` and `noop` modes work.
- [ ] Shared Python contracts are implemented and tested.
- [ ] Shared TypeScript contracts or generated types are implemented and tested.
- [ ] Health, metadata, and error contracts are versioned.
- [ ] Correlation and request IDs are implemented.
- [ ] Common structured logging is implemented.
- [ ] `.env.example` is complete and contains no secrets.
- [ ] Dockerfiles and Docker Compose are available.
- [ ] Unit, contract, integration, and smoke tests pass.
- [ ] CI quality gates pass.
- [ ] Required ADRs are accepted.
- [ ] README and CONTRIBUTING documentation are complete.
- [ ] No financial business logic has been added prematurely.
- [ ] No financial business tool is falsely advertised as implemented.
- [ ] A clean checkout can start the Increment 0 environment using documented commands.

---

## 26. Handover to Increment 1

Increment 1 may begin only after the Increment 0 Definition of Done is satisfied.

Increment 1 will use the established boundaries to add:

- PostgreSQL and pgvector runtime service
- Alembic migration setup
- Demo-user data model
- Seeded assets, liabilities, cash flow, goals, priorities, and alerts
- Repository implementations
- Demo reset command

Increment 1 must reuse the contracts, configuration, logging, health, CI, and service boundaries created here rather than redefining them.

---

## 27. Final Implementation Summary

Increment 0 does not attempt to prove the financial or GenAI journeys. It creates the stable engineering foundation required to implement them safely and incrementally.

The outcome is a runnable Finexa AI skeleton with clearly separated UI, API, agent, MCP, and RAG-worker services; versioned contracts; consistent errors and identifiers; local container orchestration; quality gates; and documented architectural decisions. This foundation allows Increment 1 and journey-wise LLDs to focus on financial data and behavior instead of repeatedly solving project setup concerns.
