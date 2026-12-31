# Installing the W3Relay MCP server (for AI agents)

This is a remote server. There is nothing to clone, build or run.

1. Ask the user for a W3Relay agent key. They create it at https://app.w3relay.com/api-keys with "AI assistant (MCP)" ticked. It is shown once.
2. Add a remote server to the client's MCP settings:
   - Name: `w3relay`
   - URL: `https://api.w3relay.com/mcp`
   - Transport: Streamable HTTP
   - Header: `Authorization: Bearer <the user's agent key>`
3. If the client only starts local servers, use `npx -y mcp-remote https://api.w3relay.com/mcp --header "Authorization: Bearer <key>"`.
4. Check the connection by calling `get_account`. It only reads.

Keep the key out of files that are committed to git.
