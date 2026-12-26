---
name: vahiro
description: Researches Polish and EU law with the Vahiro MCP tools - acts, court decisions (Polish courts, the CJEU, the ECHR), tax and ZUS interpretations, guidance of EU bodies (EDPB, EBA, ESMA, ECB, BEREC, VAT Committee), traffic fines and points, counts of NSA and WSA decisions by outcome. Use for any question of Polish or EU law, taxes (PIT, CIT, VAT), ZUS, labour law, GDPR or EU financial regulation, and for how often complaints win in the Polish administrative courts.
license: MIT
---

# Polish and EU law with Vahiro

Vahiro is an MCP server (`https://vahiro.com/mcp`) holding the law of Poland and the EU:
acts of the Dziennik Ustaw, Monitor Polski and EUR-Lex in their editions over time; decisions
of the SN, NSA and WSA, TK, common courts, KIO, the President of UODO, the CJEU and the
European Court of Human Rights (cases against Poland and key cases); interpretations of KIS
(tax), communes, ZUS and PIP; and the guidance of EU bodies: guidelines of the VAT Committee,
EDPB, ESMA, EBA, ECB Banking Supervision and BEREC, the Q&As of the EBA Single Rulebook and of
ESMA, and opinions, statements, decisions, reports and draft technical standards of the EBA and
ESMA. Its tools are `find_acts_for_task`, `search`, `get_act`, `get_judgment`,
`get_interpretation`, `case_law_for_article`, `citing_decisions`, `count_decisions`,
`legal_topics`, `traffic_offences`, `saved_documents` and `save_document`. Their parameters
are in [references/tools.md](references/tools.md).

## When to use it

Use Vahiro, not memory or a web search, whenever the answer depends on Polish or EU law:
taxes (PIT, CIT, VAT, PCC, local taxes), ZUS contributions and benefits, labour law, civil
and family law, companies (KSH), public procurement, GDPR, administrative procedure, banking
and securities rules of the EU, human rights before the ECHR, road traffic fines and penalty
points, a court decision or interpretation by its number, or how many cases the administrative
courts decide and how they end. Law changes every year; an answer from memory may cite a
repealed rate or a renumbered article.

If the Vahiro tools are not available, say so and tell the user that the answer is not checked
against the current law. Do not present an answer from memory as checked.

## Workflow

1. **Find the governing acts.** A situation told in everyday words (`sprzedaż mieszkania
   poniżej wartości rynkowej`, `pożyczka od brata`, `umowa zlecenia ze studentem`) goes to
   `find_acts_for_task` first. Its acts and articles are leads, not answers.
2. **Search in the words of the statute, in Polish.** Translate the user's question into the
   terms the act itself uses: `przychód z odpłatnego zbycia udziałów`, not `selling shares`;
   `cena znacznie odbiega od wartości rynkowej`, not `sold cheaply`. Use `search` with
   `class=law` and `jurisdiction=PL` for a Polish question (it keeps EU acts out).
   Texts are held in their own language: search the Polish law, Polish decisions and
   interpretations, EUR-Lex and the CJEU in Polish, but the ECHR (`courts=["etpc"]`) and the
   guidance of EU bodies (`authorities=["eba"]`, `esma`, `ecb`, `berec`, `vatc`; `edpb` is in
   Polish where translated) in English.
3. **Read the article.** Open it with `get_act` (`id: "PIT"`, `unit: "art. 30b"`),
   or several at once with `units`. Cite only articles you have read this way.
4. **Check the tax authority** (for tax, ZUS and labour questions): `search` with
   `class=interpretation`, optionally `authorities=["kis"]` (or `zus`, `pip`) and
   `sort=newest`. Each result says what it is about and whether the applicant was right.
   Prefer recent ones and those about the same form of business (sp. z o.o., spółka cywilna,
   sole trader). The provisions the interpretations explain lead to the governing article.
5. **Check the courts:** `case_law_for_article` for the article (with `query` to narrow an
   article applied in many kinds of cases), or `search` with `class=judgment` (for tax:
   `courts=["nsa","wsa"]`, and `symbols` to keep one kind of case, such as `["611"]` for
   taxes). Read the decision's relevant part with `get_judgment` and `query`. Before relying
   on a decision, see with `citing_decisions` whether later ones follow it, depart from it or
   reviewed it. Its marks are read from set phrases: read the words it shows.
6. **Check the EU body** (for EU financial, data protection, telecoms or VAT rules): `search`
   with `class=interpretation` and `authorities` (`eba`, `esma`, `ecb`, `berec`, `edpb`,
   `vatc`), in English.
7. **Answer** with the norm, the authority's position and the courts' view, each sourced.

For "the latest" decisions or interpretations, search Vahiro with `sort=newest` or
`date_from` instead of the web: they are there.

## How many, what share, how it changes

A question of numbers ("how many", "what are the chances", "is it growing") about the Polish
administrative courts goes to `count_decisions`, by the symbol of the case: `6272` residence of
foreigners, `6337` their work permits, `611` taxes, `658` inaction.

- Never count from the lists of `search` or `case_law_for_article`. `search` gives the most
  relevant decisions, `case_law_for_article` only those that cite the act: most orders that
  reject a complaint on formal grounds, and decisions published without reasons, are missing.
- Give both shares and say what each is of: upheld among the complaints decided on the merits,
  and among all that ended, those rejected unexamined or discontinued included.
- "Upheld" includes complaints upheld in part. In a case of inaction it means that the court
  found inaction or delay or set a term, not that the permit or decision was granted.
- Pass on what the tool says is left out, above all that the last months are still being
  published.
- `list=true` with an `outcome` gives the decisions behind a number, to check or to cite them.
- Only NSA and WSA are counted. For the other courts say that Vahiro has no counts.

## Reading the results

- Ids from one tool's output are the input of the others (`work_id`, `unit`).
- Copy the `cite:` line printed by an article rather than composing the act's name.
- When `get_act` or `search` says an act has no such article, it is not there: an article
  of the same number in another act is another provision.
- `tekst ujednolicony` is the act in force with all amendments built in: the law as it reads
  today (unofficial only because it is not the Dziennik Ustaw's text).
- A text marked `[wording to come into force later]` is not the law yet. Do not present it as
  in force: say from what day it applies (a note by it or by the article before it gives the
  day) and, where there is one, what the wording in force says until then.
- A card that says **WARNING** holds a text without later amendments: do not take it for the
  law in force.
- The card of a statute lists the regulations made under it by the empowering article. Amounts
  and procedures a statute leaves to a regulation are read in that regulation.
- Under an article `get_act` names the norms of other statutes that exclude it or apply it
  accordingly (`odpowiednio`): read those that touch the case. `references=true` gives them all.
- Long texts come in parts: call again with the `offset` the tool gives.
- A case number can belong to several courts: always give the court.

## The law on a past day

For an event in the past (a sale in 2023, a contract signed in 2021), pass `as_of` with that
date to `get_act` and `search`. A Polish act read for a past day is its newest official text
published by then; when the tool warns of amending acts in effect since, read what they
changed before saying how the provision read on that day.

## Searching well

- Leave `mode` out at first (hybrid). Try `mode=text` for an exact term, `mode=semantic` when
  the words are unknown and the first search found nothing to the point.
- `search` with `act` (a code such as `PIT`, `KC`, `KP`, `pr.not.`, or an ELI such as
  `DU/2004/1564`) finds the parts of one act holding the query's words, in any of their forms,
  and those nearest to it by meaning: if nothing is to the point, use the act's own wording.
- Use `brief=true` when the context is small.
- `legal_topics` lists prepared topics (`zachowek`, `wypowiedzenie-umowy-o-prace`) with their
  acts and articles: a good start for common questions.
- `traffic_offences` gives the fine and penalty points for a road traffic offence, read from
  the regulations in force, with the provision that punishes it: search it with the Polish
  words of the regulation (`prędkości`, `telefonu`) or an article (`art. 92a`).
- A call that fails because Vahiro is restarting can be repeated after 15 seconds.

## Writing the answer

- Answer in the user's language; quote the provision in Polish when its wording matters, with
  a translation.
- Cite each source precisely:
  - an act: the article, title and identifier as the `cite:` line gives them (`art. 30b
    ust. 1 ustawy z dnia 26 lipca 1991 r. o podatku dochodowym od osób fizycznych
    (DU/1991/350)`);
  - a decision: the court, date and case number (`NSA, 12 March 2025, II FSK 1234/22`);
  - an interpretation: the authority, date and signature.
- Link each document by its `in Vahiro:` link; `original:` is the publisher's page.
- An interpretation binds only for its applicant: present it as the authority's position, not
  as law.
- Where a tax or a risk depends on facts (market value, a reason for the price, the cost of
  acquisition, residence), say what it depends on rather than that it will happen.
- Say which parts of the answer come from Vahiro's sources and which do not (general
  knowledge, assumptions about facts).
- For decisions with real consequences, recommend that the user confirm with a tax adviser
  (doradca podatkowy) or a lawyer (adwokat, radca prawny).

## Example

User: "I sold shares in my sp. z o.o. below their market value. Does the tax office care?"

1. `find_acts_for_task` with `task: "sprzedaż udziałów w spółce z o.o. poniżej wartości
   rynkowej"`, `jurisdiction: "PL"` → the PIT act (and the CIT act, for a company selling).
2. `get_act` with `id: "PIT"`, `units: ["art. 19 ust. 1", "art. 30b ust. 1"]`: the office
   may set the income at market value when the price, without a valid reason, differs
   significantly from it; the tax is 19 %.
3. `search` with `query: "zbycie udziałów cena znacznie odbiega od wartości rynkowej"`,
   `class: "interpretation"`, `authorities: ["kis"]`, `sort: "newest"`.
4. `case_law_for_article` with `id: "PIT"`, `article: "art. 19"`,
   `query: "udziały wartość rynkowa"`.
5. Answer: the rule (the office may assess the market value when the price differs
   significantly without a valid reason), what it depends on, the KIS position and the courts'
   view, each with its citation and Vahiro link.
