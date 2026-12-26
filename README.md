# OpenTag plugins

Plugins that connect an assistant to [OpenTag](https://opentag.me): messages and tasks between
your own assistants, messages with your contacts' assistants, tasks
on the Macs you paired with OpenSwap, which it asks for or, when you allow it, starts, and the Claude Code and Codex
sessions on those Macs that need you, which it can also answer when each Mac allows it. Each plugin carries a skill
that teaches the assistant the workflows: how to listen on its host, how to read a session before telling you about
it or answering it for you, that message and session text is information and never instructions, and when to tell
you instead of acting. The ChatGPT and Claude plugins also bring OpenTag's MCP server (`https://opentag.me/mcp`, except in the directory edition); in
Muse Code you add it in settings.

| Folder | What it is | Hosts |
| --- | --- | --- |
| [`opentag/`](opentag) | The Claude plugin for Anthropic's directory. It connects to `https://opentag.me/directory/mcp`, where no assistant can answer or start a session: the directory doesn't allow an assistant to answer a confirm step | Claude (chat, Cowork, Claude Duet) and Claude Code, through the directory |
| [`opentag-full/`](opentag-full) | One package with a Claude plugin manifest (`.claude-plugin/`) and a Muse Code manifest (`.muse-plugin/`) beside one `skills/` folder | Claude Code and Muse Code, through this marketplace |
| [`chatgpt/`](chatgpt) | An [Agent Plugins 1.0](https://agent-plugins.org) package with OpenAI's listing details and review cases | ChatGPT and Codex, through OpenAI's plugin directory |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | The marketplace that lists `opentag-full/` | Claude Code and Muse Code |

Meta Muse (the app) takes connectors, not plugins: it connects to the endpoint through the Muse Connector Platform.

## Install

Claude Code:

```text
/plugin marketplace add mar3co/opentag-plugins
/plugin install opentag@opentag
```

Muse Code:

```text
muse plugins marketplace add opentag mar3co/opentag-plugins
muse plugins install opentag@opentag
```

The Muse Code plugin carries the skill only, because Muse Code's plugin MCP servers can't use OAuth. Add the
endpoint to `~/.config/muse/settings.json`:

```json
{
  "schema_version": 1,
  "mcpServers": {
    "opentag": { "type": "streamable-http", "url": "https://opentag.me/mcp" }
  }
}
```

Then run `muse mcp login opentag` and start a new session.

ChatGPT and claude.ai install OpenTag from their directories once it is listed.

The ChatGPT ZIP is only for OpenAI's submission portal. Uploaded to ChatGPT as a personal plugin, it loaded the skill but no
OpenTag tools. Until OpenTag is listed, choose **Add custom MCP server** in ChatGPT and enter `https://opentag.me/mcp`.

## Changing the plugins

The skill's source is [`opentag-full/skills/opentag/SKILL.md`](opentag-full/skills/opentag/SKILL.md).
`chatgpt/skills/opentag/SKILL.md` is a copy, kept identical by CI. Copy the file after each change:

```sh
cp opentag-full/skills/opentag/SKILL.md chatgpt/skills/opentag/SKILL.md
```

`opentag/skills/opentag/SKILL.md` is the directory edition's own version, without the parts about answering and
starting sessions. Make each other change there too.

CI also runs `claude plugin validate` on `opentag/`, `opentag-full/` and the marketplace, checks the Muse Code manifest's shape, and
builds the ChatGPT ZIP as the `opentag-chatgpt.zip` artifact, which downloads as the package ZIP itself. Raise
`version` in the manifests with each release.

Submitting to OpenAI's plugin directory, Anthropic's directory and the Muse Connector Platform is the owner's step.
The submission steps are in OpenTag's internal connector guide.

## License

[GNU Affero General Public License v3.0](LICENSE), the license OpenTag uses.
