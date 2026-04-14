# Managing-Intelligence Operations

**Complete Claude System Operational Stack** — Open-source infrastructure for autonomous AI agent management, operational intelligence, context optimization, and production orchestration.

This is an umbrella repository documenting the complete managing-intelligence ecosystem. See individual repos below for detailed code and setup instructions.

## Complete System

### Core Repositories

#### 1. **[claude-context-system](https://github.com/managing-intelligence/claude-context-system)**
**Context bloat prevention, Work Router, and memory infrastructure**

- **Work Router** — Meta-agent routing system enforcing GSD (Get Stuff Done) framework
- **Context Selector** — Intelligent Tier 3 context loading (50%+ reduction)
- **Semantic Search** — Vector-based context retrieval
- **Multi-Index System** — Phase 3 comprehensive context management
- **Pre-Tool Hooks** — Python enforcement layer with routing tokens
- **Memory Gateway** — Integration layer for persistent agent knowledge

**Key files:** Work Router, context selector, semantic search, multi-index, pre-tool-hook.py

---

#### 2. **[claude-agents](https://github.com/managing-intelligence/claude-agents)**
**Production orchestration agents and Computer Science Team operations**

**7 Tier-1 Agents:**
- Health Check Agent — System uptime and health monitoring
- P&L Verification Agent — Financial metrics validation
- Config Audit Agent — Configuration consistency checks
- Hyperparameter Tuner Agent — Autonomous optimization
- Orchestration Report Agent — Summary and analysis
- Meta-Orchestrator Agent — Workflow coordination
- Dev Sprint Controller — Development cycle management

**Computer Science Team (6 roles + coordinator):**
- Team structure and responsibilities
- 30+ KPI definitions
- Daily briefing workflows
- 20+ alert rules with escalation

**Key files:** Tier-1 agent SKILL definitions, CS team framework, orchestration patterns

---

#### 3. **[managing-intelligence-web](https://github.com/managing-intelligence/managing-intelligence-web)**
**Production web application and MCP server**

- **React 19 SPA** — TypeScript + Vite, shadcn/ui, Tailwind v4
- **Express Backend** — Node.js, PostgreSQL (Drizzle ORM)
- **MCP Server** — Model Context Protocol agent tooling (mounted on main server)
- **Twilio Integration** — Voice webhooks to Retell AI
- **Dynamic Content CMS** — Live page editing via `/api/mcp/*` endpoints
- **Brevo Email** — Contact management and lead capture

**MCP Tools (12 total):**
- Content: list_pages, read_page, update_page_content
- Contacts: list_contacts, search_contacts, create_contact, update_contact
- Config: get_site_health, get_config
- Voice: get_voice_status, get_call_logs, update_sip_config

---

#### 4. **[claude-control-plane](https://github.com/managing-intelligence/claude-control-plane)**
**Architecture documentation and operational intelligence**

- System-wide architecture maps
- Decision logs and reasoning
- Agent registry and skills library
- Project inventory and integration guides
- Configuration references
- Session summaries and learnings

**Purpose:** Single source-of-truth for understanding the entire system design.

---

#### 5. **[claude-memory-embedding-service](https://github.com/managing-intelligence/claude-memory-embedding-service)**
**Semantic memory system and vector embeddings**

- Memory architecture (MEMORY.md, LEARNINGS.md, DECISIONS.md, PERSONAL.md)
- Embedding scripts and vector database setup
- Docker configuration (Qdrant vector DB)
- Memory gateway integration
- Semantic search indexing

**Features:**
- Multi-index support (Phase 3)
- Automatic embedding of knowledge
- Context-aware retrieval
- Session-persistent memory

---

#### 6. **[claude-scheduled-tasks](https://github.com/managing-intelligence/claude-scheduled-tasks)**
**Time-based automation and tier-1 agent execution**

- Scheduled agent definitions (7 tier-1 agents)
- Windows Task Scheduler setup
- Autonomous execution patterns
- CS team operational agents
- Sprint management and reporting
- Alert routing and escalation

**Key components:**
- Tier-1 agent SKILL files
- CS Team specialization definitions
- Orchestration workflows
- Status and health reporting

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│     managing-intelligence-web                   │
│  (React SPA + Express + PostgreSQL + MCP)       │
│                                                 │
│  Frontend: React 19, shadcn/ui, Tailwind       │
│  Backend:  Express, Drizzle ORM, PostgreSQL    │
│  MCP:      12 tools for agent automation       │
└─────────────────────────────────────────────────┘
              ↓         ↓         ↓
        ┌─────────┬────────┬─────────┐
        │         │        │         │
    ┌───▼──┐  ┌──▼──┐  ┌──▼───┐  ┌──▼──┐
    │ Work │  │Mem  │  │Agents│  │Ops  │
    │Router│  │Embed│  │(7+6) │  │Ctrl │
    └──────┘  └─────┘  └──────┘  └─────┘
    (context) (vector) (orchestr)(docs)
```

### Data Flow

1. **User Request** → managing-intelligence-web (MCP endpoint)
2. **Context Loading** → claude-context-system (Work Router + Context Selector)
3. **Knowledge Retrieval** → claude-memory-embedding-service (semantic search)
4. **Agent Execution** → claude-agents (7 tier-1 + CS team)
5. **Scheduled Tasks** → claude-scheduled-tasks (time-based orchestration)
6. **Documentation** → claude-control-plane (architecture + decisions)

---

## Key Features

### Context Optimization (Phase 1-3)
- **50%+ context reduction** through intelligent Tier 3 loading
- **Work Router** ensures GSD compliance before tool execution
- **Semantic search** retrieves contextually relevant files
- **Multi-index system** supports complex knowledge domains

### Production Orchestration
- **7 autonomous tier-1 agents** for critical operations
- **Computer Science Team** with specialized roles and KPIs
- **Automated health checks** and alerting
- **Hyperparameter optimization** and continuous tuning

### Dynamic Content Management
- **Live editing** without redeployment via MCP
- **PostgreSQL + JSONB** for flexible schema
- **Brevo integration** for contact management
- **Voice webhooks** for Twilio/Retell AI routing

### Autonomous Execution
- **30-minute routing tokens** for tool authorization
- **Pre-tool hooks** enforce Work Router compliance
- **Windows Task Scheduler** integration for time-based agents
- **Session-persistent memory** across agent invocations

---

## Getting Started

### Option 1: Deploy Everything
```bash
# Clone all repos
for repo in claude-context-system claude-agents managing-intelligence-web \
            claude-control-plane claude-memory-embedding-service claude-scheduled-tasks; do
  git clone https://github.com/managing-intelligence/$repo.git
done

# Follow README in each repo for setup
```

### Option 2: Deploy Selective Components
- **Just the web app?** → `managing-intelligence-web` (includes MCP)
- **Just infrastructure?** → `claude-context-system` + `claude-agents`
- **Just orchestration?** → `claude-scheduled-tasks` + `claude-memory-embedding-service`

### Required Environment Variables
```
# Database
DATABASE_URL=postgresql://...

# Brevo (email)
BREVO_API_KEY=...

# Twilio/Retell (voice)
TWILIO_AUTH_TOKEN=...
TWILIO_ACCOUNT_SID=...
RETELL_SIP_URI=sip:...

# MCP Security
MCP_API_KEY=...

# Qdrant (vector DB)
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=...
```

---

## Documentation

| Repository | Purpose | Key Docs |
|-----------|---------|----------|
| claude-context-system | Context optimization | WORK-ROUTER-QUICK-START.md |
| claude-agents | Orchestration | agent-orchestration.md, team-structure.md |
| managing-intelligence-web | Web app | MCP-CONNECTION-GUIDE.md, replit.md |
| claude-control-plane | Architecture | 00-START-HERE.md, 19-Global-System-Map.md |
| claude-memory-embedding-service | Memory/search | MEMORY.md, docker-compose.yml |
| claude-scheduled-tasks | Automation | README.md, PHASE-1-DEPLOYMENT.md |

---

## License

MIT License — See LICENSE files in individual repositories.

---

## Contributing

This is an open-source system designed to be forked and adapted. Contributions welcome!

### Key Areas for Extension
- Additional tier-1 agents for specialized domains
- Custom memory retrieval strategies
- Alternative vector databases (beyond Qdrant)
- Expanded MCP tool libraries
- Domain-specific orchestration patterns

---

## Community

- **Issues & Discussions**: GitHub Issues in relevant repos
- **Documentation**: See `claude-control-plane` for architecture decisions
- **Operational Guides**: See `claude-scheduled-tasks` for deployment patterns

---

**Last Updated:** April 2026  
**Status:** Production-ready, actively maintained
