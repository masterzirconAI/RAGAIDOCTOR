# Agent Skill Integration

RAG AI Doctor exposes an optional skill for compatible agent hosts.

## Separation of responsibilities

- **Service:** validates requests, runs diagnostic analyzers, records findings and enforces authorization.
- **Skill:** explains when and how an agent should call the service and interpret results.
- **Agent host:** securely supplies the service endpoint and credentials and controls tool permissions.

The skill does not replace authentication, authorization, input validation or audit logging.

## Skill definition

`skills/rag-ai-doctor/SKILL.md`

The project uses a portable Markdown skill-definition approach. Host-specific packaging and installation metadata will be added after the service API stabilizes.

## Expected workflow

1. The host loads the skill instructions.
2. The agent obtains a sanitized trace from an authorized source.
3. The agent calls the configured RAG AI Doctor API.
4. The service returns structured findings.
5. The agent explains evidence and recommendations.
6. Repair execution remains separately authorized and human-approved.

## Planned host integrations

- OpenAI-compatible agent/tool environments.
- Model Context Protocol (MCP) adapter.
- Claude-compatible skill workflows.
- Local agent environments.

These integrations are planned, not yet available.
