# RoxyAPI

Build astrology, divination and self-knowledge features with RoxyAPI from Claude. RoxyAPI is one API for Western and Vedic astrology, horoscopes, human design, Chinese astrology, feng shui, numerology, tarot and more insight domains, with typed SDKs and Remote MCP.

## What it adds

- A skill that teaches Claude how to build on RoxyAPI: endpoints per domain, the request shapes, the error contract, the SDKs and the Remote MCP servers.
- The RoxyAPI Docs MCP server (`search_docs`), so Claude looks up the exact endpoint, field or SDK method from the live reference instead of guessing.

## Install in Claude Code

```
/plugin marketplace add RoxyAPI/agent-plugin
/plugin install roxyapi@roxyapi
```

## What it sends

- The Docs MCP server at https://roxyapi.com/mcp/docs receives the search queries Claude writes to look up documentation.
- When you ask Claude to build or test an integration, the skill has it read the public OpenAPI document and agent guides from https://roxyapi.com and raw.githubusercontent.com/RoxyAPI, and call the RoxyAPI API with your own API key.

- Documentation: https://roxyapi.com/docs
- Privacy policy: https://roxyapi.com/policy/privacy
- Terms: https://roxyapi.com/policy/terms
- Support: https://roxyapi.com/contact
