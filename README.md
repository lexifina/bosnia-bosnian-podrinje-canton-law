# Bosnian-Podrinje Canton Goražde: law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Bosnian-Podrinje Canton Goražde, Federation of Bosnia and Herzegovina, Bosnia and Herzegovina, which global-law reads at `bosnia-and-herzegovina/federation/bosnian-podrinje-canton/acts/`.

The law of Bosnian-Podrinje Canton Goražde (Bosansko-podrinjski kanton Goražde), one of the ten cantons of the Federation of Bosnia and Herzegovina, as a git history: one file per article, one commit per law, dated the day it took effect, with the law as the commit's author. `git log` lists every change to an article; checking out a date gives the text in force that day.

It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law), which places it at `ba-05/`. The Federation's own law is in [lexifina/bosnia-federation-law](https://github.com/lexifina/bosnia-federation-law), the state's in [lexifina/bosnia-and-herzegovina-law](https://github.com/lexifina/bosnia-and-herzegovina-law).

Each law is kept in the language and script of the gazette issue it was published in: the issues rotate between Bosnian, Croatian and Serbian, and the Serbian issues are in Cyrillic.

## Source

**Izvor: Službene novine Bosansko-podrinjskog kantona Goražde**, published by Bosansko-podrinjski kanton Goražde, <https://bpkg.gov.ba/sluzbene-novine/7102/sluzbene-novine-bpk-gorazde>: every issue as a PDF with a text layer. The Canton's site asks that the source be named whenever its content is taken or distributed; please keep this attribution when reusing the texts.

## What this repository holds

The canton publishes the Službene novine Bosansko-podrinjskog kantona Goražde on its site for 1997 to 2026; every issue listed there is read. Of the 125 Assembly laws the reader finds in them, 33 are here (from 2014), as:

- the law as enacted, dated the day it took effect; where later laws in the gazette amend it and no official consolidated text has been published since, it is marked `amended, not consolidated` and the amending laws are named (0 laws added on 2026-11-09);
- amending laws, each as an act of its own (0 added on 2026-11-09);
- official consolidated texts (prečišćeni tekst), dated the day of their issue (0 added on 2026-11-09).

Every law is in `zakon/<year>/sn<issue>-<act number>/`, by the year and issue of the gazette and the act's number in it (`zakon/2023/sn015-1202/`), indexed in [registry/ACTS.md](registry/ACTS.md) and [registry/data/acts.json](registry/data/acts.json). The first build (October 2026) had its 4 laws in folders at the top named after them until 2026-11-15; [registry/data/paths.json](registry/data/paths.json) maps every act id to its folder, and `git log --follow` and `tools/on.py` read both. Rulebooks (pravilnik) are in `pravilnik/<year>/sn<issue>-<act number>/` (until 2026-11-15 under `norm/ministarstvo-obrazovanja-bpk/`; the issuing ministry is named in each commit). The top level holds only the documentation, one folder per kind of act (`zakon/`, `pravilnik/`), `data/`, `registry/`, `tools/`, `visualisations/` and `vulnerabilities/`.

Held back, with the reason, in [data/held.json](data/held.json) (92 laws): budget laws and laws amending them (temporary), texts that do not split into articles, laws whose in-force clause cannot be read, and texts a second, independent PDF reader does not confirm. Gazette years whose issues the reader cannot yet read (1997, 1999, 2000, 2001, 2002, 2004, 2005, 2006, 2007, 2008, 2009, 2010, undated) are listed in data/held.json with the reason; their laws are not in the record. 25 issues could not be read or dated and are listed there too.

## Dates

- Each law's commit is dated at **noon, Europe/Sarajevo, on the day it took effect**: the issue's date plus the days the law's own final article names (most often the eighth day after publication).
- Versions that take effect after the retrieval day would go on the `buducnost` branch, never merged into `main`.

## Files

`<folder>/clan-001.md` is Član/Članak 1, `clan-005-a.md` Član 5a. `uvod.md` holds the preamble (the legal basis and the Assembly's adoption), `naslov.md` the title, `potpis.md` the signature block. Chapter headings stay in the file of the article they stand before. One paragraph per line.

## Line-end hyphens

The gazette is set in two justified columns and breaks words at line ends with a hyphen ("Us-/tava"), but it also breaks real compounds at their own hyphen ("Bosansko-/podrinjskog"). A line ending "A-" followed by "B" is joined as "AB" when "AB" occurs unbroken inside a line in the 64 issues more often than "A-B"; as "A-B" when "A-B" occurs unbroken more often; when neither occurs (or both equally often), as "A-B" if B starts with a capital letter or a digit, or A ends in a digit, or the last part of A (6 letters or more) ends in "o" and B (4 letters or more) occurs at least twice as a whole word in those issues (a compound adjective such as "sigurnosno-/tehničkih"); otherwise as "AB". The rule is recorded in each part's decisions.

## How it is checked

- Every version is read back from git on the day it took effect and on the day before; both must match `corpus.json`.
- The letters and digits of every law equal those of the gazette issue, read independently with a different PDF reader, from the first paragraph to the last article; the signature block's lines all occur in it.
- Whether a law was later amended or repealed is judged from every later law in the scanned issues (a law is marked `amended, not consolidated` when a later amending law cites its gazette number next to a word of its subject, or any later law cites it next to words of repeal). Decisions of the Constitutional Court are not checked.
- Health checks: no merge commits, commit dates never go backwards, nothing dated in the future, and every commit's trailers parse.
- [vulnerabilities/](vulnerabilities/): possible drafting mistakes in Bosnian-Podrinje Canton Goražde law, found by global-law's detectors and checked by hand (a placeholder: the detectors have not been run here yet).

## What "author" means

The author of a commit is the law that made it, named by its gazette number, with an e-mail address that cannot exist (`<key>@bpkg.gov.ba.invalid`). The committer is always Lexifina.

## Freshness

<!-- freshness-summary -->
Checked against the official sources: 2026-11-11; 100% of acts verified in the last 7 days, 100% in the last 30 ([data/freshness.json](data/freshness.json)).
<!-- /freshness-summary -->

`python tools/freshness.py <act>` gives an act's status, its last check and the official link. A refresh build script re-reads the canton's list of gazette issues every day (at most two requests a second), reads every new issue, appends new laws and writes these files; [data/status.json](data/status.json) says whether updates are running and whether the source is answering. Acts a later law amends with no official consolidated text are marked `amended, not consolidated` and name the amending laws ([registry/data/acts.json](registry/data/acts.json)); laws and gazette years held back are listed with the reason in [data/held.json](data/held.json), and laws published but not yet in force in [data/pending.json](data/pending.json). Statuses and fields: [data/freshness.json](data/freshness.json).

## Limits

This is not an official publication. The binding text is the one published in the Službene novine Bosansko-podrinjskog kantona Goražde. Only the laws listed in `data/versions.json` and `registry/data/acts.json` are included; amendments published after the last issue read are not in the record.

## Visualisations

[visualisations/](visualisations/): charts of Bosnian-Podrinje Canton Goražde law drawn from this repository. A placeholder for now: no charts have been drawn yet.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
