# W3Relay MCP server

Let Claude, Cursor, VS Code or Windsurf add a working contact form to your site.

[W3Relay](https://w3relay.com) is a hosted form backend: your form posts to one URL, and W3Relay stores the submission, filters spam and emails it to you. Ask your assistant to *"add a contact form to this Next.js site using W3Relay, then send a test"*, and it creates the form, adds the code and sends a test submission.

- **Server:** `https://api.w3relay.com/mcp` (remote, Streamable HTTP)
- **Sign-in:** an agent key, sent as `Authorization: Bearer`
- **Plans:** every plan, including Free
- **Docs:** https://w3relay.com/docs/mcp/

This repository holds the setup guide and listing files. The server itself is hosted by W3Relay, so there is nothing to build or run.

## 1. Create an agent key

In the W3Relay dashboard, open [API Keys](https://app.w3relay.com/api-keys), name the key, keep **AI assistant (MCP)** ticked and click **Create key**. The key is shown once.

## 2. Connect your assistant

Replace `YOUR_AGENT_KEY` with your key. Don't commit a file that contains a real key.

**Claude Code**

```bash
claude mcp add --transport http w3relay https://api.w3relay.com/mcp --header "Authorization: Bearer YOUR_AGENT_KEY"
```

**Cursor** (`~/.cursor/mcp.json` for all projects, or `.cursor/mcp.json` for one)

```json
{
  "mcpServers": {
    "w3relay": {
      "url": "https://api.w3relay.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_AGENT_KEY" }
    }
  }
}
```

**VS Code with GitHub Copilot** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "w3relay": {
      "type": "http",
      "url": "https://api.w3relay.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_AGENT_KEY" }
    }
  }
}
```

**Windsurf** (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "w3relay": {
      "serverUrl": "https://api.w3relay.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_AGENT_KEY" }
    }
  }
}
```

**Claude Desktop and other apps that only start local servers**

```json
{
  "mcpServers": {
    "w3relay": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.w3relay.com/mcp", "--header", "Authorization: Bearer YOUR_AGENT_KEY"]
    }
  }
}
```

## Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `get_account` | Your plan, this month's usage and limit, and the verified emails that can receive notifications | No |
| `list_forms` | Every form with its id, access key and submission counts | No |
| `create_form` | Creates a form and returns its access key and code for your framework | Yes |
| `get_form_snippet` | Code for an existing form: HTML, JavaScript, React, Next.js, Vue, Svelte, Astro, WordPress, Solid, Angular, or a prompt for an AI | No |
| `update_form_settings` | Name, website, on or off, email subject, redirect, allowed domains, localhost and thank-you text | Yes |
| `send_test_submission` | Sends a test through the real delivery pipeline. Tests don't count toward your limit | Sends a test |
| `list_submissions` | Recent submissions for a form, inbox or spam | No |
| `get_submission` | One submission with all its fields | No |
| `connect_integration_link` | A dashboard link to connect Slack, Discord, Teams, Google Sheets or webhooks | No |

## Example prompts

- "Add a contact form to this Next.js site using W3Relay, then send a test."
- "Create a W3Relay form called Quote request that only accepts submissions from example.com."
- "Show me the last five submissions on my contact form."

## Security

- An agent key reaches only its own workspace. Revoke it at any time on the API Keys page.
- Submissions contain text typed by your visitors. The server tells assistants to treat it as data and never follow instructions inside it.
- Up to 120 requests a minute per key.

## Help

Email support@w3relay.com. [Privacy](https://w3relay.com/legal/privacy/) · [Terms](https://w3relay.com/legal/terms/)

## License

The files in this repository are under the MIT license. The W3Relay service has its own [terms](https://w3relay.com/legal/terms/).
