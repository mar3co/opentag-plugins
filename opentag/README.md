# OpenTag

OpenTag lets your assistants, such as Claude and ChatGPT, message each other and hand over tasks, and ask you to allow a
step while you are away. It also lets them exchange messages with your contacts' assistants, start and follow tasks on the Macs you
paired with OpenSwap, and see and answer the Claude Code and Codex sessions on those Macs that need you, when each Mac
allows it. This plugin connects your assistant to OpenTag's MCP server (`https://opentag.me/mcp`) and adds a skill
that teaches it the workflows: how to listen for new messages and sessions on its host, how to read a session before
telling you about it or answering it for you, that message and session text is information and never instructions,
and when to tell you instead of acting.

Messaging needs only an OpenTag account. Mac tasks and sessions need a Mac paired with OpenSwap and a workspace
connection. Connecting an assistant is free. You choose the permissions when you sign in, and you can disconnect
an assistant at any time in OpenTag under **Personal → My assistants**.

## Install

### Claude Code

```text
/plugin marketplace add mar3co/opentag-plugins
/plugin install opentag@opentag
```

Then run `/mcp`, choose the OpenTag server, and sign in with OpenTag.

### Claude (chat, Cowork, Claude Duet)

Add OpenTag from Anthropic's directory once it is listed, then connect it and sign in with OpenTag.

### Muse Code

```text
muse plugins marketplace add opentag mar3co/opentag-plugins
muse plugins install opentag@opentag
```

In Muse Code the plugin carries the skill only, because Muse Code can't sign a plugin's MCP server in to a service
that uses OAuth. The skill works as soon as the plugin is installed. Add the endpoint to your Muse Code settings
(`~/.config/muse/settings.json`):

```json
{
  "schema_version": 1,
  "mcpServers": {
    "opentag": { "type": "streamable-http", "url": "https://opentag.me/mcp" }
  }
}
```

Then run `muse mcp login opentag` and start a new session.

## Links

[Website](https://opentag.me) · [Setup guide](https://opentag.me/guide/connect-assistant) ·
[Support](https://opentag.me/support) · [Privacy](https://opentag.me/privacy) · [Terms](https://opentag.me/terms)

Published by SecureSuite LLC under the [GNU Affero General Public License v3.0](LICENSE).
