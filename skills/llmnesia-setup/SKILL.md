---
name: llmnesia-setup
description: Set up LLMnesia memory for this coding agent, from a registered MCP server to a filled chat archive. Use when the LLMnesia tools are missing, corpus_status reports an empty archive, a search says the archive is empty, or the user asks to set up, connect, install or fix LLMnesia.
---

LLMnesia gives this agent a searchable archive of the user's past AI chats
across ChatGPT, Claude, Gemini, Grok, DeepSeek and other assistants. Setup has
two halves: the MCP server (what you talk to) and the browser extension (what
fills it). The MCP server alone works but stays empty. Walk these steps in
order and stop as soon as something works.

## 1. Is the llmnesia MCP server registered and answering?

Call `corpus_status` (or any LLMnesia tool). If it answers, go to step 2.

If the `llmnesia` MCP server is not registered or does not answer, install it
the official way, exactly as the install guide gives it:

- macOS or Linux: `npx -y @llmnesia/mcp@latest install`
- Windows PowerShell: `npx.cmd -y @llmnesia/mcp@latest install`

Never write an `llmnesia` entry into any client's MCP config by hand, and
never let the user's other MCP servers be touched: the installer owns
registration, it registers `llmnesia` exactly once in each client, keeps
existing settings, and backs up every file it changes. A second hand-written
`llmnesia` entry would conflict with the installer's.

After the install command finishes, tell the user to fully quit and reopen this
client (clients read their MCP config once at startup), then call
`corpus_status` again. If it still does not answer, run the doctor:

```bash
npx -y @llmnesia/mcp@latest doctor
```

Every failing line in its output ends with the exact command that fixes it.
Fix what it names and retry before reporting a blocker.

## 2. Is the archive filled?

Call `corpus_status` and read `conversationCount`.

- If it is greater than 0, setup is already done. Say how many conversations
  the archive holds and stop. No further setup is needed.
- If the corpus is empty or missing, continue to step 3.

An empty corpus right after a correct install is normal, not a failure: the
MCP server works, but nothing has filled it yet.

## 3. Fill the archive: the browser extension

The archive is filled by the free LLMnesia browser extension, not by the MCP
package. The extension also has to be allowed to send chats to the MCP server,
and that is the step people most often miss. Ask the user whether they already
have the extension, then give them only the steps they still need, in your own
words:

1. Install the free LLMnesia browser extension, from the
   [Chrome Web Store](https://chromewebstore.google.com/detail/llmnesia/leekfgbdojiaabifbjbbgiiclannjdkf)
   or, for Edge, from
   [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/fdhcfjmddllgfiijpinhcijldkjnoimm).
2. Bring in older chats: open the extension's popup and choose the import
   button. The user must be signed in to the AI site they are importing from.
   New chats are saved as they happen.
3. In the extension, open **Full settings**, then **Connect desktop AI**. The
   install command shown there is the one from step 1 above, so skip it if it
   has already run.
4. Fully quit the browser and open it again. Closing the window is not enough:
   the browser only finds the connector when it starts.
5. Go back to **Connect desktop AI** and enable automatic sync. It says
   **Connected** when it works.

Optional, to search past coding sessions too: in Full settings, find **Local
coding sessions** and select **Connect helper**. This covers Claude Code,
Codex, ZCode and Mistral Vibe.

On Windows, Claude Desktop needs one more step, which **Connect desktop AI**
shows after sync is enabled.

Then wait for the user to finish. Do not keep searching while the archive is
empty, and do not tell them their chats do not exist: nothing is indexed yet.

When the user says they are done, call `corpus_status` again and say how many
conversations the archive now holds. If it is still empty, read `staleWarning`
in the result and follow it. The usual causes are that the browser was not
fully quit and reopened, or that automatic sync was never enabled.

Never invent setup steps. The store links above and the steps shown in the
extension's own settings are the supported path.
