# Vahiro tools and their parameters

All tools are read-only except `save_document`. Dates are `YYYY-MM-DD`.

## find_acts_for_task

The acts and articles that govern a situation told in everyday words.

| Parameter | Meaning |
| --- | --- |
| `task` (required) | The situation in plain words: `otwarcie prywatnej przychodni`, `import elektroniki z Chin` |
| `jurisdiction` | `PL`, `EU` or `EU,PL` (both by default) |
| `language` | Language of the texts; all by default |
| `as_of` | The law as it stood on this day |
| `limit`, `offset` | Acts 1–20 (default 10); results to skip |
| `brief` | `true` for a short answer |

## search

Articles of acts, court decisions or interpretations.

| Parameter | Meaning |
| --- | --- |
| `query` (required) | Words in the language of the texts (Polish for the Polish law, decisions and interpretations, EUR-Lex and the CJEU; English for the ECHR and the guidance of EU bodies), an act's name (`kodeks pracy`) or a case number (`I SA/Gl 1219/25`) |
| `class` | `law` (default), `judgment` or `interpretation` |
| `mode` | `hybrid` by default; `text` (words only) or `semantic` (meaning only) |
| `jurisdiction` | `PL` or `EU`; both by default |
| `language` | `pl`, `en` |
| `as_of` | The law as it stood on this day |
| `in_force` | Leave out repealed acts (default `true`) |
| `courts` | Any of `sn`, `nsa`, `wsa`, `tk`, `sa`, `so`, `sr`, `common` (sa+so+sr), `kio`, `uodo`, `tsue`, `sue`, `etpc` (European Court of Human Rights, in English) |
| `symbols` | Decisions of the NSA and WSA with these case symbols: a symbol (`6272` foreigners' residence, `658` an authority's silence) or a basic symbol for every symbol under it (`627`, `611` taxes) |
| `authorities` | Any of `kis` (KIS and the Minister of Finance), `jst` (communes), `zus`, `pip`, and EU bodies: `vatc` (VAT Committee guidelines, English), `edpb` (EDPB guidelines and recommendations, Polish where translated), `esma` (guidelines, Q&As, opinions, statements, decisions, final reports), `eba` (guidelines, recommendations, Single Rulebook Q&As, opinions, decisions, draft technical standards), `ecb` (ECB Banking Supervision guides, English), `berec` (BEREC guidelines, English) |
| `sort` | Decisions and interpretations: `relevance` (default), `newest`, `oldest` |
| `date_from`, `date_to` | Decisions and interpretations dated within these days |
| `limit`, `offset` | Results 1–20 (default 10); results to skip |
| `brief` | `true` for snippets of 160 characters with ids only |
| `act` | Search within one act only: its `work_id`, code (`PIT`, `pr.not.`) or ELI (`DU/2004/1564`); by words and by meaning; `class`, `mode` and the filters are ignored |

## get_act

An act's card and outline, or its articles. A unit marked `[wording to come into force later]`
is not in force yet; with `as_of` set to a later day, it is read as it will stand on that day.

| Parameter | Meaning |
| --- | --- |
| `id` | The act: a `work_id`, a code (`PIT`, `CIT`, `VAT`, `PCC`, `KSH`, `KC`, `KP`, `pr.not.`) or a Dziennik Ustaw / Monitor Polski number (`DU/2013/1650`) |
| `scheme`, `value` | Instead of `id`: `eli` (`DU/1964/93`), `celex` (`32016R0679`), `title` (`Ustawa\|23 kwietnia 1964\|Kodeks cywilny`) |
| `unit` | `art. 5`, `art. 5 ust. 2`, `§ 3`, `załącznik 1`, a `unit` path from `search`, or `all`; without it, the card and outline |
| `units` | Up to 12 parts at once: `["art. 6", "art. 7 ust. 1"]` |
| `as_of` | The edition valid on this day; the current one by default |
| `references` | `true`: instead of the text, all the norms of other statutes in force that exclude the article of `unit` or apply it accordingly; without `unit`, those on the whole act |
| `offset`, `max_chars` | Read on from a character; at most this many (default 20000) |

## get_judgment

A court decision.

| Parameter | Meaning |
| --- | --- |
| `id` | The `work_id` from `search` or `case_law_for_article` |
| `case_number` | Instead of `id`: `II FSK 1234/21` |
| `court` | With `case_number`: a code (`nsa`, `wsa`, `sn`, `tk`, `sa`, `so`, `sr`, `kio`, `uodo`, `tsue`, `sue`, `etpc`) or words of its name or seat (`Gdańsk`) |
| `unit` | A part to read from (`reasoning:5#6`) |
| `query` | Words to find: the parts of the reasoning holding most of them, instead of the whole text |
| `offset`, `max_chars` | Read on from a character; at most this many (default 20000) |

## get_interpretation

An interpretation of an authority.

| Parameter | Meaning |
| --- | --- |
| `id` | The `work_id` from `search` |
| `signature` | Instead of `id`: `0111-KDIB2-3.4015.379.2026.2.AD` |
| `offset`, `max_chars` | Read on from a character; at most this many (default 20000) |

## case_law_for_article

Decisions that apply an article, newest first.

| Parameter | Meaning |
| --- | --- |
| `id` or `scheme` + `value` | The act, as in `get_act` |
| `article` | `art. 220`, `art. 220 § 3`; the whole act without it |
| `courts` | As in `search` |
| `query` | Only decisions holding these words (`udziały wartość rynkowa`) |
| `limit`, `offset` | Decisions 1–20 (default 10); results to skip |

## citing_decisions

Decisions whose text names a decision by its case number, newest first, with the words around
the number. A citation may be marked `reviews` (the number stands in the operative part),
`disputed` (words of a departure or of a different view near it) or `followed` (words of
sharing the view or of settled case law).

| Parameter | Meaning |
| --- | --- |
| `id` | The `work_id` of the decision cited |
| `case_number` | Instead of `id`: `III CZP 12/20`, `C-753/22`; Vahiro need not hold the decision itself |
| `stance` | Only citations marked `disputed`, `followed` or `reviews` |
| `courts` | Citing decisions of these courts only, as in `search` |
| `limit`, `offset` | Decisions 1–20 (default 10); results to skip |

## count_decisions

How many decisions of the Polish administrative courts (NSA, WSA) there are and how they ended:
a table for WSA and one for NSA, with the share of complaints upheld (NSA: of WSA decisions set
aside) among those decided on the merits and among all that ended, and what the numbers leave
out. With `list` it gives the decisions behind the numbers. Other courts are not counted.

| Parameter | Meaning |
| --- | --- |
| `symbols` | Symbols of the case, as in `search`: `["6272"]`, `["627", "6337"]`; every case without it |
| `courts` | `nsa`, `wsa`; both by default |
| `seat` | One WSA by its city: `Warszawa`, `Wrocław` |
| `date_from`, `date_to` | Days of the decisions; the last year by default |
| `case_type` | `inaction` (inaction and delay, SAB), `complaint` (other complaints to a WSA, SA), `cassation` (OSK, FSK, GSK) or `interlocutory` (OZ, FZ, GZ) |
| `group_by` | Rows of the tables: `month` (default, ten years at most), `year`, `court` or `symbol` |
| `list` | `true` for the decisions instead of the tables, newest first |
| `outcome` | With `list`, only those that ended so. WSA: `upheld`, `dismissed`, `rejected`, `discontinued`. NSA: `cassation_dismissed`, `set_aside`, `cassation_ended`, `appeal_dismissed`, `appeal_allowed`. Both: `procedural`, `unrecognised`, `missing` |
| `limit`, `offset` | With `list`: decisions 1–20 (default 20); decisions to skip |

## legal_topics

| Parameter | Meaning |
| --- | --- |
| `topic` | A topic from the list (`zachowek`, `wypowiedzenie-umowy-o-prace`); without it, the list of topics and of the acts searched by name |

## traffic_offences

The rows of the Polish tariff of mandates (table B, road traffic offences) and of the table of
penalty points, read from the regulations in force: for each row the fine of a penalty notice
or the points, the provision that punishes the offence and the rule of the road it breaks,
with the acts the tables come from.

| Parameter | |
| --- | --- |
| `query` | Polish words of the offence as the regulations write them (`prędkości`, `pieszemu przejściu`, `telefonu`), an article (`art. 92a`) or a code (`E 05`); without it, the parts of both tables |

## saved_documents and save_document

`saved_documents` lists the documents the reader saved in Vahiro. `save_document` takes
`work_id` (an act, decision or interpretation) and `remove: true` to let it go.
