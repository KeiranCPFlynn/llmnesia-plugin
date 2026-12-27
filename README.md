# LLMnesia for coding agents

LLMnesia is a searchable archive of your past AI chats across ChatGPT,
Claude, Gemini, Grok, DeepSeek and other assistants. This repo gives your
coding agent two skills: `llmnesia-recall`, so it searches that archive
whenever you ask what you previously said, discussed or decided, and
`llmnesia-setup`, so it takes you from a fresh install to a filled archive.

The archive needs two halves. The MCP server is what your agent talks to:

```bash
npx -y @llmnesia/mcp@latest install
```

On Windows PowerShell, use `npx.cmd -y @llmnesia/mcp@latest install`. The
installer registers the server in every coding agent it finds, keeps your
existing MCP servers and settings, and backs up every file it touches.

The other half is the free LLMnesia browser extension, which is what fills
the archive: without it, the server works but every search comes back empty.
Install it from the
[Chrome Web Store](https://chromewebstore.google.com/detail/llmnesia/leekfgbdojiaabifbjbbgiiclannjdkf)
or [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/fdhcfjmddllgfiijpinhcijldkjnoimm).
It saves your chats as you have them and can import older ones. Then open its
**Full settings**, choose **Connect desktop AI** and follow the steps there,
including the full browser restart.

If you would rather be walked through it, install the skills below and ask your
agent to "set up LLMnesia".

## Install the skills

### Claude Code

```
/plugin marketplace add KeiranCPFlynn/llmnesia-plugin
/plugin install llmnesia@llmnesia
```

### Any agent, with the skills CLI

```
npx skills add KeiranCPFlynn/llmnesia-plugin -g
```

The `-g` makes the skills available in every project. Leave it off to install
them only in the folder you are in.

Both commands install the same two skills.

## Where your chats go

The archive is stored on your own computer, and the MCP server searches it
there. When your agent searches the archive or opens a chat, the text it reads
goes to the AI model that agent uses, like anything else in your session.

The plugin itself is only instructions. It collects nothing. The full detail on
the extension, the MCP server and the optional paid Vault is in the
[privacy policy](https://www.llmnesia.com/privacy).

## Learn more

Full MCP setup, verification and troubleshooting for agents:
[llmnesia.com/mcp](https://llmnesia.com/mcp).

Questions: hello@llmnesia.com

## License

[MIT](LICENSE), for the files in this repository.
