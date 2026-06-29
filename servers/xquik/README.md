# Xquik MCP Server

Access X data and automation tools through Xquik's remote MCP server.

## Setup

1. Create an Xquik API key from https://dashboard.xquik.com/en/account
2. Set `XQUIK_API_KEY` in the server config
3. Use the remote endpoint at `https://xquik.com/mcp`

## Config

```json
{
  "url": "https://xquik.com/mcp",
  "transport": "streamable-http",
  "headers": {
    "Authorization": "Bearer ${XQUIK_API_KEY}"
  },
  "env": {
    "XQUIK_API_KEY": ""
  }
}
```

## References

- MCP manifest: https://xquik.com/.well-known/mcp.json
- Documentation: https://docs.xquik.com/mcp/overview
- Source: https://github.com/Xquik-dev/x-twitter-scraper
