---
name: llmnesia-recall
description: Recall what was said in past AI chats from the user's LLMnesia archive. Use when the user asks "what did we decide", "last time", "remember when", "earlier chat", "my conversations", or mentions a past project, person or decision by name. Also use when the answer might be in anything the user previously discussed in any assistant.
---

LLMnesia is the user's searchable archive of past AI conversations across
ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok and other assistants. It
holds history your own memory cannot see.

## 1. Check the tools first

Confirm the LLMnesia MCP tools are available: `search_conversations`,
`get_conversation`, `corpus_status`. If they are not, say plainly that LLMnesia is not connected and answer from what you can
otherwise see. Never answer as if you had checked the archive.

## 2. When to search

- Past decisions, agreements or conclusions ("what did we decide about...").
- Earlier sessions or chats ("last time", "remember when", "earlier chat").
- People, projects, products or topics the user has mentioned before.
- Anything the user previously said, thought, discussed or worked on, in any
  assistant.
- At the start of work the user has likely been through before, so earlier
  conclusions are not lost.

## 3. When not to search

- Greenfield work with no history implied.
- Typo fixes and purely local edits.
- Questions fully answered by the open files in front of you.

One or two searches is normal. Stop when the question is answered; do not
keep searching for more.

## 4. How to search

- Call `search_conversations` with the distinctive words the old chat would
  contain (for example "SQLite plan dropped"). Search mainly matches words, so
  names and technical terms work better than a full question.
- If nothing relevant comes back, retry with synonyms, product names or other
  terms the user would have typed then.
- When an exact name, id, or a "was this ever discussed" answer matters, pass
  `match_mode` `'all'` or `'phrase'`; those modes stay exact, and you can
  also filter with `title`, `platform`, `date_from`, `date_to` and `limit`.
- Titles are often misleading. Open a promising result with
  `get_conversation` (pass its `id`) instead of judging it by title.
- Before concluding something does not exist, check `corpus_status`: it says
  when the corpus last received data and how many conversations it holds.
  A missing chat may mean the archive stopped syncing, not that the chat
  never happened.
- If `corpus_status` shows an empty corpus (0 conversations), the archive has
  never been filled: hand over to the `llmnesia-setup` skill instead of
  reporting that nothing was found.

## 5. Always cite your sources

End every answer built on LLMnesia with a Sources list linking each chat you
used, using each result's `sourceUrl`: its original URL when available,
otherwise its local LLMnesia Viewer link. Include the links without waiting
for the user to ask.
