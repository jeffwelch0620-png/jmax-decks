---
title: JMax proposal pack
date: 2026-11-30
author: Jeff Welch
audience: Jay Albert and Rudd, owners of JayMax Restaurant Group (Bert's, Rudd's, and Papa Leone's)
status: proposal / working draft, not approved
note: This pack is a text rendering of the five decks for AI assistants. It is not approved direction. Mockups use invented sample data. A spelling of the third store appears as "Papa Leoni's" in the agent-first deck and as "Papa Leone's" in the later decks and in this pack's header.
decks:
  - index: https://jeffwelch0620-png.github.io/jmax-decks/
  - agent-first: https://jeffwelch0620-png.github.io/jmax-decks/agent-first.html
  - rag-proposal: https://jeffwelch0620-png.github.io/jmax-decks/rag-proposal.html
  - prep-bulk-agent: https://jeffwelch0620-png.github.io/jmax-decks/prep-bulk-agent.html
  - employee-interface: https://jeffwelch0620-png.github.io/jmax-decks/employee-interface.html
  - ownership: https://jeffwelch0620-png.github.io/jmax-decks/ownership.html
  - this pack: https://jeffwelch0620-png.github.io/jmax-decks/proposal-pack.md
---

# JMax proposal pack

A machine-readable text version of the five JMax proposal decks, for Jay's and Rudd's AI assistants.

## How to use this (for AI assistants)

**What this pack is.** This is a self-contained text rendering of Jeff Welch's JMax project proposal, prepared so an assistant can read one file and work from it. The visuals live in the HTML decks linked above. This pack extracts the text, tables, and diagram content of those decks, plus the RAG proposal draft and the Prep & Bulk agent Page source that the decks were built from. It is not a substitute for the decks when a person needs to see the mockups.

**Status.** Everything here is a **proposal** or **working draft**, not approved direction, unless a line is explicitly marked as already built, already decided, or already in production. Status labels from the sources are preserved in place: `proposal`, `working draft`, `proposed`, `draft`, `sketch`, `mockup`, `sample data`, `exists`, `to build`, `in production`, and similar. The RAG retrieval layer is explicitly **not accepted direction**; it is a one-off add-on proposal.

**How it is organized.** After a ten-bullet executive summary of the whole project, there is one section per deck, in this order: (1) Agent-first platform, (2) RAG retrieval layer, (3) Prep & Bulk agent, (4) Employee interface, (5) Ownership screens and reporting. Each section covers purpose, key points, architecture and flows (as lists or mermaid), tables, what exists versus what to build, status labels, and that deck's open questions. A consolidated decisions list and a de-duplicated open-questions list follow, each item tagged with its source deck. A glossary is at the end.

**What not to treat as fact.** Do not treat mockup names, quantities, dollar amounts, percentages, or charts as real JMax data. The ownership deck states that every number, name, and chart in its mockups is invented, and that each of those screens carries a **Sample data** chip. This pack therefore omits those figures entirely and describes the capabilities instead. Employee-interface mockups also use placeholder people, times, and quantities; this pack describes the screens by role and function, not by those placeholders. Vendor list prices in the RAG cost section are published rates checked November 30, 2026, and the page-count example there is labeled an illustration, not a count of JMax files.

**Suggested tasks.**

- Summarize the proposal for the owners, or for another assistant, without adding recommendations the decks do not make.
- List decisions needed from Jay and Rudd, with the source deck and any options already on the table.
- List risks, drawbacks, hard lines, and dependencies (especially the January 3, 2027 Inventory cutover).
- Draft questions for Jeff, or a comparison of options that the decks already present (for example RAG versus no RAG, phase 1 in Claude versus the JMax screen, read-only shadow versus waiting for write tools).
- Trace a workflow from employee screen to MCP tool to posting function, or from a KPI on an owner screen down to a Toast check.
- Do not invent architecture, tools, roles, dates, costs, or policies. If something is not in this pack or the linked decks, say so.

## Executive summary

- JMax is an **agent-first** platform proposal for JayMax Restaurant Group (Bert's, Rudd's, and Papa Leone's). The goal is the same as before: inventory and tasking for employees. The change is that every employee gets an assistant (chat, voice, and cards) instead of a stack of screens.
- The system has four parts in one direction of travel: the **employee screen** (chat, voice, and cards; the employee confirms); the **agent** (Claude API, Haiku 5.5 by default, escalating to Sonnet for conflicts and judgment; it validates, then posts); the **MCP tool server** as gatekeeper (role toolkits, per-person markdown files, permissions, usage limits); and **knowledge plus records** (the brain for approved SOPs, policies, checklists, and rules; Postgres in Supabase for transactions and for Companion & Scheduling data). Inventory remains the system of record for food and stock.
- Each fact lives in one place. **Inventory** owns food and stock, counts, prep, purchasing, receiving, and waste. **Accounting** owns the official books, approved invoices, and Toast sales posted to the ledger. **Companion & Scheduling** (new, in Supabase) would own people, logins, roles, schedules and shifts, task and checklist completions, and agent logs. The **brain** holds approved definitions only, never live records. Companion's duplicate food write path would be removed so Inventory is the sole food writer.
- The agent **acts as the signed-in employee, never as admin**, and never holds an admin or service key. Company-owned accounts use the agent screen and get the full role kit for their position. Personal accounts (an owner's own Claude, ChatGPT, or Grok) reach company data only through the MCP server, as restricted agents: read-only, no writes, no wages, no sensitive items. Permissions are enforced again with row-level security in Postgres.
- Writes follow **propose, validate, post**. The agent drafts; it checks numbers against approved rules in the brain; strict Postgres posting functions reject anything that does not add up. Cards are presentational only and never write. Chat and voice never skip a confirmation. A write always needs a tap. Every write leaves an audit trail.
- A **RAG retrieval layer** is offered as a one-off add-on proposal, not accepted direction. It would extend the brain's existing chunks, embeddings, and MCP server so every agent can search approved Drive documents and selected app data, with permissions applied before search, and answers cited back to sources. Same Voyage embedding model already planned, with an optional reranker.
- The first agent designed end to end is the **Prep & Bulk agent** (working name, working draft). It formalizes work that already runs every day: Rudd's bulk kitchen supplying Bert's, using data and APIs already in Inventory. A read-only Inventory MCP server already exists on staging. Write tools that wrap the existing Inventory API still need to be built. No Inventory production writes before the post–January 3, 2027 cutover. The first-run pilot (proposed) starts as a read-only shadow, then moves to the agent drafting and a person approving.
- The **employee interface** deck focuses on the screens: sign-in, a Today home by role, a Prep & Bulk workflow card by card, the same task by voice, switching between tap and voice mid-task, daily notes, events and tasks, and a manager view. Phase 1 may run through the Claude app with the JMax connector and the same cards inline; the target is a JMax agent-screen PWA on jmax-ui. Inline cards in Claude's phone app still need a test before kitchen use.
- The **ownership** screens show the reporting and control side: all-stores pulse, live prime cost, recipe cost versus actual food cost, labor by hour (GM view and owner view), sales and menu mix, Toast server stats and coaching, asking an owner agent, alerts and digests, owner-only controls, and drill-down from a KPI to a single Toast check. Those screens are mockups. All figures in that deck are illustrative sample data, not real store results. Nightly Toast sales sync is already in production for all three stores; time punches, all-in labor, server stats, recipe-to-sales costing, same-day updates, and the owner screens themselves are still to build.
- Several decisions are still open, including approving the architecture, confirming Rudd's as the pilot, lobe approvals, tablet sign-in, model budget, the fate of the Companion repo, timing against January 3, 2027, RAG whether and how, Prep & Bulk operating rules, and ownership cost targets and access. The decks named those questions; they did not answer them.

## 1. Agent-first platform proposal

Source: [Agent-first platform proposal](https://jeffwelch0620-png.github.io/jmax-decks/agent-first.html) (16 slides). Author line: Jeff Welch, for Jay & Rudd. Status on later slides includes **Draft** and **Proposal**. This is the overall architecture, not a finished build plan with committed dates.

### Purpose

Show a far better way to reach the same goal as before: give every employee an assistant rather than a stack of inventory, task, schedule, and checklist screens. Set how the screen, the agent, the MCP gate, the brain, and the systems of record fit together, who owns which data, how writes and permissions work, what a Rudd's pilot would measure, what to build first, and what to retire.

### Key points

- **Where we are.** About 10 repos, built bottom-up, with real wins and real sprawl.
  - Wins: Inventory is live (`JayMax-Concepts-`, in production on Render, with Toast sales history and analytics). The brain connector is live (`jmax-knowledge`, running since November 25).
  - Sprawl: Companion never deployed (ops and scheduling, about 1,200 files). People/Compliance is idle (foundation untouched since November 4). jmax-ui is idle (shared UI library, untouched since November 1). Two superseded repos: Jay's scheduling prototype and the Rudd Operations snapshot (both October 1). About 75 stale AI-tool branches, times two, on Inventory and on Companion (the retire slide totals this as about 150 stale branches across those two repos). Companion and Inventory both write food data today.
- **The shift.** Then: a low-end employee app for inventory and tasking. Now: what AI can do changed the approach. Same goal, vastly better function. A sketched exchange in the deck: the employee says the prep count is done and they are short on slaw; the assistant logs the count, adds slaw to tomorrow's prep list, and asks the employee to confirm.
- **The employee screen.** One screen per employee: their day, plus a way to talk. A custom entry screen with chat, a voice button, and cards for lists, tasks, events, and schedule. Chat is the way in, not the whole screen. The agent pre-fills cards; the employee confirms. Voice suits the kitchen: wet hands, no typing. The title-slide mockup shows a sample Today layout with today's tasks, a pre-filled evening prep count to review and confirm, schedule, and events (for example a catering pickup and a delivery).
- **Identity.** Supabase Auth says who you are. Shared kitchen tablets unlock by PIN, tied to that identity. Inventory already uses staff PINs. An auth hook stamps role and store into the token, read from JMax role tables: `people`, `roles`, `store_assignments`, `tool_grants`. The MCP server lists only granted tools. Row-level security checks again in Postgres. Usage limits are counted server-side, not trusted to the client. The employee's token, always. No admin or service key in the agent's hands.
- **Role kits.** Templates per role, plus a thin per-person layer. Not 100 kits. Role template: prompt and toolkit shared by everyone in the role (examples given: line cook, prep, FOH manager). Plain files on the MCP server, for portability and to avoid vendor lock-in: `roles/line-cook.md`, `roles/prep.md`, `roles/foh-manager.md`, and `people/<person>.md` for the small per-person layer. Usage limits per person, per day, in a table.
- **Employee lobe.** What employees can know is approved, labeled, and versioned. The agent cites the version it used, so every answer traces back to an approved item.

### Architecture and flows

System map (four parts, one direction of travel):

```mermaid
flowchart LR
  A[Front: Employee screen<br/>chat, voice, and cards<br/>Employee confirms] --> B[Agent<br/>Claude API<br/>Haiku 5.5 default<br/>Sonnet for conflicts and judgment<br/>Validates, then posts]
  B --> C[Gatekeeper: MCP tool server<br/>Role toolkits<br/>Per-person md files<br/>Permissions<br/>Usage limits]
  C --> D[Knowledge: Brain<br/>Approved SOPs, policies,<br/>checklists, rules]
  C --> E[Record: Postgres in Supabase<br/>Transactions<br/>Companion and Scheduling data]
```

Who owns what data:

| System | Status in the deck | What lives there |
| --- | --- | --- |
| Inventory | Existing system | Food and stock; counts, prep; purchasing, receiving; waste |
| Accounting | Existing system | Official books; approved invoices; Toast sales posted to the ledger |
| Companion & Scheduling | New, in Supabase | People, logins, roles; schedules and shifts; task and checklist completions; agent logs |
| Brain | Knowledge | Approved definitions only; never live records |

Invoice flow:

```mermaid
flowchart LR
  A[Inventory receives<br/>Stock goes up] --> B[Invoice approved<br/>One source document] --> C[Accounting<br/>Posted as a journal entry]
```

How the agent writes (bad numbers bounce):

```mermaid
flowchart LR
  A[Propose<br/>Agent drafts the write from what<br/>the employee said or confirmed] --> B[Validate<br/>Checks the numbers against<br/>approved rules in the brain]
  B --> C[Post<br/>Strict Postgres posting functions<br/>reject anything that does not add up<br/>record_count, log_waste, receive_invoice]
```

Every write is an audit trail with: who (the employee), which agent, which conversation or thread, and the validation result.

Escalation ladder, labeled in the deck as **approved policy in the brain (example)**:

1. Unit mismatch: auto-fix.
2. Variance greater than 10%: ask the employee.
3. Beyond that: route to a manager.

The employee lobe, in four steps:

1. **Label.** Tagged in the brain. Audience: employee, manager, or owner, plus the roles it applies to. Validated items only.
2. **Expose.** Read-only view. Each item in two forms: approved readable text, plus structured jsonb (recipe yields, checklist steps, par tables).
3. **Pack.** Role packs, auto-built. Per-role markdown generated on approval. Never hand-edited.
4. **Use.** Role pack loads at shift start. The rest via tools, filtered by role (`get_sop`, `get_recipe`).

How a card works (cards never write; rebuilt on jmax-ui; presentational only):

```mermaid
flowchart LR
  A[Card shows data] --> B[Emits action] --> C[Agent validates] --> D[Posting function]
```

A card has a contract: name, data shown, fields, and the tool it feeds. Example action shape: `{ action: 'log_waste', items: [ ... ] }`. Two-way: tap through the card, or speak and the agent pops it up pre-filled.

### Eight pilot cards

| Card | Data home |
| --- | --- |
| Today's shift & assignments | Companion & Scheduling |
| Evening prep count | Inventory |
| Prep plan | Inventory |
| Assigned prep | Inventory |
| Closing duties | Companion & Scheduling |
| Closing confirmation | Companion & Scheduling |
| My week schedule | Companion & Scheduling |
| Shift checkout | Companion & Scheduling |

Inventory prep cards call existing functions: `saveCountEntry`, `submitCount`, `generatePrepList`, `releasePrepList`, `completeTask`. Companion & Scheduling close, confirmation, and checkout cards would use its posting functions.

### What the MCP server exposes

Status on this slide: **Draft** and **Proposal**. Tools grouped by domain. Wrap what exists (for example the Inventory API). Do not rebuild the backends.

| Domain | Tools |
| --- | --- |
| Identity / context | `whoami`, `my_shift`, `my_tasks` |
| Inventory | `start_count`, `save_count_entry`, `submit_count`, `get_prep_list`, `complete_prep_task`, `log_waste` |
| Companion & Scheduling | `get_schedule`, `complete_checklist_item`, `confirm_close`, `shift_checkout`, `request_swap` |
| Brain / lobe | `get_sop`, `get_recipe`, `get_checklist`, `search_lobe` |
| Escalation | `flag_issue`, `notify_manager` |

### The Rudd's pilot

Status: **Proposal**. One store, one workflow loop, measured.

The loop: daily prep list; evening prep count (par versus actual); closing duties; daily tasks and schedule per employee.

Success measures to propose:

1. Percent of shifts completed through the assistant
2. Count accuracy / variance versus baseline
3. Time to complete close
4. Escalations per shift
5. Haiku-to-Sonnet escalation rate
6. Cost per employee per day

Log every agent call: who, tool, tokens, cost, outcome.

### Build order

Status: **Proposal**. Top-down: foundations first, screens last.

0. **Foundations.** Identity (one person, one login), Companion & Scheduling schema, posting functions, audit log.
1. **MCP server.** Plus role kits and the employee lobe.
2. **Agent runtime.** Claude API, Haiku/Sonnet routing, logging.
3. **Employee screen.** Plus eight cards from Companion, on jmax-ui.
4. **Rudd's pilot.** Measure, tune.
5. **Roll out.** Bert's and Papa Leoni's (spelling as on this slide). More roles and cards.

Note in the deck: Inventory's existing deployment target was January 3, 2027.

### What exists versus what to build, and what to retire

Already live, as this deck states: Inventory in production on Render; brain connector live since November 25; Inventory already uses staff PINs; Inventory prep card functions named above already exist.

Still to build, in the order above: identity unification, Companion & Scheduling schema and posting functions, the MCP server with role kits and the employee lobe, the agent runtime, the employee screen and eight presentational cards, then the pilot.

What to retire, after the usual cautions:

- **Archive** `JMax---Scheduling-and-Prep-` and `Rudd-Operations-App-`, after confirming nothing unique remains.
- **Merge / close** the about 150 stale branches across Inventory and Companion.
- **Remove** Companion's duplicate food write path. Inventory is the sole food writer.
- **Fold or park** People/Compliance: fold into the role/lobe model, or park it.

### Open questions and decisions in this deck

The closing slide is titled **Decisions needed** ("Seven calls to make today"):

1. Approve the architecture and data ownership.
2. Confirm Rudd's as pilot, and its scope.
3. Who owns approvals in the lobe: Jeff, Jay, Rudd.
4. PIN versus other sign-in on shared tablets.
5. Haiku / Sonnet budget per month.
6. Fate of the Companion repo after cards are extracted.
7. Timeline versus January 3, 2027.

## 2. RAG retrieval layer proposal

Sources: [RAG retrieval layer proposal](https://jeffwelch0620-png.github.io/jmax-decks/rag-proposal.html) (11 slides) and the draft write-up `2026-11-30_rag-proposal.md`. Title in the deck: "JMax Brain, Searchable." Author line: Jeff Welch, for Jay & Rudd. Status: **proposal**, **draft proposal**, **not accepted direction**. The schema slide is also tagged **Sketch**. This would sit on plans already written (documents warehouse, front-end architecture, account consolidation), not replace them.

### Purpose

Propose one retrieval layer on the brain so every agent can find JMax files, documents, and context: search company data first, then answer, with links back to the source. It is a long step toward the solution Jay and Jeff discussed, using the same Voyage embedding model already planned, with a reranker that can be added on.

### Key points

- **What RAG is.** Retrieval-augmented generation: before an agent answers, it searches JMax data for the most relevant pieces and reads them first. Answers come from real recipes, contracts, counts, and decisions, then point back to those sources, instead of guessing from general knowledge or from whatever happened to be in that chat's memory.
- **Already partly built.** The brain today has a chunks table (`brain.chunks`: curated entries, split into pieces), embeddings (a meaning fingerprint per chunk), a backfill job that keeps embeddings filled in, and the brain MCP server that agents already use to reach the brain.
- **What this would add.** Index approved folders in the JMax-owned Google Shared Drive documents warehouse; selected app data (Inventory, Companion & Scheduling records such as counts, pars, and published schedules); one retrieval service behind the brain MCP, permission-filtered; and Voyage rerank, added on.
- **Ownership and the gate.** Knowledge lives in JMax-owned Supabase and Shared Drive. The only door in is the brain MCP retrieval service, with an RLS role filter on every request. Company-owned accounts get full permissions. Personal accounts reach this only as restricted MCP agents.
- **Guardrails already in the related plans.** The Shared Drive stays JMax-owned, with copy-only sorting and hash dedupe. `/_Inbox/<person>` is staging only; approved folders are what get indexed; `_Inbox` is skipped. The server mirror (Drive for desktop on Windows now, rclone later, in the write-up) is a one-way read copy, not a second source of truth. Cheap card checks still run first; flagged entries get compared to history. Off-limits early: personal files, payroll, and medical. Those are not indexed until Jeff decides. The warehouse plan already says not to index sensitive folders for the agent until that decision.

### Architecture and flows

Three sources, one index, one door:

```mermaid
flowchart LR
  subgraph Sources
    S1[Brain tables in Supabase<br/>curated entries including brain.chunks]
    S2[Drive warehouse<br/>JMax-owned Shared Drive<br/>approved folders only<br/>_Inbox skipped]
    S3[App data<br/>Inventory, Companion and Scheduling:<br/>counts, pars, schedules]
  end
  subgraph Index
    I1[1. Ingest: chunk and tag<br/>source, store, date, approved, role<br/>hash dedupe]
    I2[2. Embed: Voyage embeddings<br/>re-embed on change]
    I3[3. Index: Supabase hybrid<br/>pgvector for meaning<br/>keyword for names, SKUs, recipe codes]
  end
  I4[4. Retrieval service<br/>behind the brain MCP<br/>RLS role filter first, then rerank]
  subgraph Agents
    A1[Claude Code]
    A2[Grok Bot]
    A3[ChatGPT company Team seats, via MCP]
    A4[Store screens: phones and tablets<br/>on the agent-screen PWA]
  end
  S1 --> I1
  S2 --> I1
  S3 --> I1
  I1 --> I2 --> I3 --> I4
  I4 --> A1
  I4 --> A2
  I4 --> A3
  I4 --> A4
```

What happens on a question. Permissions are not an afterthought on the answer; they filter the index before search runs. Example questions in the sources: Rudd's mac sauce ratio, or the Sysco fuel surcharge terms.

```mermaid
flowchart TD
  Q[1. Ask: a person or an agent asks] --> F[2. Permission filter: RLS and the caller's role run first<br/>Off-limits chunks never enter the search]
  F --> S[3. Hybrid search: pgvector finds close meaning<br/>Keyword catches exact names and codes<br/>Results are merged]
  S --> R[4. Voyage rerank: puts the best few chunks first]
  R --> A[5. Answer plus links: the agent reads only those chunks<br/>Links to the Drive file by Drive ID, the brain entry, or the app record]
```

### Benefits versus drawbacks

Benefits:

- One source of truth. Claude Code, Grok Bot, ChatGPT, and store screens all read the same current company context, instead of each chat's memory.
- We own the data. It lives in JMax Supabase and Drive. Personal accounts reach it only through the MCP server, as restricted agents.
- Documents findable by meaning, not just folder and filename (for example fuel surcharge terms in a Sysco contract).
- Grounded card checks. Unusual entries can be compared to real history, such as last month's counts, pars, and yields.
- Less re-explaining. Recipes, contracts, and decisions are retrieved instead of pasted into each new chat.

Drawbacks:

- Stale or duplicate chunks give wrong answers if the warehouse is messy or the sync lags. Approved tags, inbox staging, and hash dedupe are the defense, and they have to be kept honest.
- Permissions can leak if metadata or `acl_role` is wrong. Payroll and HR need an exclude-or-lock decision before any indexing.
- Ingestion is ongoing work: new files, moves, deletes, and re-embeds when a document changes.
- Scanned PDFs and photos need OCR. A poor scan becomes a poor answer. (The warehouse plan already contemplates extracted text with OCR and generated photo descriptions.)
- An evaluation set of real questions with known good sources is needed, or there is no way to tell if retrieval is actually helping.
- Each question adds search and rerank time before the model answers, which matters on store tablets.
- Vendor dependency on Voyage for embeddings and rerank. A model or price change would mean a re-embed.
- Cost is small at JMax size, but not zero, and it grows with corpus and query volume.

### Proposed schema

Status: **Sketch** and **Proposal**. Not a migration. The retrieval service would query `brain.chunks` and `docs.chunks` together, then apply one RLS policy. Green fields in the deck control access: `approved` keeps `_Inbox` out; `acl_role` sets who sees it.

`docs.documents` (**New**): one row per Drive file or app record. Files referenced by Drive ID, not a copied path or a stored blob. Store: Bert's, Rudd's, Papa Leone's, or group. Fields:

| Field | Role |
| --- | --- |
| source | Where it came from |
| source_ref | Drive ID, table plus row, or brain item id |
| title | Title |
| path | Path |
| store | Bert's, Rudd's, Papa Leone's, or group |
| doc_date | Document date |
| approved | Approved leaves `_Inbox` |
| acl_role | Who may see it |
| content_hash | Matches the warehouse dedupe plan |
| mime | MIME type |
| updated_at | Last update |

`docs.chunks` (**New**): `document_id`, `chunk_index`, `text`, `embedding` vector, keyword index, `token_count`, metadata (source, store, date, approved), `acl_role`. `acl_role` is copied from the document so RLS can run on chunks without a join.

`brain.chunks` (**Exists**): already has embeddings and a backfill job. Leave it in place. Do not copy brain entries into `docs.chunks`. Phase 0 improves retrieval on this table first.

### Phased rollout

Status: **Proposal**. Suggested order only; no dates committed. Quality gates the expansion, not a calendar.

| Phase | Name | What happens |
| --- | --- | --- |
| 0 | Extend brain retrieval | Tighten hybrid search on the chunks already held. Serve role-filtered results with source citations behind the existing brain MCP. No Drive sync yet. Proves the query path on curated content already trusted. |
| 1 | Drive index pilot | One approved folder, such as menus or contracts. Sync from the Shared Drive or its one-way server mirror, never from `_Inbox`. Chunk, embed, store in `docs.documents` and `docs.chunks`, and serve through the same retrieval service. Measure answers against a small gold set of real questions. |
| 2 | App data | Selected Inventory and Companion & Scheduling records (pars, recent counts, published schedules, yields), still behind RLS. This is what would ground flagged card entries against history. |
| 3 | Evaluate and tune | Expand the eval set; tune chunk size, hybrid weights, and rerank; fix permission gaps; only then discuss a broader Drive rollout. |

### Rough cost

The APIs are cheap. The work is the real cost. Incremental vendor cost at JMax scale is likely $0 a month while Voyage's free token allotment lasts, then a few dollars a month, on top of the existing Supabase project. The larger cost is engineering and ongoing ingestion, not the APIs. Figures checked November 30, 2026. The page-count example is an illustration, not a count of JMax files.

| Item | Rate (as checked Nov 30, 2026) | Notes |
| --- | --- | --- |
| Voyage embeddings | $0.06 per million tokens | `voyage-4`, after 200 million free tokens per account. Source: Voyage pricing docs. |
| Voyage rerank | $0.05 per million tokens | `rerank-3`, after 200 million free. Voyage estimates about $0.0025 per request, assuming 100 documents and 500 tokens each. |
| Voyage Batch API | 33% off list | Free tokens do not apply. Use the standard API for the pilot so the free allotment counts. |
| Supabase pgvector | No separate fee | Pro includes 8 GB disk per project, then $0.125 per GB-month. Vectors at this scale are likely well within the included disk. Incremental storage is to be estimated once chunk volume is known. |

Worked illustration: 10,000 pages at about 800 tokens each is about 8 million tokens, inside the 200 million free allotment. After that, the same job would be about $0.48. A few thousand rerank questions a month would be cents to a few dollars after the free allotment.

Not yet estimated: engineering and ongoing ingestion, company compute, OCR for scans, and keeping the warehouse clean.

### Open questions in this deck

Eight questions to settle:

1. Which approved Drive folder is the Phase 1 pilot (menus, contracts, or something else)? `_Inbox` is not a candidate. Jay, Rudd, Jeff.
2. Which Voyage model to start with: lite, `voyage-4`, or large? `voyage-4` is the mid-price default. Jeff, Rudd.
3. Who owns the Voyage account and API key? It should be company-owned, not a personal login. Jay, Rudd.
4. Payroll and HR: exclude entirely, or index and lock by role? Decide before any of those folders are touched. Jay, Jeff.
5. Who writes and judges a small eval set of real questions with known good sources? Jeff, Jay, Rudd.
6. What is good enough OCR for scanned PDFs and invoices? Rudd, Jeff.
7. What is the wait-time (latency) budget on store tablets and phones? Jeff.
8. How narrow is retrieval for personal-account agents? Same chunks as a company seat, or a tighter set, still only through the MCP server with restricted permissions? Jeff.

## 3. Prep & Bulk agent (first agent design)

Sources: [Prep & Bulk agent deck](https://jeffwelch0620-png.github.io/jmax-decks/prep-bulk-agent.html) (13 slides) and the working-draft Page source for "First JMax agent: the Prep & Bulk agent." Author line: Jeff Welch, for Jay & Rudd, November 30, 2026. Status: **Working draft**. Items marked **proposed** are not decided. RAG is marked **proposed, not accepted**. Some day-in-the-life times are tagged **Times proposed**. The first-run pilot slide is tagged **Proposed**.

### Purpose

Design the first JMax agent end to end: MCP servers, the agent, and employees. Show tools, skills, reporting, a day's work, guardrails, what already exists versus what to build, and a first-run pilot. This is the MCP-to-agent-to-employee connection, using work that already runs every day rather than inventing a new job.

### Key points

Why this agent first:

- Today it is a manual Claude Code routine: Count → Need → Sheet → Make → Manifest.
- Daily value is clear: Bert's and Rudd's get a prep sheet and a costed manifest every run day.
- Data already exists in Inventory: counts, pars, bulk runs, transfers, prep lists, and Toast sales.
- The backend is built: count, generate, release, and complete are live Inventory API calls.
- A read-only Inventory MCP server already exists on staging (9 tools).
- Jeff's staged walkthrough already says which steps an agent can take and which stay human.
- It matches the Rudd's pilot in the agent-first proposal (the prep loop posts to Inventory).

Identity of the agent (working draft):

| Field | Value |
| --- | --- |
| Agent | Prep & Bulk agent (working name) |
| Home kitchen | Rudd's (bulk kitchen), serving Bert's |
| Data home | Inventory: food and stock (sole food writer) |
| Model | Haiku 5.5 default, Sonnet for judgment calls |
| Acts as | The signed-in employee, never a service key |
| Status | Working draft |

### Connection map

People → agent → role kit → MCP servers. Requests flow left to right; answers, cards, alerts, and digests flow back to the same people. Dashed lines in the deck are proposed.

```mermaid
flowchart LR
  subgraph Employees
    E1[Owners / Ops Lead<br/>OWN, OPS: Jeff, Jay, Rudd]
    E2[General Manager<br/>GM, each store]
    E3[Kitchen / Bulk Prep Mgr<br/>KM, BPM, SL-BOH]
    E4[Prep and line cooks<br/>BPC, LC-PRP, LC-*]
    E5[FOH<br/>no prep tools<br/>short-item heads-up, proposed]
  end
  S[Agent screen<br/>Cards plus chat/voice<br/>PWA on jmax-ui<br/>employee's token]
  A[Prep and Bulk agent<br/>Validates, drafts, posts as the employee]
  K[MCP role kit<br/>Lists only the tools the person is granted]
  subgraph MCP
    M1[Inventory MCP<br/>read: exists<br/>write: to build<br/>Read side on staging today]
    M2[Brain MCP<br/>exists<br/>Recipes, rules, SOPs, approved only]
    M3[Companion and Scheduling MCP<br/>to build<br/>Shifts, tasks, agent logs]
    M4[Retrieval RAG<br/>proposed, not accepted]
  end
  D[Supabase plus RLS<br/>Writes land through posting functions]
  E1 --> S
  E2 --> S
  E3 --> S
  E4 --> S
  E5 --> S
  S --> A --> K
  K --> M1 --> D
  K --> M2 --> D
  K --> M3 --> D
  K --> M4
```

### Where permissions are enforced

Six layers. No single point of trust. Each layer stops something different.

| Layer | Where | What it stops |
| --- | --- | --- |
| 1. Sign-in | Supabase Auth on phones; store tablet PIN | Unknown people; tells company accounts from personal ones |
| 2. Role kit | MCP server | A cook's agent never sees `release_prep_list` or `set_pars` |
| 3. Agent acts as you | Agent runtime | No service key, so the agent can never do more than the employee |
| 4. Posting function | Inventory API and Postgres functions | Position checks from `positions.py`, revision checks, `confirmed: true` |
| 5. Row-level security | Postgres | Rows outside the person's store or role, even if a layer above slips |
| 6. Audit log | Companion & Scheduling agent logs | Untraceable writes: who, which agent, which chat, validation result |

Company versus personal accounts:

| Account | Example | Connects through | Can do |
| --- | --- | --- | --- |
| Company-owned login | Store tablet PIN, company email | Agent screen, then MCP | The full role kit for their position |
| Personal account | An owner's personal Claude, ChatGPT, or Grok | MCP only, as a restricted agent | Read-only, like the Auditor; no writes, no wages, no sensitive items |
| Read-only service login | Auditor (`AUD`), daily ops check | Tier 1 Inventory MCP | GET only; secrets and wages stripped; staging only today |

### One run, start to finish

Count → prep → manifest → receipt.

```mermaid
sequenceDiagram
  participant Closer as Closer (Bert's or Rudd's)
  participant Agent as Prep and Bulk agent
  participant Inv as Inventory posting functions
  participant BPM as Bulk Prep Mgr (Rudd's)
  participant Cook as Prep cook
  participant KM as Bert's KM
  Closer->>Agent: Evening prep count card
  Agent->>Agent: Check vs par and history
  Agent->>Inv: submit_count (closer's token)
  Agent->>BPM: Draft sheet: target minus on hand minus incoming
  BPM-->>Agent: Release (confirmed)
  Agent->>Inv: release_prep_list
  Agent->>Cook: Assigned prep cards plus recipe version
  Cook-->>Agent: Actual yield, reason if off
  Agent->>Inv: complete_prep_task (stock deducted)
  Agent->>BPM: Costed manifest draft
  Note over BPM: Human step: BPM checks the run, signs off sent vs held, sends the delivery
  KM-->>Agent: Accept what arrived
  Agent->>Inv: bulk_accept; shortfall to Still owed
```

Who triggers what:

| Trigger | From | Agent does | Data | Human approves |
| --- | --- | --- | --- | --- |
| Closing prep count | Closer (BPC, LC, SL-BOH) | Checks each line vs par and history; asks a reason on outliers | Count session in Inventory | KM, BPM, or SL-BOH accepts |
| Toast sales land | Daily sync (system) | Scales the forecast to Toast's projection | Toast sales, pars, menu portions | None (read only) |
| "Build the next run" | BPM or KM | Need math, draft prep sheet | Count, pars, incoming, bulk requests | BPM or KM releases |
| Bert's bulk request | Bert's KM or GM | Adds a Requested column to Rudd's run | `bulk_requests` | Rudd's BPM fulfills |
| Prep line done | Assigned cook | Records yield; asks why if it differs from plan | `completeTask` (deducts stock) | The cook confirms |
| "Issue" | BPM | Costed manifest with charge-backs | `bulk_events`, cost basis | BPM sends; Bert's accepts |
| A question (for example mac sauce ratio) | Anyone | Answers from the approved version and cites it | Brain `get`, `search` | None |
| Shortage or waste | Any kitchen staff | Logs it, tells the KM | `staff_shortage_reports`, `waste_movements` | KM reviews (**proposed**) |

### Tools

The deck describes 24 tools on four servers. Most wrap what exists. Write tools wrap the Inventory API that already exists; nothing new writes food data. Role codes come from `positions.py`; where a tool-to-role mapping is new, it is **proposed**. Status values below are **Exists**, **To build**, or **Proposed**, as in the Page source.

**Inventory MCP, Tier 1 (Exists, Read)** — read side on staging today, Auditor (`AUD`) login unless noted:

| Tool | Data | Who can use it |
| --- | --- | --- |
| `list_stores` | The login's own `app_users` record: stores, role, position | Auditor (`AUD`, read-only) |
| `prep_planning` | Daily, Bulk, and Salad Bar pars and schedules | Auditor |
| `count_setup` | Nightly count setup: items, scope, layout | Auditor |
| `acceptance_queue` | Staff work waiting for a manager, by day | Auditor |
| `order_calendar` | Count and order deadlines, supplier status, what's on order | Auditor |
| `analytics`, `analytics_summary` | Prep, waste, acceptance, transfers, on-time (daily, bulk, salad tracks) | `see_analytics`: OWN, OPS, GM, AUD |
| `items`, `operating_summary` | Item catalog; store operating summary | Auditor |

**Brain MCP (Exists):** `search`, `get`, `areas`, `in_flight` (Read) on `brain.items`, `brain.chunks`, `brain.approved_rules` — today: owners; employees only through the lobe filter (to build). `save` is Write (drafts only) to `brain.items` as a draft, never validated from here — the agent drafts; Jeff, Jay, or Rudd approve.

**Inventory MCP, write (To build)**, wrapping the existing API:

| Tool | R/W | Data | Who can use it |
| --- | --- | --- | --- |
| `start_count`, `save_count_entry`, `submit_count` | Write | Wraps `/api/prepcount/{rid}/session/...`; `prep_inventory.staff_sheets`, `staff_submissions` | Closer with the count grant; KM, BPM, or SL-BOH accepts (`accept_staff_work`) |
| `get_prep_list` | Read | Wraps `/api/preplists/{rid}`; `prep_inventory.day_lists`, `day_tasks` | Staff see own lines; KM, BPM see all |
| `generate_prep_list`, `release_prep_list` | Write | Wraps `/preplists/{rid}/generate` and `/release`; `planning_versions`, `day_list_versions` | KM, BPM (`edit_staff_work`); release needs `confirmed: true` |
| `complete_prep_task` | Write | Wraps `completeTask`: deducts stock, can write a cost log; `prep_inventory.batch_events` | The assigned employee only |
| `bulk_request`, `bulk_accept` | Write | `prep_inventory.bulk_requests`, `bulk_request_lines` | `bulk_request`: OWN, OPS, GM, KM (receiving store) |
| `bulk_signoff` | Write | `prep_inventory.bulk_events`, `bulk_event_lines` (sent vs held) | `bulk_fulfill`: OWN, OPS, BPM |
| `bulk_quick_count` | Write | `prep_inventory.bulk_quick_counts`, `bulk_quick_count_lines` | **Proposed:** KM or closer |
| `store_transfer` | Write | `actual_inventory.store_transfers`, `store_transfer_events`; priced at sender's latest cost | Sender sends; receiver confirms |
| `report_shortage`, `log_waste` | Write | `prep_inventory.staff_shortage_reports`; `waste_movements`, `container_waste_links` | Any kitchen staff; KM reviews (**proposed**) |
| `forecast_need`, `build_manifest` | Compute; file out | Today's local scripts `toast_scaled_usage.py`, `age_check.py`, `make_manifest.py` | BPM, OPS |
| `toast_sales`, `menu_portions` | Read (Tier 1 add, To build) | Toast sales already synced in Inventory Supabase (today's `/toast-db`); `prep_inventory.menu_portions` | Read-only; portions set by OWN, OPS (`set_portions`) |

**Companion & Scheduling MCP (To build, Read):** `my_shift`, `get_schedule` — `cs` schema shifts and tasks (schema not built yet); every employee, own shifts.

**Escalation (To build, Write):** `flag_issue`, `notify_manager` — agent logs and notifications in Companion & Scheduling; every role.

**Proposed:** `create_order_draft` (Write, draft only) on `/api/orders/{rid}` create; submit and approve stay human; `create_orders`: OWN, OPS, GM, KM, FOHM. `retrieve` (Read) on the RAG retrieval service: `docs.chunks` plus `brain.chunks`, filtered by `acl_role` under RLS; who can use it is by role. RAG remains **not accepted**.

### Skills

Ten playbooks, each tied to a rule. Several underlying rules are still drafts.

| Skill (playbook) | What it does | Uses | Rule behind it |
| --- | --- | --- | --- |
| Morning prep brief | Today's sheet, check-first items, day-3 and day-7 batch alerts, Toast projection | `prep_planning`, `toast_sales`, age check | Shelf-life rule: **draft** |
| Need math and prep sheet | need = max(0, target − on hand − incoming), rounded up to whole batches; scaled to Toast | Count, pars, `bulk_run_target`, `menu_portions`, `forecast_need` | Toast-scaled forecast: **draft** |
| Count check | Cheap checks first; flags outliers vs history or par, odd units; asks for a reason | Count tools, `analytics`, escalation ladder | Ladder: **example, not policy** |
| Production log | "Add, hold" while making; full review before "issue" | `complete_prep_task`, `bulk_signoff` | Lesson from the live pilot |
| Manifest and charge-backs | Costed manifest, held-at-Rudd's section, charge-backs, transfer at sender's latest cost | `build_manifest`, `store_transfer`, cost basis | Costing: **context only** |
| Receipt and still owed | Bert's accepts no more than was sent; shortfall goes to Still owed | `bulk_accept` | Built on staging (bulk supply) |
| Recipe and SOP answers | Answers only from approved versions and cites the version | Brain `get`, `search`; `retrieve` later | Pizza sauce approved; most recipes draft |
| Order draft | Needs by vendor and account from order guides and raw inventory | `order_calendar`, `items`, `create_order_draft` | A person enters and submits |
| Menu-change watch | Spots new Toast item names the prep rules don't map | `toast_sales`, `menu_portions` | Lesson from Bert's 11/28 menu |
| Brain write-back | Saves run notes and lessons as drafts | Brain `save` | Owners approve |

### A day in the life

A bulk run day, 6 AM to 11 PM. The 8–11 AM window and the 11 AM open come from the **draft** Rudd's bulk prep window rule; other times are **proposed**. Modes: Automatic, Needs approval, On request, Escalates.

| When | What the agent does | Mode | Who sees it |
| --- | --- | --- | --- |
| Early morning | Pulls yesterday's Toast sales; flags day-3 checks and day-7 hard dates | Automatic | BPM, KM |
| Before 8 AM | Drafts the prep sheet from last night's count and Toast projection | Needs approval | BPM releases |
| 8–11 AM | Sends Assigned prep cards; answers recipe questions with the version | On request | Prep cooks, KM |
| As lines finish | Records yield; asks why if off by more than one batch | Automatic | The cook |
| After 11 AM | Reminds line cooks of prep they still hold (per the draft rule) | Automatic | Line cooks, KM |
| After the run | Builds the costed manifest and charge-backs | Needs approval | BPM sends |
| After delivery | Tracks Bert's acceptance; unconfirmed receipt becomes an alert | Escalates | Bert's KM, BPM |
| At close | Opens Evening prep count cards; validates each line | Automatic | Closers; KM accepts |
| Night | Drafts the next-run need list; sends the nightly digest | Automatic | Jeff (OPS) |

The deck's day view places those events roughly as: Toast pull, batch-age check, and morning brief; sheet draft then BPM release; bulk prep window; leftover-prep hold and add/hold log; manifest draft then BPM send; Bert's receipt and Still owed; evening prep counts at both stores; next-run need list and nightly digest. A "Stores open" mark is at 11 AM.

Weekly and periodic jobs:

| When | Job | Who approves |
| --- | --- | --- |
| Sunday, by 3 PM | Order draft for Monday's truck from order guides and raw inventory | A person enters and submits (`create_orders`, `approve_orders`) |
| Sun, Wed, Thu 8 AM | Supplier price refresh (**draft** schedule); flags price changes | Cost basis changes need an owner's OK |
| Weekly (**proposed**) | Plan vs actual and measured yields vs the cost basis | Owners decide on cost basis changes |
| Weekly (**proposed**) | Par suggestions through the existing par advisor | OWN or OPS apply (`set_pars`) |
| After any Toast menu change | Unmapped item watch | OPS maps new items |
| Monthly (**proposed**) | Charge-back summary between Bert's and Rudd's for Accounting | Accounting posts; the agent posts nothing there |

### Reporting

Eight reports. One audit trail.

| Report | To | When | Channel | What's in it |
| --- | --- | --- | --- | --- |
| Morning prep brief | BPM, each store's KM | Before the bulk window | Card | Sheet, check-first items, batch-age alerts, Toast projection |
| Assigned prep | Each prep cook | At release | Card | Lines, planned quantity, recipe with version |
| Variance prompt | The employee | At entry | Card or chat | The outlier, history or par, a reason prompt |
| Escalation | KM or BPM, then GM or OPS | Per the ladder | Alert | What, who, the value, the reason given |
| Manifest | BPM, Bert's KM, owners copied | After each run | Card + PDF | Costed lines, charge-backs, held at Rudd's, sign-offs |
| Nightly prep digest | Jeff (OPS); owners optional | Night | Digest | Plan vs made, carried items, waste reported, open flags |
| Daily ops check, prep part | Jeff | Each morning (existing plan) | Digest | Toast freshness, overdue counts and orders, unaccepted reports |
| Weekly prep review | Jay, Rudd, Jeff | Weekly (**proposed**) | Digest | Yields, variance, cost basis proposals, the metrics below |

Metrics it tracks: share of prep shifts done through the agent; count accuracy and variance versus baseline; lines off by more than one batch with no reason; runs in a row with no math or cost fixes; Bert's receipts confirmed; escalations per shift; Haiku-to-Sonnet rate; cost per employee per day.

Audit log on every call: who (the signed-in person) and which agent; which conversation and which card; tool, request id, and expected revision; validation result, any flag, and the reason given; tokens, cost, and outcome; stored with Companion & Scheduling agent logs.

### Guardrails and approvals

The agent drafts. People decide.

| The agent never does this alone | Who decides | Grounded in |
| --- | --- | --- |
| Set or change pars | OWN, OPS | `set_pars` in `positions.py` |
| Prep above or below par for a day | GM, OPS, OWN (bulk: OPS, OWN) | `par_exception`, `bulk_par_exception` |
| Release a prep plan | KM or BPM, with `confirmed: true` | Prep plan card contract |
| Sign off what bulk sent or held | BPM, OPS, OWN | `bulk_fulfill` |
| Accept a delivery at Bert's | Bert's KM or GM | `bulk_request`; only the receiver accepts |
| Submit or approve a supplier order | `create_orders`, `approve_orders` roles | `positions.py` |
| Change cost basis or yields | An owner's OK | Daily bulk prep pilot |
| Record waste | Only when someone reports it | Shelf-life rule: nothing is assumed thrown out |
| Mark someone's prep complete | The assigned employee | Assigned prep card contract |
| Approve a rule, SOP, or recipe | Jeff, Jay, or Rudd | Brain `approve` (not in the agent's kit) |
| See wages or sensitive items | Never | Auditor strips wage and secret fields |

Escalation ladder (**example, to approve as policy**):

1. Unit mismatch: auto-fix and show the change.
2. Variance over 10%: ask the employee for a reason.
3. Beyond that, or no reason: route to KM or BPM; GM or OPS if still open (**proposed**).

Hard lines:

- Chat and voice never skip a confirmation.
- Never writes Companion `food_workflows`: Inventory is the only food writer.
- Never uses a service key.
- Personal accounts stay read-only.
- No Inventory production writes before the post–January 3, 2027 cutover.

### What exists versus what to build

The backend is there. The agent layer is not. The deck groups six existing pieces and six to-build pieces, plus local scripts and RAG as separate rows.

| Piece | State | Note |
| --- | --- | --- |
| Inventory prep API: count, generate, release, complete | Exists | Live in Inventory; the agent wraps it |
| Bulk supply, transfers, quick counts, shortages | Exists | Built on staging |
| Positions and permissions (KM, BPM, BPC and more) | Exists | `positions.py` |
| Read-only Inventory MCP, 9 tools | Exists | Staging only, Auditor login |
| Brain MCP | Exists | Hourly sign-in drop; fix waiting on merge and deploy |
| Toast sales in Inventory Supabase | Exists | Verified against exports 11/29 |
| Prep math and manifest scripts | Local scripts | Move into tools: `toast_scaled_usage.py`, `age_check.py`, `make_manifest.py` |
| Inventory write tools on MCP | To build | Wrap the existing API |
| Supabase Auth identity and `tool_grants` | To build | Inventory uses PINs and `app_users`; Auth move is after Deployment |
| Structured closing counts (not photos) | To build | Walkthrough stage 2 |
| Companion & Scheduling MCP and agent logs | To build | `cs` schema |
| Agent runtime, routing and logging | To build | Phase 2 of the build order |
| Employee lobe and structured recipes | To build | `audience` field and `jsonb` on brain items |
| Retrieval (RAG) | Proposed | Not accepted direction |

### First-run pilot

Status: **Proposed**. Rudd's bulk kitchen, Bert's receiving. Stages 1 to 4 follow Jeff's staged walkthrough plan. No Inventory production writes before the post–January 3, 2027 cutover.

1. **Lock the inputs.** One count sheet with a date-made column, one official schedule, one order cutoff.
2. **Shadow, read-only.** The agent reads through the Tier 1 MCP and the brain and drafts the sheet and manifest; Jeff runs the day as now and compares.
3. **Plan vs actual.** A reason for every gap; no line off by more than one batch without one.
4. **Approve-only.** The agent drafts; Jeff or the BPM only approves. Pass: 3 runs in a row with no math or cost fixes and Bert's confirming receipt.
5. **Cards for cooks.** Assigned prep and Evening prep count go live once write tools and sign-in are ready.

People for the pilot: Jeff (OPS, running bulk today), one bulk prep cook, Rudd's KM, and Bert's KM or closer.

### Open questions in this deck

Ten questions for Jay and Rudd:

1. Official bulk schedule: the draft rule says Mon, Wed, Fri 8–11 AM; runs actually happened Mon, Tue, Wed, Fri. (Schedule)
2. Who holds Bulk Prep Manager and releases runs and sends manifests: Jeff for now, or someone else? (Roles)
3. Adopt Bert's receipt confirmation on every manifest? (Receiving)
4. Who does the closing count at each store, and on what device (tablet PIN or phone)? (Counts)
5. Approve the Toast-scaled forecast and the shelf-life rule, both still drafts? (Rules)
6. Health department: does Rudd's need commissary approval to prep for Bert's? (Compliance)
7. Buttermilk ownership split and charge-back sources for onion, peppers, and pork butt. (Costing)
8. Write tools: wait for the January 3, 2027 cutover and the Auth move, or run read-only shadow now? (Timing)
9. Adopt the escalation ladder (10% variance) as approved policy? (Policy)
10. Monthly model budget for the agent. (Budget)

## 4. Employee interface (screens and mockups)

Source: [Employee interface deck](https://jeffwelch0620-png.github.io/jmax-decks/employee-interface.html) (18 slides). Author line: Jeff Welch, for Jay & Rudd, November 30, 2026. Status: **Working draft**. Several screen slides are **Mockup · sample data**. Push-to-talk, kitchen mode, the shared card-state vocabulary, and phase 1 in Claude are marked **proposed** where noted. Mockups use placeholder people, times, and quantities; those are not repeated here.

### Purpose

Show what employee screens will be able to do: entry (sign-in and Today by role), a Prep & Bulk workflow card by card, the same task as a chat and voice alternative, daily notes, events and tasks, and a manager view. Also show the engineering under the screen, with more weight on the interface and the ease of use between voice and cards. The agent is planned to run on Claude behind a JMax screen, which would not change how the cards look. Phase 1 may use the Claude app with the JMax connector so the same cards appear inline in chat.

### Key points and design principles

Four rules for every screen:

1. **One screen.** Your day plus a way to talk. Chat is the way in, not the whole screen. No stack of apps.
2. **Voice or tap.** Talk or tap; both land on the same card. Voice suits wet hands. A write always needs a tap.
3. **Same cards everywhere.** One card contract renders on the phone, the tablet, in chat, and in Claude in phase 1.
4. **Role-aware.** The screen and the tools follow your role and store. A cook's agent never sees `release_prep_list`. Roles illustrated: line cook, kitchen manager, GM, owner.

Hard line from the proposal: chat and voice never skip a confirmation. The agent pre-fills; the person confirms.

What stays the same on Today: header, Today cards, and the Ask JMAX bar with the mic. Store colour comes from jmax-ui. What changes by role: which cards appear, and which tools the agent can call. Missing or stale data stays visible: never a false "All clear."

### Entry screens

**Sign in once. The account sets the kit.**

- **Phone, company account.** Supabase Auth: SMS or email code, or a magic link. The role comes with the login (the mockup shows a prep cook at Rudd's staying signed in on their own phone).
- **Shared store tablet.** Tap your name, then a 4–6 digit PIN. A short token (5–15 minutes) ends on Done or when idle.
- **Personal account.** Restricted agent, read-only, per the rule in the Prep & Bulk deck: an owner's own Claude, ChatGPT, or Grok, over MCP only. No writes, no wages, no sensitive items. The mockup shows a release request refused from a personal account, with a draft offered to read and an instruction to use the JMax screen with a work account to release it. Allowed: read prep sheet and SOPs. Not allowed: submit or release.

**The same Today screen, by role.**

- **Line cook:** own shift, assigned prep, duties. The mockup home shows the current shift window, assigned prep lines with planned quantities, an upcoming event, and the Ask JMAX bar.
- **Kitchen manager:** counts, prep plan, release, flags. The mockup home shows evening count progress including missing lines, a prep plan draft to review, a waiting flag, and close duties still to verify.
- **GM / owner:** one store, or every store. The mockup owner home shows per-store status (including "No data yet" rather than a false all-clear), bulk prep (manifest sent, receiving store to accept, shortfall to Still owed), and the nightly prep digest.

### Workflow: a Prep & Bulk run, card by card

Same pattern at each step: the agent drafts and checks; a person taps to post; the card shows what happens next and to whom.

**Step 1. Evening prep count** (Inventory: `saveCountEntry`, `submitCount`). Card states:

| State | What it means |
| --- | --- |
| Pre-filled | The agent drafts from what you said or last night's pattern. Nothing is saved to Inventory yet. |
| Flagged | A number looks off (versus history or par, odd unit, big variance). It asks for a reason. Normal lines pass. Reason chips in the mockup include typo, extra batch, and other. |
| Reviewed | You confirm the reviewed count with one tap: `confirmed: true`. |
| Posted | Inventory records it under your name: `submit_count` with the closer's token. |

The card shows lines with par, a stepper or keypad for quantity, and a submit control. Flagged lines must collect a reason before submit.

**Step 2. Prep list, then release** (Inventory: `generatePrepList`, `updatePrepList`; release is `releasePrepList`, KM or BPM only).

- **Draft.** The agent drafts the sheet from the submitted count, using need = target − on hand − incoming, rounded up to whole batches. The card lists item, target, on hand, incoming, make quantity, and assignment. Blockers show on the card (for example a missing count, or a line still unassigned).
- **Released.** Needs a person's tap and `confirmed: true`. A cook's screen never shows this button. The confirm copy says each cook gets their Assigned prep card when you release. A "Back to draft" path is shown.

**Step 3. Make it, then the manifest.**

- **Assigned prep** (only the assigned cook, `completeTask`). Plan versus made, with the approved recipe version (yield and shelf life). If made is short of plan, the card asks why. Then "Mark done."
- **Manifest** (BPM sends; Bert's KM accepts). Costed at the sender's latest cost (the mockup hides dollar amounts). A "Held at Rudd's" section. Bert's accepts what arrived; any shortfall goes to Still owed. Then "Sign off & send."

**One state vocabulary on every card** (**proposed**): Pre-filled, Draft, Flagged, Reviewed, Posted, Released, Sent, Accepted.

### Chat and voice, and switching mid-task

Same task, by voice. The reply carries the same card.

Voice path:

1. Hold the mic and talk. Let go to send.
2. See what it heard. The transcript shows first; fix it by voice or by tap.
3. The agent fills the same card the tap path uses, and runs the same checks.
4. You tap Submit. Voice can fill a card; only a tap posts it.
5. Optional read-back for hands-busy moments.

A second mockup shows a recipe question answered from the approved version, with a recipe card (ingredients, steps, yield, shelf life) and a cite of the version, plus an optional "Read aloud."

Tap versus voice: both end at the same posting function (for a count, `submit_count`), the same validation, and the same audit row. The log notes whether it came from chat, voice, or a card.

- Tap is best for: a loud line; exact numbers; a quiet review before Submit; managers at the tablet.
- Voice is best for: wet or gloved hands; walking the walk-in; quick questions (for example a mac sauce ratio); reading a list back.

Switch mid-task. The deck's example of one count, both ways: some lines are tapped on the card; with hands full, remaining lines are spoken; a flag opens and a reason chip is tapped; Submit is tapped; nothing is lost in the switch.

Ease-of-use controls:

- **Push-to-talk** (**proposed**). Hold the mic, talk, let go. No always-on listening in a loud kitchen.
- **Confirm by tap.** Voice can fill and fix a card. Every write needs a tap; chat never skips a confirmation.
- **Kitchen mode** (**proposed**). One line at a time, big type, optional read-back. The same card, just larger. A mockup shows a next-line prompt with par and a large stepper.
- **Large targets.** jmax-ui sizes: 52 px phone action, 48 px phone stepper, 44 px minimum touch target.

### Daily notes, events, and tasks

Your day: shift, tasks, notes, events.

- **Today's shift and assignments (card 1).** Read-only: the shift, up to three open duties, the next shifts, station guides. It opens the other cards. The Today feed mockup also shows an overnight handoff note (a signed note from a coworker), a duties checklist, an announcement (for example which recipe version is in use), and an event such as a catering pickup. Notes and handoffs come from Companion's Overnight handoff and inbox. Voice can narrate the Today card ("What's my day?").
- **My week schedule (card 7).** Read-only; draft shifts are marked. Swaps and time off stay out of the pilot. The mockup week view shows shifts and offs, a scheduled-hours total, and a note that Toast stays the time clock. A "How was your shift?" prompt (Later / Good / Okay / Rough) appears on that card in the mockup.

### Manager reporting

A kitchen manager on a store tablet sees the same cards on a wider grid. "Tonight at a glance" summarizes counts in (and any missing), prep done (and any still held), flags open (including any with no reason), closes ready to verify, and a "Needs you" list of flagged or blocked items, plus entry points to the morning prep brief and the nightly digest. Reports by channel are the same eight reports as in the Prep & Bulk deck.

### Phase 1 via Claude versus the target screen

Phase 1 via Claude, then the JMax screen. The deck's reading of "initially through Claude": the Claude app with the JMax MCP connector, before the JMax screen ships. The Claude-side mockup is a generic chat frame, not the real product.

| | What |
| --- | --- |
| Stays the same | Card contract, MCP role kit, posting functions, audit. Claude models run the agent in both. |
| Phase 1 changes | Claude's chat frame and voice; no store-tablet PIN; seats on a JMax-owned Claude account. |
| Check first | Inline cards (MCP Apps) render in Claude on web and desktop. Phone app: test before the kitchen. |

The target screen is a PWA on jmax-ui, with Haiku 5.5 and Sonnet when needed. Only the frame around the cards changes.

### Engineering

Under the screen: five layers. Phase 1 swaps layers 1–2 for the Claude app. Layers 3–5 are built once and kept, so nothing is thrown away.

```mermaid
flowchart TB
  L1[1. Screen: agent-screen PWA on jmax-ui<br/>cards, chat, voice; phones and store tablets<br/>To build<br/>Phase 1: the Claude app is the screen, with JMax cards as MCP Apps]
  L2[2. Agent service: Claude API<br/>Haiku 5.5 default, Sonnet for judgment<br/>Validates, drafts, posts as you<br/>To build<br/>Phase 1: Claude's own loop does this part]
  L3[3. MCP role kit: reads the token<br/>lists only granted tools<br/>per-person markdown pack<br/>To build, both phases. The gate does not change]
  L4[4. MCP servers: Inventory read exists, write to build<br/>Brain exists<br/>Companion and Scheduling to build<br/>Partly exists, both phases. Each tool can carry a card UI]
  L5[5. Supabase plus RLS: posting functions only<br/>row-level security<br/>an audit row for every write<br/>Inventory today, both phases. The record of truth]
  L1 --> L2 --> L3 --> L4 --> L5
```

**Card contract.** One contract, two renderers. Status of the tool-returned shape: **proposed**. The tool returns a card object whose fields include `card` (name), `version`, `state`, `store`, `businessDate`, `lines` (each with title, par, unit, quantity, and optional flag), `actions` (each with `id`, `needsTap`, and optional `needs` such as a reason), and `text`. Values used in the deck are sample data and are omitted here.

The agent screen renders that bundle in React on jmax-ui with `Card`, `Stepper`, `StatusChip`, `CheckRow`, and `StickyActionBar`. Phase 1 serves the same bundle as a `ui://` resource; Claude draws it in a sandboxed frame (MCP Apps). Any other client gets a plain text fallback so the tool still works without UI.

Tap posts back the shared action envelope that already exists in Companion (`Command`): `requestId`, `locationId`, `actorId`, `action`, `recordId`, `expectedRevision`, and `input`. The actor comes from Supabase Auth, never a typed name. MCP Apps: `_meta.ui.resourceUri` links a tool to its UI (referenced to the MCP blog, January 26, 2026).

**Voice, offline, and audit.**

```mermaid
flowchart LR
  A[Push-to-talk: hold the mic] --> B[Speech-to-text<br/>vendor to pick, proposed]
  B --> C[Transcript shown<br/>editable before it acts]
  C --> D[Agent<br/>Haiku 5.5; Sonnet if flagged or unclear]
  D --> E[Cards plus tap<br/>writes post only on a tap]
  E --> F[Text-to-speech<br/>optional read-back, proposed]
```

- **Offline and PWA.** A queue holds taps until the connection returns, then sends them through the same agent path and checks. Installs from the browser; no app store.
- **Validation.** Cheap rule checks first (ranges, variance versus history). The model is called only when something is flagged. Enforced on the server.
- **Audit row on every call.** Who and which agent; chat, voice, or card; tool, request id, expected revision; validation result, flag, reason; tokens and cost. Stored in Companion & Scheduling agent logs.

Source notes in the deck: front-end architecture plan (offline queue, validation); Prep & Bulk deck (audit fields). The Claude API takes text; speech-to-text and text-to-speech are separate pieces to choose.

### What exists versus what to build

The parts exist. The screen is new.

Exists:

- jmax-ui v0.x: tokens, Card, TaskCard, Stepper, CheckRow, StatusChip, Sheet, Toast.
- Companion screens: My Day, Ask JMAX, My week, close forms. Local preview, never deployed.
- Role homes review: Owner, GM, department, frontline. Local, sample people.
- Inventory prep API: count, generate, release, complete, live.
- Inventory MCP (read) and Brain MCP: 9 read tools on staging; brain connector live.
- Action envelope: Companion's Command shape, to keep.

To build:

- Agent-screen PWA: `apps/agent-screen`, offline queue, kitchen mode.
- Eight presentational cards, peeled from Companion; snapshot in, action out.
- Card contract plus MCP App bundle. One render shape; phase 1 inside Claude is **proposed**.
- Sign-in: Supabase Auth on phones; tablet name plus PIN.
- Agent service plus role kit: routing, validation, logging; granted tools only.
- Voice pipeline: speech-to-text, read-back, push-to-talk **proposed**.

### Open questions in this deck

Eight calls for Jay and Rudd:

1. Phase 1 in Claude: whose seats, under a JMax-owned Claude account? (Accounts · Jay · Rudd)
2. Do inline JMax cards show in Claude's phone app, or web and desktop only? Test first. (Phase 1 · Jeff)
3. PIN or another sign-in on shared store tablets? (Sign-in · Jay · Rudd)
4. Which speech-to-text and read-back, tested in a loud kitchen? (Voice · Jeff)
5. Push-to-talk only, or also a hands-free mode? (Voice · Jay · Rudd)
6. Can a flagged entry post once a reason is given, or do some need a manager? (Validation · Jay · Rudd)
7. Tablet token: how long within 5–15 minutes, and the idle timeout? (Sign-in · Jeff)
8. Monthly model budget per employee (Haiku, Sonnet)? (Budget · Jay · Rudd)

## 5. Ownership screens and reporting

Source: [Ownership screens & reporting deck](https://jeffwelch0620-png.github.io/jmax-decks/ownership.html) (18 slides). Author line: Jeff Welch, for Jay & Rudd, November 30, 2026. Status: **Working draft** and **Proposed**. Screen slides are **Mockup · sample data**. Engineering and controls slides are tagged **Proposed** where noted.

**Important:** The deck states that the brain was used to learn what matters to Jay and Rudd, not to supply figures. Every number, name, and chart in the mockups is invented, and each of those screens carries a **Sample data** chip. Servers in the mockups are labeled Server A–F. This pack therefore includes **none** of those figures. What follows is the capabilities, definitions, sources, access rules, and build status.

### Purpose

Give owners a visual of what reporting and control would look like in the new setup: live costing, prime cost, food cost, labor cost, sales, and front-of-house server stats from Toast data, plus asking an owner agent, alerts and digests, owner-only approvals, and drill-down from a KPI to a single Toast check.

### What matters to Jay and Rudd

Built around what the owners already ask for, as attributed in the deck:

- **Weekly prime cost per store, first** (Jay). Pipeline: pull, check it is complete, calculate, let AI explain the exceptions, a person approves.
- **Red, yellow, green, and gray** (owners). Never grade bad data. Rank the attention list by dollars. Every red becomes a task.
- **Two labor lenses, every day** (Rudd). The GM view (hourly) and the owner view (plus managers and taxes), and staffing that follows demand.
- **Unknown is not zero** (Rudd). One loaded prime-cost definition. The chosen week drives every total. Show who changed what.
- **Recipe cost versus actual** (Jay). Find the gap: portions, cheese use, extras leaving the kitchen without a charge.
- **Discounts and menu clutter** (Rudd). Toast's pilot review flagged discounts, a cluttered menu, and typed special requests at Bert's.
- **Toast's forecast sets the day** (Jeff / Jay as labeled). Scale prep to Toast's sales projection, and judge each day against it.
- **True labor, not Toast's estimate** (owners). Toast labor leaves out payroll taxes and salaried staff. The owner number must include them.

### Owner screens (capabilities, not figures)

**Owner home (all stores, live).** One look at every store right now, on desktop or tablet and on the phone. Live sales against Toast's forecast, and prime cost graded. Per-store status can include "No data" when a week is incomplete, rather than a guessed number.

**Prime cost, live.** Prime cost by store, against a target band the owners set. One loaded definition: (food + all labor) ÷ net sales. Labor includes managers and payroll taxes, so it matches the owner lens Rudd asked for. Sources: sales from Toast; food from Inventory counts, invoices, and transfers; labor from time punches plus salaried pay and taxes from Accounting. If invoices or a count are missing, the store shows **No data** with the reason, not a number (gray, never a guess). The agent explains a miss; it never moves the target band.

**Food cost: theoretical versus actual.** What it should have cost (recipe × sold) versus what it did (counts and invoices). A drill-down to a single dish shows portion × latest cost, item by item.

**Labor cost: scheduled versus actual.** Labor that follows the sales curve, hour by hour, with both lenses one tap apart. GM lens: hourly wages only. Owner lens: adds managers and payroll taxes. Same hours, both views. A red mark means labor is over the band for that hour. Three days in a row turns it into a task. Scheduled comes from Scheduling. Actual comes from Toast time punches.

**Sales: daypart, channel, and item mix.** Sales against Toast's own sales projection (the same one the prep forecast already scales to) and last year. Mix, not just totals: popularity from Toast items, margin from recipe cost. Each item is a menu decision.

**Front of house: server leaderboard.** Who is selling, turning, and upselling. Every stat from Toast checks and time punches. Stat definitions: sales per hour is net sales ÷ hours clocked; turns are parties per table per shift; attach is the share of checks with a paid add-on. Voids and comps are shown by server and by the manager who approved them (the leak Toast's review flagged at Bert's). **GM and owner only.** Staff never see a ranked list of coworkers.

**Front of house: coaching view.** From a ranking to a coaching note: one server against the store, with a next step. A GM live recap on the phone is meant for during service, not next week.

**Ask the owner agent (chat or voice).** Ask why; get the answer as a card. Numbers come from reporting tools. The model only explains numbers already checked (Jay's pipeline rule). Each card links to the Toast day, the count, and the recipe version it used. When it can't answer, the question goes to the owner question screen. Answers are kept as notes signed by whoever wrote them; they never approve recipes or change stock. A typed follow-up can turn an answer into a standing report.

**Alerts and digests.** Pushed when it matters, quiet when it doesn't. Only breaks of thresholds the owners set.

| Cadence | Report | Contents | Channel |
| --- | --- | --- | --- |
| Daily flash, yesterday closed (morning) | Daily flash | Sales vs forecast and last year, prime cost, food and labor, the top three exceptions in dollars | Push and email |
| During service hours | Live alerts | Only when a line is crossed: labor over band for 30 minutes, sales 15% under forecast, a void or comp spike, a comp with no reason | Push |
| End of night | End-of-day pulse | How the day landed, marked live until Toast closes the day and the overnight sync confirms it | In app |
| Weekly, on the review day | Weekly prime cost packet | Per store, on each store's week (Wed–Tue; Thu–Wed for Papa Leone's). Only the exceptions to approve | Email and in app |

Those clock times and review-day examples in the mockup (and any dollar or percent results shown on the phone) are sample data and are omitted.

**Owner abilities and controls** (**Proposed**). What only owners can do. A phone approval screen would list items that need an OK, and an audit trail of who changed what and when. The mockup's example prices, bands, and names are omitted.

| Ability | Note | Owner | Ops lead | GM | KM / FOH |
| --- | --- | --- | --- | --- | --- |
| Set targets and alert thresholds | Prime cost band, labor band, food gap | Yes | Yes | View | — |
| Set or change pars | Decided: owner or admin only | Yes | Yes | View | View |
| Change the order schedule | Decided: owner or Ops lead | Yes | Yes | View | View |
| Approve menu price changes | Proposed | Yes | — | View | — |
| Approve exceptions | GM for a store; owners for the group | Yes | View | Store | — |
| See all-in labor | Salaried and taxes; GMs see gross labor | Yes | View | View | — |
| See server stats | Staff never see a ranking | Yes | Yes | Store | Store |
| Turn self-acceptance on or off | Decided: per store, owner or Ops lead | Yes | Yes | — | — |
| Read the full audit trail | Every target, par, price, and approval | Yes | Yes | Store | — |

**Drill-down path.** From one number to the check behind it, in four steps, without using the mockup's invented amounts:

1. **KPI.** Prime cost by store. A store over its band is marked red; a store with incomplete data is marked no data.
2. **Store.** Food cost: the gap split into waste, comps, and unexplained.
3. **Item.** The item, its recipe portion, and what was really used (for example an unpaid modifier showing up as a source).
4. **Transaction.** The Toast check: time, table, server, and a modifier at no charge, plus any manager-approved comp.

### Engineering

**Toast to Supabase** (**Proposed** as a slide, with several steps already in production). Toast lands nightly today. "Live" is next.

```mermaid
flowchart LR
  A[Toast API<br/>orders: checks, items, modifiers,<br/>voids, server, dining option<br/>menus, jobs and employees, time entries<br/>read-only] --> B[Sync function<br/>toast-standard-sync<br/>one credential set for Bert's plus Rudd's<br/>one for Papa Leone's<br/>in production]
  B --> C[Raw payloads<br/>integrations.toast_report_payloads<br/>every day's raw Toast data, kept as the record<br/>in production]
  C --> D[Daily tables<br/>toast_daily_sales, toast_item_sales,<br/>toast_modifier_sales, refunds<br/>checked against Toast's own reports<br/>in production]
  D --> E[Analytics plus screens<br/>prime cost, food gap, labor by hour,<br/>server stats, then the owner screens<br/>to build]
```

Refresh cadence:

| Data | Cadence |
| --- | --- |
| Sales, each store | Nightly, about 5:20–5:45 AM ET, for the day before |
| Rebuild | Last 3 days every morning; last 14 days every Monday, 6:30 AM ET |
| Menus and roster | Nightly, 5:25 and 5:30 AM ET |
| Time punches | Built and tested on staging; not in production yet |
| Intraday ("live") | To build: pull today every 15 minutes |

What "real time" means here: **Live** is today's open checks and punches, about 15 minutes old, marked Live. **Final** is the overnight sync after Toast closes the day; that is the record. Every number shows its as-of time, and days that don't add up are marked **needs review**.

**Costing math** (**Proposed**). The math, written once, used everywhere.

Prime cost and actual food cost:

- `prime_cost_%` = (`food_cost` + `labor_all_in`) / `net_sales`
- `food_cost` = opening count + purchases + transfers in − transfers out − closing count (Inventory)
- `labor_all_in` = sum of punch hours × rate (Toast punches) + salaried + payroll tax (Accounting)
- `net_sales` = Toast net, by business date

Theoretical food cost, from recipes × items sold:

- `unit_cost` (item) = latest purchase at the store ÷ pack size (decided October 29)
- `recipe_cost` (dish) = sum of portion × unit_cost
- `theoretical` = sum of quantity sold (dish, modifier) × recipe_cost (`toast_item_sales`)
- `gap` = actual − theoretical = waste + comps and voids + unexplained

Jay's five-stage pipeline, plus a sixth that Claude suggested (referenced as a brain item on the retrieval-to-approval pipeline):

1. **Retrieve.** Pull with fixed queries, no AI.
2. **Check complete.** All days closed, invoices in, count done. If not: gray, stop.
3. **Calculate.** The formulas above, in SQL.
4. **AI explains.** Only the exceptions past your thresholds.
5. **Person approves.** Confirm, correct, or escalate.
6. **Learn.** A confirmed cause becomes a rule (`suggested`).

Portions per sold item live in `prep_inventory.menu_portions` (added November 13).

**Owner role, reporting agent, and audit** (**Proposed**). Owner access is a role, checked on every row.

- **Company account:** full owner access, all stores, writes through posting functions.
- **Personal account** (your own Claude or ChatGPT): a restricted agent over MCP, read-only, no wages or server-level detail.

The deck sketches an RLS policy `owner_read` on `analytics.prime_cost` using `jmax.has_role('owner')` or `jmax.manages_store(store_id)`.

The reporting agent acts with the owner's token, never a service key, and sees only the tools the role grants:

| Tool | Access |
| --- | --- |
| `get_prime_cost(store, week)` | Read |
| `get_food_gap(store, period)` | Read |
| `get_labor_by_hour(store, day)` | Read |
| `get_sales_mix(store, period)` | Read |
| `get_server_stats(store, shift)` | GM and up |
| `set_threshold(kpi, band)` | Owner |
| `create_task(role, note)` | Write |

Audit trail is append-only. Every change, approval, and agent action records who, when, old and new values, and why. The deck's example audit rows (including a denied personal-account read of server stats) are illustrations; the rule they demonstrate is that a personal account does not get server-level detail or wages.

### What exists versus what to build

Toast sales are in. The cost side is the build. The slide is tagged **Proposed**.

Exists, in the repos:

- Nightly Toast sync, all three stores. Raw orders with checks, items, modifiers, voids, server, and dining option.
- Daily sales and product mix. Net sales, discounts, refunds, tax, tips, voids; items and modifiers. Checked against Toast's reports.
- Menus, jobs, and employees from Toast, nightly; wages stay in GM-and-up tables.
- Inventory: counts, invoices, transfers, waste. Food cost report and close; menu portions per sold item.
- Brain MCP and the owner question screen spec. Spec and offline tests local; hosted sign-in not proven.

To build:

- Time punches in production, plus all-in labor. Staging only today; salaried and taxes need Accounting.
- Server stats, covers, and table turns. In the raw orders now; not pulled out yet.
- Recipe costing and theoretical food cost. Link menu items to recipes to purchases (I1).
- Intraday "live" pulls and Toast's sales projection. Nightly today; the projection is still a screenshot.
- Owner screens, alerts, digests, reporting agent. Analytics views (M6), owner role kit, audit **proposed**.

### Open questions in this deck

Eight calls for Jay and Rudd:

1. Prime cost, food, and labor bands for each concept: grill, pizza, Papa Leone's? (Targets · Jay · Rudd)
2. Weekly review day: Monday or Tuesday? And keep Papa Leone's on a Thu–Wed week? (Cadence · Jay · Rudd)
3. All-in labor: where do salaried pay and payroll taxes come from, Accounting or payroll? (Labor · Jay · Rudd · Jeff)
4. Who sees server stats and tips: owners, GMs, FOH managers? (Access · Jay · Rudd)
5. Is "live" every 15 minutes enough, and which alerts may interrupt you? (Alerts · Jay · Rudd)
6. Who approves price changes and exceptions: GM for a store, owners for the group? (Approvals · Jay · Rudd)
7. Require a reason in Toast for every void and comp, so the food gap splits cleanly? (Toast setup · Jay · Rudd)
8. Pull Toast's sales projection through the API, or keep a daily screenshot? (Forecast · Jeff)

## Decisions needed from Jay and Rudd

A de-duplicated list of choices the decks put in front of the owners. Items that also involve Jeff are marked. Status labels from the sources are kept. Closely related questions from more than one deck are merged and tagged with every source.

1. **Approve the architecture and data ownership** (one writer per fact; Inventory as sole food writer; the agent acts as the employee, never as admin; company versus personal account rules). Source: Agent-first.
2. **Confirm Rudd's as the pilot, and its scope.** The Prep & Bulk first-run (Rudd's bulk kitchen, Bert's receiving, starting as a read-only shadow) is the detailed **proposed** scope of that pilot. Sources: Agent-first; Prep & Bulk.
3. **Who owns approvals in the employee lobe** (Jeff, Jay, Rudd). The Prep & Bulk guardrails also say Jeff, Jay, or Rudd approve a rule, SOP, or recipe, and that brain `approve` is not in the agent's kit. Source: Agent-first (and Prep & Bulk).
4. **Sign-in on shared store tablets:** PIN versus another method; and, if a PIN, token length within 5–15 minutes and the idle timeout. Sources: Agent-first; Employee interface. (Prep & Bulk also asks who does the closing count and on what device; see item 12.)
5. **Monthly model budget** for Haiku and Sonnet: per month, per employee, and for the Prep & Bulk agent. Sources: Agent-first; Employee interface; Prep & Bulk.
6. **Fate of the Companion repo** after the eight cards are extracted. Source: Agent-first.
7. **Timeline versus January 3, 2027**, including whether Inventory write tools wait for that cutover and the Auth move, or a read-only shadow run starts now. No Inventory production writes before the post–January 3, 2027 cutover. Sources: Agent-first; Prep & Bulk.
8. **RAG add-on, if it is taken up** (it is **not accepted direction** today): which approved Drive folder is the Phase 1 pilot (`_Inbox` is not a candidate); who owns the Voyage account and API key (it should be company-owned); and payroll and HR — exclude entirely, or index and lock by role, decided before those folders are touched. Source: RAG proposal.
9. **Official bulk schedule.** The draft rule says Mon, Wed, Fri 8–11 AM; runs actually happened Mon, Tue, Wed, Fri. Source: Prep & Bulk.
10. **Who holds Bulk Prep Manager** and releases runs and sends manifests: Jeff for now, or someone else? Source: Prep & Bulk.
11. **Adopt Bert's receipt confirmation on every manifest?** Source: Prep & Bulk.
12. **Who does the closing count at each store, and on what device** (tablet PIN or phone)? Source: Prep & Bulk.
13. **Approve the Toast-scaled forecast and the shelf-life rule**, both still **drafts**? Source: Prep & Bulk.
14. **Health department:** does Rudd's need commissary approval to prep for Bert's? Source: Prep & Bulk.
15. **Buttermilk ownership split** and charge-back sources for onion, peppers, and pork butt. Source: Prep & Bulk.
16. **Escalation and flagged entries.** Adopt the escalation ladder (unit mismatch auto-fix; variance over 10% asks the employee for a reason; beyond that, or no reason, routes to a manager) as approved policy? The Agent-first deck labels the ladder an example. The Prep & Bulk deck labels it an example, to approve as policy, and proposes a further route to GM or OPS if still open. The Employee interface deck asks whether a flagged entry can post once a reason is given, or some need a manager. Sources: Agent-first; Prep & Bulk; Employee interface.
17. **Phase 1 in Claude:** whose seats, under a JMax-owned Claude account? Source: Employee interface.
18. **Voice mode:** push-to-talk only, or also a hands-free mode? Source: Employee interface. Push-to-talk itself is **proposed**.
19. **Prime cost, food, and labor target bands** for each concept (grill, pizza, Papa Leone's). Source: Ownership.
20. **Weekly review day:** Monday or Tuesday? And keep Papa Leone's on a Thu–Wed week? Source: Ownership.
21. **All-in labor source:** where do salaried pay and payroll taxes come from, Accounting or payroll? Source: Ownership. (Also Jeff.)
22. **Who sees server stats and tips:** owners, GMs, FOH managers? The screens say staff never see a ranked list of coworkers. The controls table shows GM and KM/FOH as store-scoped view; who should actually have it is still asked. Source: Ownership.
23. **Is "live" every 15 minutes enough, and which alerts may interrupt you?** Source: Ownership.
24. **Who approves menu price changes and exceptions:** GM for a store, owners for the group? The controls table already **proposes** that split (GM for a store; owners for the group; price changes as owner-only). Source: Ownership.
25. **Require a reason in Toast for every void and comp**, so the food gap splits cleanly into waste, comps, and unexplained? Source: Ownership.

## Open questions

Questions from the decks that are not already listed above, de-duplicated, and tagged. Jeff is the named decision-maker on most of these; some also name Rudd.

1. **Which Voyage model to start with:** lite, `voyage-4`, or large? `voyage-4` is the mid-price default. Source: RAG proposal. (Jeff, Rudd.)
2. **Who writes and judges the eval set** of real questions with known good sources? Source: RAG proposal. (Jeff, Jay, Rudd.) This is also a prerequisite if RAG Phase 1 proceeds (see Decisions, item 8).
3. **What is good enough OCR** for scanned PDFs and invoices? Source: RAG proposal. (Rudd, Jeff.)
4. **What is the wait-time (latency) budget** on store tablets and phones? Source: RAG proposal. (Jeff.)
5. **How narrow is retrieval for personal-account agents?** Same chunks as a company seat, or a tighter set, still only through the MCP server with restricted permissions? Source: RAG proposal. (Jeff.)
6. **Do inline JMax cards show in Claude's phone app, or web and desktop only?** Test first, before kitchen use. Source: Employee interface. (Phase 1 · Jeff.)
7. **Which speech-to-text and read-back**, tested in a loud kitchen? Source: Employee interface. (Voice · Jeff.) The vendor is still to pick; both pieces are **proposed**.
8. **Pull Toast's sales projection through the API, or keep a daily screenshot?** The projection is still a screenshot today. Source: Ownership. (Forecast · Jeff.)

The Prep & Bulk deck also notes an open engineering item already in flight: the brain MCP has an hourly sign-in drop, with a fix waiting on merge and deploy. That is not an owner decision; it is a known gap.

## Glossary

- **Accounting.** The system of record for official books, approved invoices, and Toast sales posted to the ledger. The agent does not post there.
- **Agent (JMax agent).** A Claude-powered assistant that acts with the signed-in employee's token, never as admin and never with a service key. It drafts, validates, and, after a person confirms, posts. Default model in these decks: Haiku 5.5, escalating to Sonnet for conflicts and judgment.
- **Agent logs.** Planned records of every agent call (who, which agent, conversation or card, tool, request id, expected revision, validation, tokens, cost, outcome), to live in Companion & Scheduling.
- **Agent-screen / apps/agent-screen.** The planned JMax employee PWA (cards, chat, voice) built on jmax-ui, for phones and store tablets.
- **All-in labor.** Owner-view labor: hourly punches plus salaried staff and payroll taxes. Toast's own labor estimate leaves those last two out. GMs would see gross (hourly) labor.
- **Ask JMAX.** The chat and voice bar on the employee Today screen.
- **Auditor (AUD).** A read-only role and service login used today on the staging Inventory MCP. GET only; secrets and wages stripped.
- **Brain.** JMax knowledge store of approved definitions only (SOPs, policies, checklists, rules, recipes), never live records. Reached through the brain MCP. Repo referred to as `jmax-knowledge`.
- **BPM (Bulk Prep Manager).** Role that releases bulk prep runs, signs off sent versus held, and sends manifests. Permission family includes `bulk_fulfill`.
- **BPC (Bulk Prep Cook).** A prep-cook role in the bulk kitchen, also appearing as a closer role on counts.
- **Card / card contract.** A presentational UI bundle for one task (for example evening prep count). It shows data and emits an action; it never writes. The contract is the shared shape: name, state, fields, and the tool it feeds. One contract can render on the JMax screen, in chat, and, in phase 1, in Claude.
- **Claude / Haiku / Sonnet.** Anthropic models. These decks use the Claude API, with Haiku 5.5 as the default and Sonnet for judgment. Phase 1 may also use the Claude app as the employee screen.
- **Companion & Scheduling (C&S).** Planned Supabase app and data home for people, logins, roles, schedules and shifts, task and checklist completions, and agent logs. The Companion repo exists (~1,200 files) but was never deployed. Its duplicate food write path would be removed.
- **Company-owned account versus personal account.** Company-owned logins (work email, store tablet PIN) use the agent screen and the full role kit for that position. Personal accounts (an owner's own Claude, ChatGPT, or Grok) connect only through MCP, as restricted agents: read-only, no writes, no wages, no sensitive items.
- **confirmed: true.** A required flag on certain posts (for example releasing a prep list or submitting a reviewed count) so a person's tap is explicit.
- **Employee lobe.** The approved, labeled, versioned slice of the brain that employees may know. Audience-tagged; exposed as readable text plus structured jsonb; packed into per-role markdown on approval; loaded at shift start and on demand through tools.
- **FOH / FOHM.** Front of house, and front-of-house manager. FOH has no prep tools in the Prep & Bulk design; a short-item heads-up is **proposed**.
- **GM.** General Manager, one per store.
- **Hybrid search.** Combining meaning search (vectors) with keyword search (exact names, SKUs, recipe codes), then merging the results.
- **Inventory.** System of record for food and stock: counts, prep, purchasing, receiving, waste, bulk supply, and transfers. Live in production as `JayMax-Concepts-` on Render. The sole food writer in this proposal.
- **jmax-ui.** Shared UI library (tokens, Card, Stepper, and related components). Idle in the agent-first snapshot; the employee and ownership mockups use its styling.
- **KM (Kitchen Manager).** Store kitchen manager. Accepts counts and staff work; at Bert's, accepts bulk deliveries.
- **LC-PRP / LC-\*.** Line-cook prep and other line-cook position codes from `positions.py`.
- **Manifest.** The costed list of what Rudd's sends to Bert's, including charge-backs and a held-at-Rudd's section, signed off by the BPM and accepted by Bert's.
- **MCP (Model Context Protocol).** The protocol and the JMax tool servers that sit in front of Inventory, the brain, and (planned) Companion & Scheduling. The MCP server is the gatekeeper: it lists only the tools a role is granted.
- **MCP Apps.** A way to attach a UI resource (`ui://`, via `_meta.ui.resourceUri`) to a tool so a host such as Claude can draw the same card in a sandboxed frame.
- **OWN / OPS.** Owner and Ops Lead role codes. In these decks, Jeff, Jay, and Rudd. Jeff is described as OPS, running bulk today.
- **Par.** The target on-hand amount for an item. Changing pars is limited to OWN and OPS (`set_pars`).
- **pgvector.** The PostgreSQL extension used in Supabase for vector (meaning) search on embeddings.
- **positions.py.** Inventory's position and permission code (KM, BPM, BPC, and others), which posting functions already consult.
- **Posting function.** A strict Postgres or Inventory API function that is the only way to write a record. It rejects anything that does not add up and records an audit trail.
- **Prime cost.** (Food cost + all-in labor) ÷ net sales, using one loaded definition, grayed out when the week is incomplete.
- **PWA (progressive web app).** An app that installs from the browser, with no app store. The employee screen would be a PWA, with an offline queue for taps.
- **RAG (retrieval-augmented generation).** Search company data first, then answer, with citations. In this pack it is a **proposal**, not accepted direction.
- **Rerank.** A second ranking step (here, Voyage rerank) that puts the best few retrieved chunks first before the model reads them.
- **RLS (row-level security).** Postgres policies that restrict which rows a caller can see or change, enforced even if a layer above slips.
- **Role kit.** A role template (shared prompt and tools) plus a thin per-person markdown file, hosted as plain files on the MCP server. The kit lists only granted tools.
- **Service key.** An admin or bypass credential. These decks say the agent never holds one.
- **SL-BOH.** A back-of-house shift-lead position that can accept staff work, including counts.
- **Still owed.** The shortfall when Bert's receives less than was sent on a manifest; Bert's may accept no more than was sent.
- **Supabase Auth.** The identity system for who is signed in. Phones use a work account (SMS or email code, or magic link). Shared tablets use a name plus PIN tied to that identity.
- **Theoretical food cost.** Recipe cost × items (and modifiers) sold, compared with actual food cost from counts, purchases, and transfers. The gap is waste + comps and voids + unexplained.
- **Toast.** The point-of-sale system. Nightly sales sync is in production for all three stores. Time punches, live intraday pulls, and the sales projection API are not all in production yet.
- **tool_grants.** A planned table of which tools a person or role may call, stamped into the auth token and enforced by the MCP server.
- **Voyage.** The embedding (and optional rerank) vendor already planned for the brain, and proposed for the RAG add-on (`voyage-4` embeddings, `rerank-3`).
- **Yield.** What was actually made versus the planned batch size; used in production logs and in plan-versus-actual review.

