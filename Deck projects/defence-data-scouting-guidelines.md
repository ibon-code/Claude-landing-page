# Defence data-management vendor scouting: working guidelines

How we run this scouting and build the vendor shortlist, so the next session starts from where this
one ended. This file holds no client data on purpose: the client name, vendor names, contacts,
questionnaire answers, decks, spreadsheets and file locations stay on the local Mac (see the local
project note next to the build script).

## Goal
Give a defence client a ranked shortlist of startups that can clean, consolidate and make AI-ready
a large archive of engineering project data, under strict security rules (on-prem or air-gapped,
one install per classification level, export-controlled data, cleared FR / DE staff).

## Method
1. Long list from desk research, grouped by tier (use case).
2. Outreach email with the challenge brief, then one follow-up; vendors that reply get a 10-minute
   questionnaire (capabilities, deployment, security, people, proof, pilot).
3. Short calls (Granola notes) with the vendors who ask for one.
4. Collect decks: from emails, from links in the questionnaire, from the project Drive folder.
5. Final workbook with only the vendors who completed the questionnaire, ranked by relevance
   within each tier.
6. Pressure test before sending (see rules below), then a separate internal list of inconsistencies.

## Workbook structure (client-facing)
- **Read me**: title, challenge, the scouting told as a funnel (screened, contacted, replied,
  assessed, ranked: sell the size of the work), then 'How to read this file': three steps of the
  challenge, three solution layers mapped to the steps (same names as the band rows in the
  Shortlist), coverage column, ranking rule, sources, tabs. Never introduce a grouping in the
  Read me that the Shortlist does not show with the same name. No subtitle, glossary or internal names.
- **Shortlist**: one row per vendor, by tier and rank. Columns: profile, what they do, fit, proof,
  deployment and security, people / clearance / export control, delivery and pilot, watch-outs,
  contact, deck / demo, sources. A colour-coded coverage column next to the name (FULL / PARTIAL /
  ADD-ON on the three steps clean / ingest / AI-ready). No questionnaire score.
- **Capability matrix**: self-declared maturity of the 12 capabilities.
- **Questionnaire answers**: raw answers, emails removed.
- **Source log**: for every vendor and every Shortlist column, the source behind it.

## Rules learned
- Every cell must trace to a source: questionnaire, call, company deck (with page), email or public
  research. If two sources disagree, write both in the cell; a newer source beats the long list.
- A blank questionnaire answer is "No answer", never "Not offered". An unticked box is "not
  declared", not "absent".
- Flag self-declared claims that look too broad (e.g. all capabilities "in production" for a
  building-block product): "ask for evidence".
- Run an automatic check of the key facts (team, funding, sensitivity, isolated installs, air-gap,
  delivery model, pilot time and budget, export control) against the raw questionnaire.
- Keep text short; explain each technical term in one extra line.
- Name files by version (v2, v3, ...); keep previous versions.
- Vendor-specific decks prepared for the client are summarised, not linked.
- Vendor demo apps built for us (not for the client) are not linked.
- Emails are drafted by Claude and sent by the user.

- Everything vendors say, in the questionnaire or on a call, is self-declared. Never write
  'confirmed in call' or 'no call yet'; a call is not stronger evidence. Real examples from decks
  are welcome, without a 'verified' label. Only shared documents could move a ranking.
- When questionnaire and deck disagree, the deck wins (questionnaires tend to oversell); it is fine
  to write 'deployments up to X (deck); self-declared up to Y'.
- Funding: use the database figure (and name the database) rather than 'not disclosed'.
- Unproven claims: 'self-declared, no evidence given', not 'clarify' or 'ask for evidence'.
- Tiers follow the use case; inside a tier, FULL coverage always ranks above PARTIAL.

- Before each client version, re-read every shared document end to end (decks page by page,
  call transcripts, our own per-vendor notes, every link in the questionnaire, email
  attachments): parallel sub-checks per vendor, then compare against the cells. Typical misses:
  logos read as customers, vendor figures vs public articles, certifications still in audit,
  connectors declared but absent from the vendor's own catalogue, LLM shown only with US models,
  pilots that run on the vendor's SaaS, offices outside NATO.
- Check the Drive copy for the user's own edits before rebuilding, and carry them into the code.
- Internal findings that are not for the client (deck branded for a competitor, inconsistent
  timelines told to vendors) go in the local note, not in the workbook.

## Status (9 Dec 2026)
- v10 of the workbook done: funnel storytelling, layers instead of tiers, full document re-check.
- Next: clarify the open contradictions with a few vendors, add missing call notes, review with the
  client on Thursday, then tell every vendor the outcome.
