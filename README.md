<img src="plugins/vahiro/assets/logo.svg" alt="Vahiro" width="64" height="64">

# Vahiro for Grok Build, Claude Code, ChatGPT, Codex and Gemini

[Vahiro](https://vahiro.com) connects the agent of Grok Build (once Cursor), Claude Code, ChatGPT, OpenAI Codex and Gemini CLI to the law of Poland and the European Union over MCP. The agent stops answering from memory: it searches the current provisions, court decisions and interpretations and gives the article, case number and date you can check.

## What it covers

- **Acts**: Dziennik Ustaw, Monitor Polski and EUR-Lex, in their editions over time (the wording on a past day included).
- **Court decisions**: Supreme Court (SN), administrative courts (NSA, WSA), Constitutional Tribunal (TK), common courts, National Appeal Chamber (KIO), President of UODO under the GDPR, Court of Justice of the EU and General Court, European Court of Human Rights (HUDOC: cases against Poland and key cases).
- **Interpretations**: tax rulings of KIS and the Minister of Finance, ZUS, the Chief Labour Inspector (PIP).
- **Guidance of EU bodies**: guidelines of the VAT Committee, EDPB, ESMA, EBA, ECB banking supervision and BEREC; the Q&A of the EBA Single Rulebook and of ESMA; opinions, statements, decisions, reports and draft technical standards (RTS, ITS) of the EBA and ESMA.
- **Statistics of the administrative courts**: the decisions of NSA and WSA counted by outcome, period, court and symbol of the case.

## Tools

| Tool | What it does |
| --- | --- |
| `find_acts_for_task` | Acts and articles that govern a situation told in everyday words |
| `search` | Articles of acts, decisions and interpretations by words, name or number |
| `get_act` | An act's outline or an article, in its current or past wording, with the changes still to come into force marked and the norms of other statutes that exclude the article or apply it accordingly |
| `get_judgment` | A court decision by id or case number |
| `get_interpretation` | An interpretation by id or number |
| `case_law_for_article` | Decisions that apply an article |
| `citing_decisions` | Later decisions that cite a decision, and whether their words share its view or depart from it |
| `count_decisions` | How many decisions of the administrative courts (NSA, WSA) there are and how they ended, by month, year, court or symbol of the case, with the share of complaints upheld and the decisions behind each number |
| `legal_topics` | Topics with their acts and articles |
| `traffic_offences` | Polish traffic fines and penalty points, read from the regulations in force |
| `saved_documents` | The reader's saved documents |
| `save_document` | Saves a document to the reader's list, or removes it |

Full documentation: [vahiro.com/mcp-for-lawyers](https://vahiro.com/mcp-for-lawyers).

## Setup

1. Install the plugin: in Grok Build open Customize, search `vahiro` and press Add under Marketplace, or choose Plugins → Add → From GitHub Repository and paste `https://github.com/1qwert1/vahiro-open-plugin`. It adds the remote MCP server `https://vahiro.com/mcp` (Streamable HTTP).
2. Press Sign In by the Vahiro server under MCPs in Customize. A Vahiro page opens (OAuth 2.1): sign in, enter the code from the e-mail and press «Połącz».
3. Ask in the chat about a provision, a decision or a tax question. Texts are in the language they are held in: ask in Polish for the Polish law, decisions and interpretations, EUR-Lex and the Court of Justice, and in English for the European Court of Human Rights and the guidance of EU bodies.

The tools need a Vahiro account with a plan; the first 7 days cost 0 zł. Instead of signing in you may use a personal token from Settings → AI assistants, added to the server's entry as `"headers": { "Authorization": "Bearer <token>" }`.

## Claude Code

The same repository is a Claude Code plugin marketplace:

```
/plugin marketplace add 1qwert1/vahiro-open-plugin
/plugin install vahiro@vahiro
```

Then run `/mcp`, choose `vahiro` and sign in: a Vahiro page opens, enter the code from the e-mail and press «Połącz». Without the plugin, one command adds the same server: `claude mcp add --transport http vahiro https://vahiro.com/mcp`.

## ChatGPT and OpenAI Codex

**ChatGPT** (chatgpt.com in a browser on a computer; Plus, Pro, Business, Enterprise or Edu; on Business an admin adds it): Plugins → Add → Add custom MCP server, name `Vahiro`, address `https://vahiro.com/mcp`, authentication OAuth, then Create as a plugin. A Vahiro page opens: sign in, enter the code from the e-mail and press «Połącz». In a chat, pick Vahiro from the tools menu. Step by step: [vahiro.com/vahiro-in-chatgpt](https://vahiro.com/vahiro-in-chatgpt). A custom GPT with Actions uses the same tools over [OpenAPI](https://vahiro.com/v1/tools/openapi.json).

**A new tool is missing in ChatGPT**: ChatGPT keeps the list of tools it read when you connected. Open Plugins → Vahiro, press Refresh, check that the tool is on the list and start a new chat. In a company workspace (Business, Enterprise, Edu) an admin does it; with "Use dynamic tools" off, the admin must publish the change as well. There is no need to remove Vahiro or to connect the account again.

**ChatGPT from this repository** (the desktop app): Plugins → Add → Add a marketplace, paste `https://github.com/1qwert1/vahiro-open-plugin` in Source, leave Git ref and Sparse paths empty and press Add marketplace. The plugin `vahiro` then stands under Plugins → Personal.

**Codex** (CLI):

```
codex mcp add vahiro --url https://vahiro.com/mcp
codex mcp login vahiro
```

The login opens a Vahiro page (OAuth 2.1). The same server in `~/.codex/config.toml`:

```toml
[mcp_servers.vahiro]
url = "https://vahiro.com/mcp"
```

Instead of signing in you may use a personal token from Settings → AI assistants: put it in an environment variable and add `bearer_token_env_var = "VAHIRO_TOKEN"` to the entry. For the skill, copy the folder `plugins/vahiro/skills/vahiro` to `~/.agents/skills/`.

## Gemini

**Gemini CLI** — add the server for every folder, then sign in inside a session:

```
gemini mcp add --scope user --transport http vahiro https://vahiro.com/mcp
```

Run `gemini` and enter `/mcp auth vahiro`. A Vahiro page opens (OAuth 2.1): sign in, enter the code from the e-mail and press «Połącz»; `/mcp` then shows vahiro with its tools. The same server in `~/.gemini/settings.json` (or `.gemini/settings.json` in one project):

```json
{
  "mcpServers": {
    "vahiro": { "httpUrl": "https://vahiro.com/mcp" }
  }
}
```

Instead of signing in you may use a personal token from Settings → AI assistants: add `"headers": { "Authorization": "Bearer <token>" }` to the entry. For the skill, copy the folder `plugins/vahiro/skills/vahiro` to `~/.gemini/skills/` and check it with `/skills list`. Step by step: [vahiro.com/vahiro-in-gemini](https://vahiro.com/vahiro-in-gemini).

**gemini.google.com** — Google offers custom apps for now only on a personal Google account, to those 18 or over, in the US, in English and with History on. On a computer: Settings → Connected Apps → under Custom apps, Add a custom app → the address `https://vahiro.com/mcp` → Next, then sign in on the Vahiro page. In a chat type `@` and choose Vahiro. In Gemini Enterprise the organisation's admin adds the server.

Models of the Gemini API and Vertex AI use the same tools over [OpenAPI](https://vahiro.com/v1/tools/openapi.json).

## Google Antigravity

The folder `plugins/vahiro` is an Antigravity plugin with the MCP server and the skill (Antigravity CLI took the place of Gemini CLI for most users in June 2026):

```
git clone https://github.com/1qwert1/vahiro-open-plugin
agy plugin install ./vahiro-open-plugin/plugins/vahiro
```

Then run `agy`, open `/plugin`, expand vahiro under Installed and choose Sign in. A Vahiro page opens (OAuth 2.1): sign in, enter the code from the e-mail and press «Połącz». Without the plugin, add the server to Antigravity's `mcp_config.json`:

```json
{
  "mcpServers": {
    "vahiro": { "serverUrl": "https://vahiro.com/mcp" }
  }
}
```

## The Vahiro skill

[`plugins/vahiro/skills/vahiro`](plugins/vahiro/skills/vahiro/SKILL.md) is an [Agent Skill](https://agentskills.io): it tells the assistant when to reach for Vahiro (any question of Polish or EU law, taxes, ZUS, labour law) and how to work with it — find the acts, search in the statute's own words, read the article before citing it, check the tax authority and the courts, count decisions with the tool made for it rather than from a list, cite and link each source. The same skill works in Grok Build, Claude, ChatGPT, Codex and Gemini CLI; it needs the Vahiro MCP server connected.

- **Grok Build and Claude Code**: the plugin above ships the skill, nothing more to do. Without the plugin, copy the folder `vahiro` to `~/.agents/skills/` (Grok Build, Codex), `~/.claude/skills/` (Claude Code) or `~/.gemini/skills/` (Gemini CLI).
- **Claude (claude.ai, desktop)**: download `vahiro-skill.zip` from [Releases](https://github.com/1qwert1/vahiro-open-plugin/releases), then Customize → Skills → **+** → Create skill → Upload a skill. Code execution must be on (Settings → Capabilities).
- **ChatGPT**: on Business, Enterprise and Edu plans, Plugins → Skills → Add → Upload from your computer, with the same `vahiro-skill.zip`. On Plus and Free, which have no skills, paste the rule from [vahiro.com/vahiro-in-chatgpt](https://vahiro.com/vahiro-in-chatgpt) into Settings → Personalization → Custom instructions instead.

## Support

kontakt@vahiro.com · [Terms](https://vahiro.com/regulamin) · [Privacy](https://vahiro.com/polityka-prywatnosci)

## License

The plugin's files are under the MIT license. Access to Vahiro's data is governed by its terms.
