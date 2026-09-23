# Finexa AI

## Requirement Document v1.0

**Product Name:** Finexa AI - Personal Financial Manager & Decision Assistant  
**Product Tagline:** *Your Financial Life. One AI Manager.*  
**Document Version:** 1.0  
**Document Status:** MVP Requirements Baseline

---

## 1. Executive Summary

Finexa AI is an AI-powered personal financial manager that helps users understand their complete financial position, track financial goals, analyze financial decisions, and receive personalized guidance.

Unlike a traditional investment tracker, Finexa AI focuses on:

- Financial goals
- Financial priorities
- Financial trade-offs
- Decision analysis
- AI-powered explanations

The system acts as a financial assistant that evaluates how user decisions may affect their financial future. The user remains responsible for all final financial decisions.

---

## 2. Product Vision

Build an AI Personal Financial Manager that can understand a user's financial context, answer questions, investigate why goals are on or off track, simulate decisions, explain trade-offs, and provide source-backed financial education.

### Core Product Principle

> The user owns the decisions. Finexa AI manages the analysis and explanation.

### MVP Positioning

The MVP is not intended to be a production-grade financial platform. Its purpose is to demonstrate an end-to-end Generative AI and Agentic AI solution using a realistic personal-finance use case.

---

## 3. Phase Strategy

| Phase | Goal |
|---|---|
| MVP / Phase 1 | Showcase core Generative AI and Agentic AI capabilities |
| Phase 2 | Add deterministic financial intelligence |
| Phase 3 | Expand decision and scenario analysis |
| Phase 4 | Introduce proactive AI-manager behavior |
| Phase 5 | Integrate real financial and market data |
| Phase 6 | Add advanced personalization and memory |

This document defines the detailed requirements for **Phase 1 / MVP**. Later phases are included only as a high-level roadmap.

---

# Phase 1 - GenAI / Agentic AI MVP

## 4. MVP Objective

The objective of the MVP is to demonstrate the following capabilities through a working dashboard and a realistic financial-management use case:

- LangChain
- LangGraph
- Retrieval-Augmented Generation (RAG)
- Tool calling
- Model Context Protocol (MCP)
- LangSmith
- Structured output
- Agent orchestration
- Dashboard integration

The technologies must not be included only as checkboxes. Each capability must solve a visible product problem in the demo.

---

## 5. MVP Scope

### 5.1 In Scope

- One predefined or seeded user financial profile
- Financial Manager dashboard
- Goal-health summary
- Manager alerts and briefing
- Conversational AI interface
- Goal analysis workflow
- Purchase-decision workflow
- Goal-priority change workflow
- Basic what-if scenario workflow
- RAG-based financial knowledge questions
- Structured AI responses rendered by the dashboard
- Financial tools exposed through an MCP server
- LangGraph-based workflow orchestration
- LangSmith tracing and basic evaluation visibility
- Basic deterministic calculations required by demo journeys

### 5.2 Out of Scope

- Live bank integration
- Live brokerage integration
- Automatic investment transactions
- Real-time portfolio synchronization
- Production-grade market-data integration
- Complex tax engine
- Monte Carlo simulations
- Full portfolio recommendation engine
- Multiple autonomous agents
- Production-grade notification infrastructure
- Full support for every asset class
- Autonomous execution of any financial action

---

## 6. MVP User Profile

The MVP will use a realistic seeded financial profile. The user is not required to connect real financial accounts.

### 6.1 Supported Assets

- Mutual funds
- Stocks
- Exchange-traded funds
- Fixed deposits
- Gold
- Cash and bank balance
- Employee Provident Fund

### 6.2 Supported Liabilities

- Home loan
- Car loan

### 6.3 Supported Financial Goals

- Retirement
- Child education
- House purchase
- Emergency fund

### 6.4 Goal Attributes

Each goal should contain:

- Goal name
- Target amount
- Target date
- Current corpus
- Monthly contribution
- Priority
- Protected status
- Flexibility
- Projected amount
- Goal status

### 6.5 Goal Status Values

- `ON_TRACK`
- `WATCH`
- `AT_RISK`

---

## 7. MVP Dashboard Requirements

The dashboard will act as the visual control center for the Financial Manager.

### 7.1 Financial Manager Briefing

The dashboard must show a concise summary such as:

- Overall financial-health status
- Number of goals on track
- Number of goals requiring attention
- Number of recommended actions
- Most important manager insight

### 7.2 Goal Summary

For each goal, the dashboard must display:

- Goal name
- Target amount
- Target date
- Current or projected amount
- Progress
- Status
- Action to view the reason
- Action to simulate options, where applicable

### 7.3 Manager Alerts

The dashboard must display alerts using these levels:

- **Inform:** No immediate action required
- **Watch:** A change requires monitoring
- **Act:** User review or a decision is required

### 7.4 Recent Decisions

The dashboard should show recent analyzed decisions, such as:

- Car purchase analysis
- SIP increase simulation
- Goal-priority change

### 7.5 AI Financial Manager

The dashboard must provide a chat interface with example prompts:

- Am I on track for retirement?
- Why is my retirement goal at risk?
- Can I buy a Rs. 25 lakh car?
- What happens if I increase my SIP by Rs. 10,000?
- Make child education my highest priority.
- What is an emergency fund?

---

## 8. MVP User Journeys

## 8.1 User Journey 1 - Goal Status Analysis

### User Question

> Am I on track for retirement?

### Expected Workflow

1. Understand the user's intent.
2. Retrieve the retirement goal.
3. Retrieve relevant assets, contributions, and cash-flow context.
4. Call the goal-projection and goal-gap tools.
5. Validate the tool results.
6. Return a structured status and concise explanation.

### Expected Output

- Goal status
- Target corpus
- Projected corpus
- Gap or surplus
- Main reason
- Potential next actions

### GenAI Capabilities Demonstrated

- LangGraph routing
- Tool calling
- Structured output
- Context-aware generation

---

## 8.2 User Journey 2 - Goal Risk Investigation

### User Question

> Why is my retirement goal at risk?

### Expected Workflow

1. Retrieve the retirement goal.
2. Retrieve portfolio and contribution details.
3. Retrieve cash-flow information.
4. Calculate the projection and shortfall.
5. Identify the factors contributing to the shortfall.
6. Generate an explanation based only on tool results.

### Expected Output

- Current status
- Identified shortfall
- Evidence-backed reasons
- Possible actions
- Expected impact of each action

### GenAI Capabilities Demonstrated

- Multi-step agent workflow
- Financial-tool orchestration
- LangGraph state management
- Explainable structured response

---

## 8.3 User Journey 3 - Purchase Decision Analysis

### User Question

> Can I buy a Rs. 25 lakh car?

### Expected Workflow

1. Classify the request as a purchase decision.
2. Retrieve income, expenses, cash, emergency fund, liabilities, and goals.
3. Retrieve goal priorities and protected goals.
4. Call the purchase-simulation tool.
5. Evaluate the impact on liquidity, monthly cash flow, liabilities, and goals.
6. Compare basic alternatives.
7. Return guidance, reasons, impacts, and scenarios.

### Minimum Scenarios

- Buy now
- Buy later
- Buy at a lower budget

### Expected Output

- Affordability assessment
- Liquidity impact
- Monthly cash-flow impact
- Goal impact
- Important risks
- Alternative scenarios
- Guidance with a clear disclaimer that the user makes the final decision

### GenAI Capabilities Demonstrated

- Agentic investigation
- Tool orchestration
- Scenario analysis
- Structured output

---

## 8.4 User Journey 4 - Goal Priority Change

### User Request

> Make child education my highest priority.

### Expected Workflow

1. Identify the requested goal and priority change.
2. Update the priority in the demo financial state.
3. Retrieve all goals and protected-goal rules.
4. Recalculate affected goal projections.
5. Detect conflicts.
6. Generate adjustment options.
7. Show the impact on other goals.

### Expected Output

- Updated priority
- Protected status, if applicable
- Impacted goals
- Detected conflicts
- Suggested adjustment options
- Trade-offs for each option

### GenAI Capabilities Demonstrated

- State-changing workflow
- LangGraph state management
- Tool calling
- Multi-step reasoning and explanation

---

## 8.5 User Journey 5 - Financial Knowledge Using RAG

### User Question

> What is an emergency fund and how should I think about it?

### Expected Workflow

1. Classify the question as a financial-knowledge request.
2. Search the approved knowledge base.
3. Retrieve the most relevant chunks.
4. Generate an answer grounded in the retrieved content.
5. Return source references with the answer.

### Expected Output

- Clear explanation
- Key considerations
- Retrieved source references
- No unsupported claims

### GenAI Capabilities Demonstrated

- Document loading
- Chunking
- Embeddings
- Vector search
- Retrieval
- Grounded generation
- Source attribution

---

## 8.6 User Journey 6 - SIP What-If Scenario

### User Question

> What happens if I increase my SIP by Rs. 10,000?

### Expected Workflow

1. Retrieve the user's current contributions and goals.
2. Identify eligible goals or ask for the intended goal only if it cannot be determined.
3. Calculate the current scenario.
4. Calculate the increased-SIP scenario.
5. Compare projected outcomes.
6. Explain the impact on goal status and gap.

### Expected Output

- Current-plan projection
- Updated-plan projection
- Difference in corpus
- Changes to goal status
- Assumptions used

### GenAI Capabilities Demonstrated

- Scenario tool calling
- Comparison workflow
- Structured output
- Natural-language explanation

---

## 9. Functional Requirements

### FR-01: Load Seeded Financial Profile

The system shall load a predefined financial profile containing assets, liabilities, cash flow, goals, priorities, and protected-goal settings.

### FR-02: Display Financial Dashboard

The system shall display net-worth context, goal health, alerts, and recent decisions.

### FR-03: Accept Natural-Language Questions

The system shall accept financial questions through a dashboard chat interface.

### FR-04: Classify User Intent

The Manager Agent shall classify requests into supported categories such as:

- Goal analysis
- Goal-risk investigation
- Purchase decision
- Priority change
- Scenario simulation
- Financial knowledge

### FR-05: Retrieve User Financial Context

The Manager Agent shall retrieve only the financial context required for the current request.

### FR-06: Invoke Financial Tools

The Manager Agent shall select and invoke the appropriate financial tools instead of generating financial values directly.

### FR-07: Orchestrate Multi-Step Workflows

LangGraph shall manage conditional routing, tool execution, state, validation, and response generation.

### FR-08: Provide RAG-Based Answers

The system shall use the approved knowledge base for financial-knowledge questions and return source references.

### FR-09: Return Structured Responses

The Manager Agent shall return machine-readable structured output that the dashboard can render consistently.

### FR-10: Simulate a Purchase

The system shall simulate at least one purchase decision and report its impact on cash flow, emergency funds, and goals.

### FR-11: Re-evaluate Goal Priority

The system shall process a goal-priority change and show its impact across other goals.

### FR-12: Compare Scenarios

The system shall compare at least two financial scenarios using deterministic tool outputs.

### FR-13: Trace Agent Execution

Agent runs, tool calls, latency, token usage, and errors shall be observable in LangSmith.

### FR-14: Prevent Financial Transactions

The system shall not execute purchases, investments, withdrawals, loan applications, or portfolio transactions.

### FR-15: Preserve User Control

The system shall present analysis and options while clearly leaving the final decision to the user.

---

## 10. GenAI Technology Requirements

## 10.1 LangChain

LangChain will be used for:

- LLM integration
- Tool definitions
- Prompt templates
- Structured output
- Retriever integration
- Document processing components

## 10.2 LangGraph

LangGraph will be the orchestration layer for:

- Intent routing
- Agent state
- Conditional branching
- Tool-execution flow
- RAG routing
- Scenario routing
- Validation
- Final-response generation

### Conceptual Workflow

```text
START
  |
  v
Understand Intent
  |
  v
Need User Financial Data?
  |---- Yes ----> Call Financial Tools
  |---- No -----> Check Knowledge Requirement
                       |
                       v
                   RAG Search
  |
  v
Need Scenario Simulation?
  |---- Yes ----> Call Scenario Tools
  |---- No ------> Continue
  |
  v
Validate Tool Results
  |
  v
Generate Structured Response
  |
  v
END
```

## 10.3 Tool Calling

Tool calling will allow the Manager Agent to interact with financial capabilities instead of calculating or inventing financial values.

Minimum tools:

```text
get_financial_profile
get_goals
get_goal
get_assets
get_liabilities
get_cashflow
calculate_goal_projection
calculate_goal_gap
simulate_purchase
simulate_sip_change
update_goal_priority
compare_scenarios
```

## 10.4 Model Context Protocol

The MVP shall expose the approved financial capabilities through an MCP server so that the Manager Agent can discover and invoke tools through a standardized interface.

Minimum MCP capabilities:

```text
get_financial_profile
get_goals
get_portfolio
get_liabilities
get_cashflow
calculate_goal_projection
calculate_goal_gap
simulate_purchase
simulate_sip_change
compare_scenarios
```

## 10.5 Retrieval-Augmented Generation

RAG shall be used only for financial knowledge and educational content. It shall not be used as the source of truth for user financial state or numerical financial calculations.

### Initial Knowledge Base

```text
knowledge/
  emergency-fund.md
  mutual-funds.md
  asset-allocation.md
  retirement-planning.md
  inflation.md
  financial-glossary.md
```

### RAG Requirements

- Documents must be loaded and chunked.
- Chunks must be embedded and stored in a vector store.
- Retrieval must return relevant content for supported questions.
- Answers must be grounded in retrieved content.
- The dashboard must display source references.
- User portfolio data must not be stored in the vector knowledge base.

## 10.6 LangSmith

LangSmith shall provide visibility into:

- Full agent trace
- Graph nodes executed
- Tool calls
- Tool inputs and outputs
- Retrieval steps
- Model latency
- Token usage
- Errors
- Evaluation results

At least one goal-analysis trace, one purchase-analysis trace, and one RAG trace must be available for the demo.

## 10.7 Structured Output

All dashboard-facing agent responses shall use a defined response contract.

Example:

```json
{
  "type": "GOAL_ANALYSIS",
  "status": "AT_RISK",
  "summary": "The retirement goal is projected below its target.",
  "goal": {
    "name": "Retirement",
    "target": 50000000,
    "projected": 42000000,
    "gap": 8000000
  },
  "reasons": [
    "Current monthly contribution is below the required level"
  ],
  "actions": [
    {
      "type": "INCREASE_CONTRIBUTION",
      "label": "Evaluate a higher monthly contribution"
    },
    {
      "type": "REVIEW_TARGET_DATE",
      "label": "Compare a later target date"
    }
  ],
  "sources": [],
  "disclaimer": "This is decision support, not an instruction to transact."
}
```

---

## 11. MVP Agent Design

The MVP shall use **one Financial Manager Agent** with multiple tools.

### Agent Responsibilities

- Understand user intent
- Retrieve relevant financial context
- Select the correct tools
- Execute a multi-step workflow
- Route knowledge questions to RAG
- Route financial decisions to scenario tools
- Validate tool results
- Produce structured output
- Explain findings in user-friendly language

### Explicitly Not Required in MVP

Do not create separate autonomous agents such as:

- Goal Agent
- Portfolio Agent
- Retirement Agent
- Scenario Agent
- Research Agent

Specialized tools and LangGraph nodes are sufficient for the MVP.

---

## 12. Calculation and Safety Principles

### 12.1 Deterministic Calculations

The LLM must not be the source of truth for:

- Goal projection
- Goal gap
- Future value
- SIP impact
- Cash-flow impact
- Purchase affordability
- Scenario comparison

These values must come from deterministic tools. The LLM may select tools and explain their outputs.

### 12.2 User Control

Finexa AI provides decision support. It shall not execute financial transactions or claim authority over the user.

### 12.3 Grounded Responses

The agent shall not invent missing financial data. If required information is unavailable, it shall state what is missing or use clearly identified seeded assumptions.

### 12.4 Guardrails

The MVP shall include guardrails that:

- Block requests to execute transactions
- Prevent unsupported numerical claims
- Require tool-backed values for calculations
- Require retrieved sources for knowledge answers
- Apply a financial-guidance disclaimer
- Prevent sensitive financial values from being written to logs unnecessarily

---

## 13. Proposed MVP Architecture

```text
React / Next.js Dashboard
          |
          v
Application API / BFF
          |
          v
Financial Manager Agent
       LangGraph
          |
     +----+--------------------+
     |                         |
     v                         v
LangChain Tools          RAG Pipeline
     |                         |
     v                         v
MCP Client             Vector Store
     |
     v
Financial MCP Server
     |
     v
Deterministic Financial Services
     |
     v
Seeded Data / PostgreSQL

All agent execution ---> LangSmith
```

### Architectural Boundaries

- **LLM:** Intent understanding, orchestration, and explanation
- **LangGraph:** Workflow and state management
- **LangChain:** Model, tools, retrieval, and structured-output components
- **MCP:** Standardized financial-tool interface
- **Deterministic services:** Trusted calculations
- **RAG:** Financial knowledge
- **Database or seeded store:** User financial state
- **LangSmith:** Tracing, debugging, observability, and evaluation
- **Dashboard:** User interaction and visual rendering

---

## 14. Non-Functional Requirements

### NFR-01: Explainability

Every analysis response shall state the main reason, relevant impact, and assumptions used.

### NFR-02: Reliability

Numerical values displayed by the dashboard shall originate from deterministic tools or stored data.

### NFR-03: Observability

Every agent run shall have a trace identifier and be observable in LangSmith.

### NFR-04: Security

Secrets such as model keys, LangSmith keys, and database credentials shall be provided through environment variables or a secure configuration mechanism.

### NFR-05: Privacy

The application shall avoid exposing unnecessary user financial data in prompts, traces, and logs.

### NFR-06: Maintainability

Agent prompts, graph nodes, tool implementations, response schemas, RAG components, and UI components shall be modular.

### NFR-07: Demo Repeatability

The seeded user profile and demo scenarios shall produce repeatable results under the same assumptions.

### NFR-08: Response Consistency

Dashboard-facing responses shall conform to predefined schemas.

### NFR-09: Graceful Failure

If a tool, retriever, model, or MCP capability fails, the application shall return a controlled error message and shall not fabricate an answer.

---

## 15. MVP Demo Flow

### Demo 1 - Dashboard Briefing

Show:

- Overall financial health
- Goal cards
- Manager alerts
- Recommended action
- Recent analyzed decision

### Demo 2 - Goal Investigation

Ask:

> Why is my retirement goal at risk?

Show:

- LangGraph multi-step flow
- Financial tool calls
- Structured goal-analysis response
- LangSmith trace

### Demo 3 - Financial Decision

Ask:

> Can I buy a Rs. 25 lakh car?

Show:

- Financial-context retrieval
- Purchase simulation
- Impact across goals
- Alternative scenarios
- Structured dashboard rendering

### Demo 4 - Goal Priority

Ask:

> Make child education my highest priority.

Show:

- Priority update
- Recalculation
- Goal-conflict detection
- Impact on other goals

### Demo 5 - RAG

Ask:

> What is an emergency fund?

Show:

- Retrieval
- Relevant chunks
- Grounded answer
- Source references
- LangSmith trace

### Demo 6 - MCP

Show:

- Financial MCP server
- Discoverable tool list
- One tool invocation initiated by the Manager Agent

---

## 16. MVP Success Criteria

The MVP is successful when the user can demonstrate all of the following:

1. Open the Financial Manager dashboard.
2. View seeded financial state, goals, and alerts.
3. Ask whether a goal is on track.
4. Ask why a goal is at risk and receive a multi-step investigation.
5. Analyze a major purchase.
6. Change a goal priority and see cross-goal impact.
7. Run a SIP-change scenario.
8. Ask a financial-knowledge question and receive a source-backed RAG answer.
9. View the agent's tool calls and graph flow in LangSmith.
10. Show the MCP server and its available financial tools.
11. Render structured output in the dashboard.
12. Demonstrate that financial calculations originate from deterministic tools rather than the LLM.

---

## 17. MVP Definition of Done

Phase 1 is complete when:

- [ ] Seeded user financial profile is available.
- [ ] Dashboard is available.
- [ ] Goal cards and statuses are displayed.
- [ ] Financial Manager chat is available.
- [ ] LangChain is integrated.
- [ ] LangGraph orchestrates the Manager Agent.
- [ ] Tool calling works.
- [ ] Financial tools return structured results.
- [ ] MCP server exposes approved financial capabilities.
- [ ] RAG pipeline works.
- [ ] RAG responses include source references.
- [ ] LangSmith traces agent execution.
- [ ] Structured output is rendered by the dashboard.
- [ ] Goal-analysis workflow works end to end.
- [ ] Goal-risk investigation works end to end.
- [ ] Purchase-analysis workflow works end to end.
- [ ] Goal-priority workflow works end to end.
- [ ] SIP scenario works end to end.
- [ ] Guardrails reject transaction-execution requests.
- [ ] No financial calculation is delegated to the LLM.
- [ ] Failure paths return controlled responses.
- [ ] Demo data and demo prompts are documented.

---

# Future Roadmap

## 18. Phase 2 - Financial Intelligence

### Objective

Move from a GenAI demonstration to a stronger deterministic financial-intelligence foundation.

### Planned Capabilities

- Net worth calculation
- Monthly cash-flow calculation
- Future value and present value
- SIP calculation
- Inflation-adjusted goal target
- Goal projection
- Goal gap
- Required contribution
- Asset allocation
- Liability analysis
- Expanded goal-health logic

---

## 19. Phase 3 - Decision and Scenario Engine

### Objective

Expand Finexa AI into a financial decision-support system.

### Planned Capabilities

- Buy-now versus buy-later analysis
- Alternative-budget comparison
- Loan-impact simulation
- Goal-date simulation
- Contribution-change simulation
- Priority changes
- Protected-goal validation
- Cross-goal conflict detection
- Scenario comparison
- Trade-off explanation

---

## 20. Phase 4 - Proactive AI Financial Manager

### Objective

Enable the system to identify important changes without waiting for a user question.

### Planned Capabilities

- Financial events
- Scheduled financial reviews
- Goal-changed events
- Priority-changed events
- Income or expense changes
- SIP changes
- Loan changes
- Maturity reminders
- Material-impact detection
- Inform, Watch, and Act severity levels
- Dashboard and email alerts

---

## 21. Phase 5 - Real Financial Data

### Objective

Replace or enrich seeded data with approved real-world data sources.

### Potential Capabilities

- Market-price data
- Mutual-fund data
- Stock and ETF data
- Gold and silver price data
- Bank data where supported
- Loan information where supported
- Live portfolio valuation
- Portfolio-change events

---

## 22. Phase 6 - Advanced Personalization

### Objective

Allow the manager to apply durable user preferences and decision history.

### Planned Capabilities

- Long-term user preferences
- Protected goals
- Risk preferences
- Flexible goals
- Decision history
- User-approved memory
- Personalized communication style
- Advanced scenario ranking

---

## 23. Key Risks and Mitigations

| Risk | Mitigation |
|---|---|
| LLM invents financial numbers | Require deterministic-tool outputs for all calculations |
| RAG returns irrelevant content | Use a curated knowledge base, retrieval testing, and source display |
| Agent workflow becomes too complex | Use one Manager Agent with modular tools and graph nodes |
| Demo becomes too broad | Limit MVP to the defined journeys and seeded data |
| Tool or MCP failure causes fabricated answer | Fail safely and show a controlled error |
| Sensitive data appears in traces | Redact or minimize financial data in prompts, logs, and traces |
| Advice appears authoritative | Use neutral guidance, alternatives, assumptions, and user-control messaging |
| Inconsistent dashboard rendering | Enforce structured response schemas |

---

## 24. Assumptions

- The MVP uses a single seeded user profile.
- The MVP is built for demonstration and learning.
- Financial calculations are simplified but deterministic.
- The knowledge base contains curated educational content.
- The user does not connect real financial accounts in Phase 1.
- The user remains the final decision-maker.
- No financial transaction is executed by Finexa AI.

---

## 25. Final MVP Statement

The Finexa AI MVP will prove that an agentic AI application can understand a user's financial context, select and orchestrate tools, use RAG for financial knowledge, access standardized capabilities through MCP, maintain workflow state through LangGraph, produce structured responses, and provide execution visibility through LangSmith.

The MVP will focus on four high-impact demonstrations:

1. Why is my retirement goal at risk?
2. Can I buy a Rs. 25 lakh car?
3. Make child education my highest priority.
4. What is an emergency fund?

These journeys provide the minimum-effort, maximum-impact foundation for the Finexa AI product while keeping later financial integrations and production complexity outside the first phase.
