# Vahiro

Vahiro connects the agent to the law of Poland and the European Union over MCP. The agent searches current provisions, court decisions and interpretations and gives the article, case number and date you can check.

## What you need

- A Vahiro account with a plan ([vahiro.com](https://vahiro.com)); the first 7 days cost 0 zł.
- Nothing to install or configure: the plugin adds the remote MCP server `https://vahiro.com/mcp`. On first use a Vahiro page opens (OAuth 2.1): sign in, enter the code from the e-mail and press «Połącz».

## What it covers

- **Acts**: Dziennik Ustaw, Monitor Polski and EUR-Lex, in their editions over time.
- **Court decisions**: SN, NSA and WSA, TK, common courts, KIO, the President of UODO, the Court of Justice of the EU and the General Court, the European Court of Human Rights (cases against Poland and key cases).
- **Interpretations**: KIS and the Minister of Finance, ZUS, the Chief Labour Inspector.
- **Guidance of EU bodies**: VAT Committee, EDPB, ESMA, EBA, ECB banking supervision, BEREC.
- **Statistics of the administrative courts**: decisions of NSA and WSA by outcome, period, court and symbol of the case.

## Tools

| Tool | What it does |
| --- | --- |
| `find_acts_for_task` | Acts and articles that govern a situation told in everyday words |
| `search` | Articles of acts, decisions and interpretations by words, name or number |
| `get_act` | An act's outline or an article, in its current or past wording |
| `get_judgment` | A court decision by id or case number |
| `get_interpretation` | An interpretation by id or number |
| `case_law_for_article` | Decisions that apply an article |
| `citing_decisions` | Later decisions that cite a decision |
| `count_decisions` | How many decisions of NSA and WSA there are and how they ended, by month, year, court or symbol of the case |
| `legal_topics` | Topics with their acts and articles |
| `traffic_offences` | Polish traffic fines and penalty points |
| `saved_documents` | The reader's saved documents |
| `save_document` | Saves a document to the reader's list, or removes it |

The plugin also ships the `vahiro` skill, which tells the agent how to research with these tools.

## Example workflow

1. Ask: "Czy sprzedaż mieszkania przed upływem 5 lat od zakupu jest opodatkowana PIT?"
2. The agent finds the acts that govern the question, reads the article in its current wording and looks for interpretations and decisions that apply it.
3. The answer names each source, so you can open it and check it.

Ask in Polish for Polish law and decisions, and in English for the European Court of Human Rights and the guidance of EU bodies.

## Support

kontakt@vahiro.com · [Terms](https://vahiro.com/regulamin) · [Privacy](https://vahiro.com/polityka-prywatnosci)
