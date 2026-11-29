# RedPages
A central location for data sets used by PTorrent http://github.com/michaelrendier/PTorrent

**The Red Pages** (named to tell it apart from the Yellow Pages of human history) is the multi-user compilation of the
**data sets** that PTorrent users point PTorrent at: what each data set is, where it lives, how to reach it, and the
rules that come with it (licensing, API usage limits, credentials, robots.txt, contact addresses for access requests).

It is **only a list of data sets**. Every PTorrent app (console, web, Android, and the operating-system builds to come)
periodically pulls it and checks and updates its own on-device store; this needs no interaction from the user. When a
user points PTorrent at a data set that is not in the list yet, that data set, with its methods of navigation, is what
gets added here.

| The Red Pages holds | The Red Pages does **not** hold |
|---|---|
| data set identity, location, download routes | evaluations: those live in the user's own `.ptorrent` files |
| navigation: API, TAP/ADQL, bulk dumps, sitemaps, crawl rules | who uses a data set or for what: public usage is carried by the **evaluation seeds** |
| licence and citation requirements, API limits, credential needs | private or proprietary work, keyed or password-protected URLs, anything not marked shareable |
| robots.txt status, in-situ (no-download) evaluation possible or not | personal data |

## ContextPlease — the context library for this repository

**ContextPlease** (https://github.com/michaelrendier/ContextPlease, a sibling repository: `../ContextPlease` in
ThePlace) is the *Manual Transmission Context Continuity* library: the versioned record that lets a new human
or AI agent pick up this project without rediscovering it. Nothing in it is loaded automatically; whoever works
here chooses which file to read and when, so what carries over between sessions is exactly what was
deliberately carried. Its `README.md` is the entry point and the rule set (no fitted parameters; failures stay
in the code and data; read before you edit).

What it holds that concerns **RedPages**:

| Where in ContextPlease | What it is for this repository |
|---|---|
| `claude/.clauderc_context_1` (`## RedPages`) | the current state of this repository, one overwritten entry |
| `claude/.clauderc_context_2` | an append-only dated log of what happened and why |
| `claude/hist_prime/RedPages/` | every context primer written about this repository |
| `claude/hist_wiki/RedPages/` | point-in-time **copies** of this repository's wiki |
| `claude/scratchpad/<date>_<topic>/` | dated working directories (scripts, outputs, audits) with a README each |
| `claude/references/INDEX.md` | the ledger of every third-party work downloaded, with title-page verification |

**Authority.** This repository's own files, dated, outrank the ContextPlease copies of them (the `hist_*`
directories are snapshots and can lag). The current statement of the author outranks both. Where the two
disagree, the disagreement is a bug to be recorded, not resolved by guessing.

## The wiki: one page per data set
The [wiki](https://github.com/michaelrendier/RedPages/wiki) is the human-readable side: one exhaustive page per data set,
kept up to date for every data set used or submitted, with the indicators

| indicator | question it answers |
|---|---|
| 🔑 credentials | do you need personal, private credentials (an account, a login, a key)? |
| ⚙ API | is there an API, and what are its limits and requirements? |
| 🤖 robots.txt | is robots.txt-compliant crawling possible? |
| ⟳ in situ | can it be evaluated in situ (without downloading the files)? |

and a subsection for evaluation and in-situ scripts (a user may opt out of sharing these when the work is proprietary).

## PTorrent's purposes (the context for every entry)
A. data set **identification** · B. data set **navigation** · C. data set **download** · D. data set **evaluation** ·
E. **in-situ** evaluation (without downloading) · F. **seeding** of evaluations, torrent style.

## Labelling, access and attribution
- Entries follow NIST and MITRE guidance on labelling (TLP 2.0, STIX 2.1 markings, CSAF, CWE / CAPEC / ATLAS, as
  normalised by PTorrent's core): cybersecurity-relevant work, dirty, infected or poisoned data sets, and private or
  proprietary work are labelled as such.
- **ORCID is required** to seed dangerous data, and to reach the "contact this researcher" form. Contact details are
  shown only after a user's ORCID is provided **and confirmed**.
- Anonymous seeding is allowed for ordinary data sets, but **not** for seeds that carry danger labels, password-protected
  seeds, or private or proprietary projects. Without a confirmed ORCID and a paper trail, that whole section of the seeds
  on another researcher's machine stays invisible: valid attribution in someone else's paper and security both need the
  paper trail. A seed may show its providing researcher inline, linked to their profile.
- Password-protected seeds are useless unless the researcher who knows their dangers personally passes on the keys; for
  now that researcher, a human, judges each request for access to dangerous data.

## Security
Seeds travel between researchers' machines, so PTorrent is engineered against privilege escalation, remote-access trojans,
key theft and data-borne attacks; what is built and what is not is in PTorrent's
[SECURITY.md](https://github.com/michaelrendier/PTorrent/blob/main/SECURITY.md). **Report a vulnerability or an attack
vector found in your own work: [https://github.com/michaelrendier/PTorrent/security/advisories/new](https://github.com/michaelrendier/PTorrent/security/advisories/new)**; please do not open a public issue for one.

## Status (2026-11-28)
The repository and the wiki's front page are set up. **Not built yet:** the machine-readable list itself (its file layout
and schema, and how an app pulls and merges it) and the per-data-set wiki pages. Those come with PTorrent's users
implementation and its `.ptorrent` creation utility.

Licence: GNU GPL v3 (`LICENSE`). Author: Cody Michael Allison (Michael Rendier, [@michaelrendier](https://github.com/michaelrendier)).
