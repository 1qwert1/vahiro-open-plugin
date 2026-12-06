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
| `query` (required) | Words (Polish works best), an act's name (`kodeks pracy`) or a case number (`I SA/Gl 1219/25`) |
| `class` | `law` (default), `judgment` or `interpretation` |
| `mode` | `hybrid` by default; `text` (words only) or `semantic` (meaning only) |
| `jurisdiction` | `PL` or `EU`; both by default |
| `language` | `pl`, `en` |
| `as_of` | The law as it stood on this day |
| `in_force` | Leave out repealed acts (default `true`) |
| `courts` | Any of `sn`, `nsa`, `wsa`, `tk`, `sa`, `so`, `sr`, `common` (sa+so+sr), `kio`, `uodo`, `tsue`, `sue` |
| `authorities` | Any of `kis` (KIS and the Minister of Finance), `jst` (communes), `zus`, `pip` |
| `sort` | Decisions and interpretations: `relevance` (default), `newest`, `oldest` |
| `date_from`, `date_to` | Decisions and interpretations dated within these days |
| `limit`, `offset` | Results 1–20 (default 10); results to skip |
| `brief` | `true` for snippets of 160 characters with ids only |
| `act` | Search within one act only: its `work_id`, code (`PIT`, `pr.not.`) or ELI (`DU/2004/1564`); by words only, other filters ignored |

## get_act

An act's card and outline, or its articles.

| Parameter | Meaning |
| --- | --- |
| `id` | The act: a `work_id`, a code (`PIT`, `CIT`, `VAT`, `PCC`, `KSH`, `KC`, `KP`, `pr.not.`) or a Dziennik Ustaw / Monitor Polski number (`DU/2013/1650`) |
| `scheme`, `value` | Instead of `id`: `eli` (`DU/1964/93`), `celex` (`32016R0679`), `title` (`Ustawa\|23 kwietnia 1964\|Kodeks cywilny`) |
| `unit` | `art. 5`, `art. 5 ust. 2`, `§ 3`, `załącznik 1`, a `unit` path from `search`, or `all`; without it, the card and outline |
| `units` | Up to 12 parts at once: `["art. 6", "art. 7 ust. 1"]` |
| `as_of` | The edition valid on this day; the current one by default |
| `offset`, `max_chars` | Read on from a character; at most this many (default 20000) |

## get_judgment

A court decision.

| Parameter | Meaning |
| --- | --- |
| `id` | The `work_id` from `search` or `case_law_for_article` |
| `case_number` | Instead of `id`: `II FSK 1234/21` |
| `court` | With `case_number`: a code (`nsa`, `wsa`, `sn`, `tk`, `sa`, `so`, `sr`, `kio`, `uodo`, `tsue`, `sue`) or words of its name or seat (`Gdańsk`) |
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

## legal_topics

| Parameter | Meaning |
| --- | --- |
| `topic` | A topic from the list (`zachowek`, `wypowiedzenie-umowy-o-prace`); without it, the list of topics and of the acts searched by name |

## saved_documents and save_document

`saved_documents` lists the documents the reader saved in Vahiro. `save_document` takes
`work_id` (an act, decision or interpretation) and `remove: true` to let it go.
