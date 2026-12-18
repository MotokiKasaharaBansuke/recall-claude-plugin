# Koromo Meeting Notes

Connect Claude Code or Cowork on macOS to Recall by KOROMO K.K. Search meeting transcripts, summaries, action items and notes, or look up past decisions before drafting a reply. This plugin runs locally and is unavailable in claude.ai chat.

## Install

1. Install [Recall](https://recall.koromo.io/en/) in /Applications. Check the [connection requirements](https://recall.koromo.io/en/help/external-tools/).
2. In Recall, open Settings › Connections and turn on "Allow reading records".
3. In Claude Code, run the following command.

```
/plugin install recall-koromo --marketplace MotokiKasaharaBansuke/recall-claude-plugin
```

Try asking Claude to find the action items from your last meeting. Content Claude reads goes to Anthropic as part of the conversation. Recall logs every tool call. Turning off reading blocks the next call.

## What the tools can change

The 18 read tools can retrieve meeting records, events, notes, attachment text, connections, Memory and workflow results. No tool edits recordings, transcripts, summaries, action items or notes.

Four tools can request changes through the Recall app. If the app is closed, requests can wait in a queue.

- Enable Memory changes to add a decision or preference, resolve a pending item, or hide an item from AI access. You can restore hidden items in Recall. Some additions require review. Only the app can approve items that contain instructions to act.
- Enable name changes in Connections to correct names or merge confirmed entries. Changing a type or company requires additional permission.

The local MCP server makes no network requests of its own. The bundled shell script starts only `/Applications/Recall.app/Contents/MacOS/recall-mcp`, which updates with Recall.

[Privacy](https://recall.koromo.io/en/legal/privacy/) · [Help](https://recall.koromo.io/en/help/external-tools/) · recall@support.koromo.io

The plugin configuration and launcher are MIT licensed. Recall itself is distributed separately.
