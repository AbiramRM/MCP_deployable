# Research MCP Server (Remote / SSE)

A FastMCP server exposing arXiv research tools, prompts, and resources over the
`sse` transport so it can be deployed as a remote MCP server (e.g. on Render).

## Tools / Resources / Prompts

- **Tools:** `search_papers`, `extract_info`
- **Resources:** `papers://folders`, `papers://{topic}`
- **Prompts:** `generate_search_prompt`

## Run locally

```bash
pip install -r requirements.txt
python research_server.py
```

The server listens on `http://0.0.0.0:8001` and the MCP endpoint is:

```
http://localhost:8001/sse
```

## Deploy on Render

1. Push this repo to GitHub.
2. Create a new **Web Service** at https://dashboard.render.com and connect the repo.
3. Configure:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python research_server.py`
   - **Instance Type:** Free
4. After deploy, the MCP endpoint is:

```
https://<your-service>.onrender.com/sse
```

The server binds to `0.0.0.0` and reads the port from the `PORT` environment
variable that Render injects, falling back to `8001` locally.

## Test with MCP Inspector

```bash
npx @modelcontextprotocol/inspector
```

- **Transport Type:** `SSE`
- **URL:** the `/sse` endpoint above
