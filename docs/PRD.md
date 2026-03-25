# GroupClaw PRD (v0.1)

## 1) Product Summary
GroupClaw is a team collaboration platform built around OpenClaw-style agent operations. It provides a central communication and execution layer where human team members and AI agents collaborate in shared channels with persistent context.

## 2) Problem Statement
Teams currently split work across chat apps, task tools, and docs with fragmented context. Agent interactions are often DM-centric or tool-specific, making team visibility and continuity weak.

## 3) Goals
- Enable team-native AI workflows via shared channels
- Provide living team knowledge base with durable context
- Support @mention-based agent invocation in channel threads
- Keep work status, decisions, and outputs synchronized

## 4) Non-Goals (v0.1)
- Full replacement of Jira/Linear/Asana
- Full identity provider implementation
- General-purpose data warehouse

## 5) Primary Users
- Engineering teams
- Product + ops teams
- Internal support teams

## 6) Core Use Cases
1. Team member asks `@research-bot` in a thread to summarize customer feedback.
2. `@release-bot` posts deployment readiness checklist and status updates.
3. Team members query shared memory for prior decisions and runbooks.
4. Multi-agent handoffs occur in one visible room with thread continuity.

## 7) Functional Requirements
### FR1: Multi-channel integration
- Slack, Teams, Matrix message ingestion and outbound replies
- Thread/message ID mapping per platform

### FR2: Agent routing via @mentions
- Mention parser maps tags to agent identities/roles
- Per-room allowed-agent policy

### FR3: Shared team memory
- Store decisions, summaries, links, and task context
- Retrieval by semantic and keyword search

### FR4: Work tracking
- Track tasks, owners, status, due dates
- Attach task updates to agent actions and channel threads

### FR5: Audit + traceability
- Record who invoked which agent, when, and outcome metadata

## 8) Non-Functional Requirements
- Fast response for mention routing (<2s to ack)
- Reliable event processing with retries
- Access controls by team/room/agent role
- Data isolation between workspaces

## 9) Proposed Architecture (MVP)
- **Channel Adapters**: Slack/Teams/Matrix connectors
- **Router**: mention parsing + intent dispatch
- **Agent Orchestrator**: executes agent jobs and thread callbacks
- **Knowledge Service**: indexed shared memory + retrieval
- **Work Service**: task entities + status synchronization
- **Policy Service**: room-level permissions and routing guardrails
- **Event Store**: immutable event log for observability/debugging

## 10) Data Model (MVP)
- `workspace`
- `room`
- `agent_profile`
- `thread`
- `message_event`
- `knowledge_item`
- `task`
- `agent_run`

## 11) MVP Milestones
### M1: Foundations
- Repo setup, architecture skeleton, base config

### M2: Channel + mention routing
- Matrix + Slack adapters
- @mention parser and agent mapping

### M3: Shared memory
- Persist memory items + query API

### M4: Task linkage
- Basic task model + thread-linked updates

### M5: Harden + demo
- Role policies, retries, observability, demo workflow

## 12) Success Metrics
- % of agent interactions happening in shared rooms
- Time-to-answer in threads
- Reuse rate of knowledge items
- Reduction in duplicated status requests

## 13) Risks
- Connector API rate limits
- Over-notification / channel noise
- Permission misconfiguration
- Context bloat in long-running teams

## 14) Open Questions
- Single-tenant vs multi-tenant default for v1?
- Which task system to integrate first (Jira/Linear/GitHub Projects)?
- Should memory be eventually consistent or strongly consistent?
