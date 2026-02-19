# Cognalith Skills

Agent skills for the Cognalith Entity Agent system. Each skill activates a specific agent that loads its identity and memory from the Cognalith Forge at runtime.

## Install

```bash
# Install all agents
npx skills add cognalith/skills --all

# Install a specific agent
npx skills add cognalith/skills@aria
npx skills add cognalith/skills@alice
npx skills add cognalith/skills@lois
npx skills add cognalith/skills@mona

# Required dependency (auto-installed with any agent skill)
npx skills add cognalith/skills@entity-agent
```

## Prerequisites

The Cognalith Forge must be configured on your machine:

```bash
~/.cognalith/install-cognalith-agent.sh
```

## Agents

| Skill | Trigger | Role |
|-------|---------|------|
| `aria` | `/aria` | Personal Life Assistant |
| `alice` | `/alice` | Chief Agent, Agent Factory |
| `lois` | `/lois` | AI Journalist, Molty News |
| `mona` | `/mona` | Monolith Operator |
| `entity-agent` | (dependency) | Universal boot protocol for all Cognalith agents |
