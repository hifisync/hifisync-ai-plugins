# HiFiSync for AI assistants

HiFiSync is an independent hi-fi catalogue whose values trace to manufacturer documents, independent lab measurements and reputable secondary sources such as magazines, shops or distributors. This plugin connects your assistant to HiFiSync's public MCP server and adds five skills that tell the assistant how to use it carefully.

Ask things like:

- Will a Hegel H400 drive ProAc K6 Signature speakers at 3 m?
- Compare the Hegel H190v and the Hegel H400.
- Does adding two REL T/7x subwoofers make sense in my system?
- Show me my current HiFiSync system.

## What it contains

- **One remote MCP server**, `https://hifisync.com/mcp` (Streamable HTTP). It has eight read-only tools: four catalogue tools that work without an account (`search_catalogue`, `get_component`, `compare_components`, `check_pair`) and four that read your own HiFiSync account once you connect it (`list_my_systems`, `get_my_system`, `list_my_rooms`, `list_my_favourites`). Full reference: https://hifisync.com/agent-setup.md
- **Five skills** (Markdown instructions, no code): `hifi-system-builder`, `amp-speaker-compatibility`, `room-and-subwoofer`, `upgrade-advisor`, `equipment-comparison`.
- Icons in `assets/`.

## What it runs, sends and fetches

The plugin contains no executable code, hooks or scripts. The assistant sends tool calls to `https://hifisync.com/mcp` only: the component names, ids and listening distance in your question. When you connect your account, the assistant signs you in with OAuth 2.1 on hifisync.com and you approve the connection there; the assistant then sends an access token with its calls. Nothing is sent anywhere else.

HiFiSync keeps daily counts of calls by tool, client, outcome and whether the call was signed in, without your IP address or search words. A connection lasts 90 days at most and can be revoked under Settings, Connected apps on hifisync.com. Privacy policy: https://hifisync.com/privacy. Terms: https://hifisync.com/terms.

## What it does not do

Its tools only read: none of them can change or delete anything in your account. It gives no prices, dealers or stock, and does not export the catalogue. Pairing and room results are calculations from published figures and the room dimensions you saved, not measurements of your room.

## Install

Claude Code:

```bash
claude plugin marketplace add hifisync/hifisync-ai-plugins
claude plugin install hifisync@hifisync
```

Codex:

```bash
codex plugin marketplace add hifisync/hifisync-ai-plugins
codex plugin add hifisync@hifisync
```

Claude and ChatGPT: install HiFiSync from the assistant's directory once it is listed there. Until then, add `https://hifisync.com/mcp` as a custom connector (https://hifisync.com/agent-setup.md).

## Support

Questions and problems: hello@hifisync.com. Security reports: see SECURITY.md.

Version 1.0.0.
