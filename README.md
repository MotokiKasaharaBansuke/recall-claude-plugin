# Recall

Recall is a Mac app that transcribes your meetings and calls on the Mac itself and keeps the record there. This plugin connects Claude to the MCP server that ships inside Recall.app, so Claude can search your past conversations, read their summaries and action items, look up dated decisions about a company or person, read your notes, and check your own decisions and ways of writing before it drafts a reply.

## Install

In Claude Code:

```
/plugin install recall-koromo --marketplace MotokiKasaharaBansuke/recall-claude-plugin
```

## Before you install

- macOS only. Install Recall from https://recall.koromo.io/en/ into /Applications.
- In Recall, open Settings › Connections and turn on "Allow reading records" (Recall Pro).
- What Claude reads is sent to Anthropic. Every read is logged in Settings › Connections, and turning the switch off applies from the next read.
- Records and notes are read only. Memory (your second brain) and names in Connections can be changed only when you turn on their own switches in Recall.

The plugin contains no server code. It starts `/Applications/Recall.app/Contents/MacOS/recall-mcp`, which is updated with the app. It runs in Claude Code and in Cowork on your Mac, not in claude.ai chat.

Privacy policy: https://recall.koromo.io/en/legal/privacy/ · Help: https://recall.koromo.io/en/help/external-tools/ · Contact: recall@support.koromo.io

This repository holds only the plugin definition (MIT License). Recall itself is not open source.
