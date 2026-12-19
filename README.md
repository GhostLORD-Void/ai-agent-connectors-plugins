# AI Agent Connectors & Plugins

Connect an AI assistant to GitHub, Notion, Slack and seven more services through one Python MCP server.

**[Generate your MCP config](https://ghostlord-void.github.io/GhostLORD-Void/assets/mcp/)** · [Setup guide](docs/CONNECTORS.md) · [Suggest an integration](https://github.com/GhostLORD-Void/ai-agent-connectors-plugins/issues)

The free browser tool generates a stdio configuration and previews all 11 JSON-RPC requests. No sign-in or API keys required for the preview.

## Working starter integrations

10 service integrations are implemented and exposed as 11 MCP tools: GitHub (repository listing and issue creation), GitLab (project listing), Slack (message send), Discord (webhook send), Notion (search), Jira (issue creation), Linear (issue creation), OpenAI (chat completion), Google Gemini (content generation), and Tavily (web search).

**Status:** API clients, MCP stdio server, and local mocked tests are included. Live API calls require your credentials and have not yet been verified against your accounts.

## Quick start

Clone the repository and run the mocked tests locally.

```sh
git clone https://github.com/GhostLORD-Void/ai-agent-connectors-plugins.git
cd ai-agent-connectors-plugins
python -m unittest discover -s tests -v
```

1. Open the [config generator](https://ghostlord-void.github.io/GhostLORD-Void/assets/mcp/) and enter the absolute path to the cloned folder.
2. Add the generated entry to your MCP client's `mcpServers` configuration. The client launches `python src/mcp_server.py` over stdio.
3. Configure the credentials for your chosen service in the client environment. See [connector permissions](docs/CONNECTORS.md).
4. Restart your client and inspect its tool list. For a first read, try listing your GitHub repositories with `github_list_repos`.

The base server needs no third-party Python packages. External writes are off by default.

## Layout
- src/connectors.py — API clients and tool registry.
- src/mcp_server.py — MCP JSON-RPC stdio server.
- tests/ — local mocked tests.
- catalog/ — ecosystem index.
- templates/ — connector template.

## Test
Run: python -m unittest discover -s tests -v

## Security
Never commit tokens, webhook URLs, private keys, .env, or customer data. Use least-privilege credentials. Write-capable tools are disabled by default and require both the local `ALLOW_EXTERNAL_WRITES=true` opt-in and per-call approval metadata. Read [SECURITY.md](SECURITY.md) and [docs/CONNECTORS.md](docs/CONNECTORS.md).

## Contributing
See CONTRIBUTING.md. Mark connector status as planned, experimental, stable, or deprecated.

## License
MIT.

## Advanced build
- OAuth 2.0 helper: src/oauth_manager.py (generic client-credentials / refresh-token flow, in-memory cache).
- Dynamic connector discovery: MCP resource connectors://catalog.
- MCP resources: connectors://catalog and connectors://setup.
- MCP prompts: plan_connector and review_tool_call.
- Optional LangChain / CrewAI adapters: src/adapters/ (install requirements-optional.txt).
- Docker image: docker build -t ai-agent-connectors-plugins .
- CI: GitHub Actions workflow in .github/workflows/ci.yml.


## Reusable Agent Skills

This repository also includes a curated set of web-product quality skills under [`skills/`](./skills/README.md): accessibility, security, brand consistency, documentation, PageSpeed, safe migrations, database performance, design review, email templates, code quality, frontend review, speed optimization, privacy, professional design, and SEO.

Each skill is independently reusable and follows the `SKILL.md` folder convention.
