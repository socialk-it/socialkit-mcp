# SocialKit MCP

[SocialKit](https://socialk.it) is a social media scheduler. Its remote MCP server lets an AI app write, schedule and check posts on 12 networks and read analytics in your SocialKit account.

Server URL (Streamable HTTP):

```
https://app.socialk.it/core/mcp
```

Official MCP registry name: `it.socialk/socialkit`.

The server is hosted by SocialKit and its code is closed source. This repository holds only the client manifests and the docs.

## What it does

40 tools (19 only read, 18 change something, 3 remove something), grouped like this:

- Workspaces and accounts: list your workspaces and connected accounts, see what each account can do and which boards a Pinterest account has.
- Account groups: list, create, change and delete groups of accounts, such as one client's profiles.
- Posts: list, read, create, update, duplicate, delete and restore posts, and edit or remove the version for one network.
- Schedule: schedule or unschedule a post, add it to the queue, find the best posting times.
- Approval: send a post for approval or take it back, list who can approve, and approve, decline or send back a teammate's post.
- Media: list media and the people you can @mention, upload from a public link, check an upload.
- Tags: list, create and update tags, attach them to posts or remove them.
- Analytics: a summary, per account and per post.

Networks: X, LinkedIn, Facebook, Instagram, TikTok, YouTube, Pinterest, Snapchat, Threads, Bluesky, Mastodon and Google Business Profile.

It works with your role in SocialKit. A post that needs approval waits for it. Only a user who can approve can approve through an AI app, and never a post that user sent for approval.

## Sign in

- OAuth 2.1 with PKCE, scope `mcp`. Client ID Metadata Documents and Dynamic Client Registration are supported. Apps that sign in this way open a browser window where you sign in to SocialKit and click Allow access. There is no key to copy.
- Or a personal key sent as `Authorization: Bearer YOUR_PERSONAL_KEY`. Create it at [app.socialk.it](https://app.socialk.it), user menu, API.

You need a SocialKit account. There is a 7-day free trial.

## Connect your app

Every app uses the same server URL. Each page below has the steps, plan notes and prompts to copy.

| App | How | Steps |
|---|---|---|
| Claude | [SocialKit in Claude's connector directory](https://claude.ai/directory/socialkit) > Connect, then sign in. Every Claude plan. Or add the URL as a custom connector | [socialk.it/en/mcp/claude](https://socialk.it/en/mcp/claude) |
| ChatGPT | [SocialKit in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0844e1d110819192d5b06667998a3d) > Connect, then sign in. Every ChatGPT plan | [socialk.it/en/mcp/chatgpt](https://socialk.it/en/mcp/chatgpt) |
| Cursor | Plugin from this repo, or the `mcp.json` below | [socialk.it/en/mcp/cursor](https://socialk.it/en/mcp/cursor) |
| VS Code | Chat: Open Customizations > MCP Servers > Add Server, HTTP, paste the URL, sign in | [socialk.it/en/mcp/vs-code](https://socialk.it/en/mcp/vs-code) |
| Claude Code | One command, then sign in in the browser (below) | [socialk.it/en/mcp/claude-code](https://socialk.it/en/mcp/claude-code) |
| Gemini CLI | Extension from this repo, or one command with a personal key (below) | [socialk.it/en/mcp/gemini](https://socialk.it/en/mcp/gemini) |

More apps (Codex, Windsurf, Grok, Perplexity, Notion, n8n, Zapier, Make and others) are listed at [socialk.it/en/mcp](https://socialk.it/en/mcp).

### Claude Code

```bash
claude mcp add --transport http --scope user socialkit https://app.socialk.it/core/mcp
```

Then type `/mcp` in Claude Code, choose socialkit and **Authenticate**: your browser opens SocialKit, where you sign in and allow access. For scripts and CI, use a personal key:

```bash
claude mcp add --transport http --scope user socialkit https://app.socialk.it/core/mcp \
  --header "Authorization: Bearer YOUR_PERSONAL_KEY"
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) with a personal key read from an environment variable:

```json
{
  "mcpServers": {
    "socialkit": {
      "url": "https://app.socialk.it/core/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SOCIALKIT_KEY}"
      }
    }
  }
}
```

Or leave out `headers`: Cursor then shows **Sign In** next to SocialKit in its MCP settings, and you allow access in the browser. Installing this repository as a Cursor plugin uses that sign-in.

### Gemini CLI

```bash
gemini mcp add --scope user --transport http --header "Authorization: Bearer YOUR_PERSONAL_KEY" socialkit https://app.socialk.it/core/mcp
```

Or install this repository as an extension. Gemini CLI asks for your personal key during install:

```bash
gemini extensions install https://github.com/socialk-it/socialkit-mcp
```

## Files in this repository

| File | Used by |
|---|---|
| `server.json` | The [official MCP registry](https://registry.modelcontextprotocol.io) |
| `.cursor-plugin/plugin.json` and `mcp.json` | Cursor plugin |
| `gemini-extension.json` | Gemini CLI extension |

## Links

- Docs: [socialk.it/en/mcp](https://socialk.it/en/mcp)
- Privacy: [app.socialk.it/pages/privacy](https://app.socialk.it/pages/privacy)
- Terms: [app.socialk.it/pages/terms](https://app.socialk.it/pages/terms)
- Support: contact@socialk.it

## License

[MIT](./LICENSE). The license covers the files in this repository, not the SocialKit service.
