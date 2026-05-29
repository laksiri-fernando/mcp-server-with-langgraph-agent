# MCP Server with LangGraph Agent

## Setting up environment and run the project

1. Setup the environment
```bash
uv init
uv add -r requirements.txt
```

2. Add environment variables
```bash
touch .env
```

Add below environment variables

```bash
SERPER_API_KEY=
OPENAI_API_KEY=
```

3. Run the app
```bash
uv run mcp_client.py
```