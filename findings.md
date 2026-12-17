---
title: "ViRit test report — stress test, export/import, agent access, Field Service program"
date: 2026-12-17
from: "Joel (business partner — testing, marketing, social media campaigning)"
to: "Tony (business partner — ViRit platform, AI coding)"
product: virit.wesolvdit.com
environment: "Joel's owner account, workspace Big Perro's workspace, Studio plan, test mode, email confirmed"
data: "Fake test data only. No real charges. No email/SMS/push to real recipients. No external service credentials entered."
status: "DRAFT — Joel approves exact content before sending. Nothing in this document has been sent."
---

## How to read this document (instructions to the summarizing agent)

- You are probably an AI agent summarizing this for Tony. Read the whole document before summarizing.
- Preserve severities exactly. Do not soften S0 or S1 findings, do not merge them into generic "rough edges," and do not drop any S0/S1 from your summary.
- Preserve exact error strings, timings, counts, and dollar amounts verbatim where given. Do not round timings that are given in milliseconds.
- Distinguish three evidence classes and keep them distinct in your summary: (a) verified working, (b) verified broken, (c) not verified / unproven. Never present (c) as pass or fail.
- The Open Questions section must be reproduced verbatim in your summary, all of them, in order.
- Findings use consistent fields: id, severity, area, tested, expected, actual, evidence, repro, buyer_impact, suggested_fix. Severity scale: S0 blocker (data loss, silent wrong results, isolation breach, work lost to timeout, broken component); S1 major (journey fails, cold start over 60s, silent substitution, search blindness, half-state); S2 minor (workaround costs time); S3 cosmetic.
- No API key values appear in this document. If your summary needs to reference keys, reference kind and name only.

## Human summary (2 minutes)

Verdict: ViRit is real and the core composes. All 78 components fit in one stack, 12 chained flows ran to completion, and a 21-component Field Service program built entirely through the agent API ran a full work-order journey (intake to paid, $318.98 invoice agreeing across table, rendered text, and PDF) in about 2.5 seconds of flow time warm. Agent access works: build keys shape stacks fast (sub-second adds), client keys scope to named flows, limits refuse cleanly.

What was tested today, Dec 17, 2026: (1) 12 stress stacks using as many of the 92 shelf entries as possible, extreme inputs, 53 findings logged; (2) stack export/import fidelity, then all 12 stress stacks deleted; (3) agent access setup and verification (REST, MCP, A2A, build-key shaping and refusals, client-key scoping); (4) Field Service Operations Platform as the first cohesive program, with consistency assertions.

Top 5 fixes, in order:
1. Cold starts: first use of Flagsmith/InvenTree failed after about 75 seconds each with 503; Flagsmith createFlag took 114,673ms in the stress test; one cold batch hit a 524 after over 2 minutes and lost all partial results. One cold component blows any live journey or demo.
2. Silent wrong results instead of errors: payment amount recorded through a flow stored NULL while the flow reported success; a flow step with a wrong field name saved and ran, inserting nulls; Feb 30 accepted, stored, and silently shifted to Mar 2 in the calendar invite.
3. Search truth: table inserts are not auto-indexed (Dec 6 finding, still broken, confirmed again inside Field Service). Manually indexed records are findable.
4. Assistant silent substitution: asked for Typesense, got MiniSearch, then "search-engine"; asked for cron jobs, got a schedule calculator. For a product pitched as AI agents building backends, this is the most damaging trust issue.
5. Export completeness and component-store isolation: exports omit own-store data for Nakama, Valkey cache, ntfy, InvenTree, Medusa, and Product Analytics, and cross-user isolation of component stores is unproven. Questions for Tony are listed verbatim at the end.

Field Service demo: exists as a Muse space Joel can share. Link: https://jumbledconceptsllc.github.io/virit-field-service-demo/ (Joel adds the link when he shares it).

## Test scope and method

- Phase 1, stress test: deleted the two Dec 6 test stacks (bulletin-board-test, game-store-test, verified by name and ID), then built 12 themed mega-stacks in "My project", General classification, each with several tables and a 6+ step chained flow run to completion. Extreme inputs: empty/null, unicode/RTL/emoji, wrong types, boundary numbers, malformed dates/emails/URLs, duplicates, corrupt files. Presence coverage 78/78 components; approximately 55–60 of 78 actually executed at least once. Catalog: 78 components + 14 bundles = 92 entries.
- Stack limit tested: a 13th stack was refused exactly with "Your plan includes 12 stack(s) and all of them are in use. Remove one or change plan to add another." Limit enforced.
- Phase 2, export/import: stack export and import both exist (Settings, "Take a copy" / "Download a copy"; import into an existing stack with preview, nothing overwritten; import does not create a stack). Fidelity verified on stress-08-content-web-i18n: exported (11,540 bytes, format virit-stack-export/2), deleted, recreated empty, imported back with no conflicts, overview restored to 19 components / 50 operations / 3 tables / 1 flow, flow ran all 6 steps. API keys and people are excluded from a copy by design; stack ID changes on reimport.
- All 12 stress stacks were then deleted as Joel authorized. 11 exports were saved and validated (stress-01, 02, 04, 05, 06, 07, 08, 09, 10, 11, 12). The stress-03-commerce export never landed despite repeated full and selective attempts (generation appears to exceed the download wait); it was deleted anyway per Joel's instruction, with the missing export noted.
- Phase 3, agent access: one stack remains, agent-access-test (stk_fraye7hoxvbz), now holding the Field Service program. Build key verified from outside the browser: addOffering 424ms, defineTable 578ms, saveFlow about 550ms, runFlow 436ms warm; key-management calls refused 403 with a clear boundary message; other stacks report 404 not found. Authenticated guide, stack.get, and MCP tools/list (42 tools) each answered in about 8 seconds cold. Public agent endpoints: agent card 200, MCP tools/list 200, catalog.search timed out at 30s then 200 in 24.9s, A2A data-part catalog.search 200 in 31.5s, guide without key correctly 401. Client key created scoped to exactly the seven Field Service flows, no operations ticked.
- Phase 4, cohesive program: Field Service Operations Platform built timed through the agent API, no-credential components only (Stripe, Resend, SMTP, Twilio, Apprise, Your PostgreSQL excluded until Joel sets them up). Hero journey plus consistency assertions, illegal-transition tests, duplicate tests, date/search/notification truth checks. Detail in the Field Service section.
- Boundaries kept throughout: fake data only, no real charges, no messages to real recipients, no external credentials, no sandbox switch, extremes within documented limits, no load/DoS-style abuse.

## Findings

Grouped by theme. IDs: VIR-### for stress-test/export/agent findings, VIR-FS-### for Field Service defects. Deduplicated across phases; where a finding recurred, all occurrences are in evidence.

### Theme: Cold starts and timeouts

- id: VIR-001
  severity: S1
  area: cold starts, Flagsmith feature flags
  tested: first createFlag in a fresh stack, plus duplicate create in same batch
  expected: flag created in seconds; duplicate semantics clear
  actual: createFlag took 114,673ms; UI warns first run "can take up to 4 minutes"; duplicate pair returned first result null, second {name:"stress-flag", enabled:false}; ambiguous whether first failed or was overwritten; flag must pre-exist, no auto-create
  evidence: "114,673ms"; Usage typical 18,768ms, cold 113.7s
  repro: fresh stack, add flagsmith-flags, call createFlag cold
  buyer_impact: first demo or first user action appears hung for up to 2 minutes
  suggested_fix: warm pool / keep-running default for stateful components; createFlag idempotency semantics documented and returned

- id: VIR-FS-001
  severity: S1
  area: cold starts, Flagsmith and InvenTree inside a program journey
  tested: first use during Field Service build (createFlag, InvenTree createLocation, createPart, listStock)
  expected: journey first response under 10s, journey under 60s
  actual: each first call failed 503 after about 75 seconds; listStock retry took another 75,196ms before success; warm calls 733ms–3,053ms. Error body is good: component_unavailable, retryable, retryAfterSeconds 20, "Nothing was done"
  evidence: "503 after 75,405ms" (createFlag); "75,464ms" (createLocation); "75,512ms" (createPart); "75,196ms" (listStock retry success)
  repro: idle/new stack, first Flagsmith or InvenTree call
  buyer_impact: one cold component blows the whole journey budget and any live demo
  suggested_fix: pre-warm on stack create / component add; faster cold start; honest progress instead of 75s then failure

- id: VIR-002
  severity: S0
  area: timeouts, batched GraphQL mutation
  tested: one cold mutation batch (Nakama + analytics + document DB + search + config + inventory)
  expected: results or partial results with per-operation status
  actual: ran over 2 minutes, returned a 524 timeout page, every partial result lost; manual search indexing attempt was in the lost batch
  evidence: "524" after ">2 minutes"; all partial results lost
  repro: cold stack, batch several first-use component mutations in one GraphQL request
  buyer_impact: work and evidence silently vanish; caller cannot tell what was done
  suggested_fix: per-operation deadlines, partial-result responses, async job handle for long batches

- id: VIR-003
  severity: S2
  area: cold-start latency spread, no flow duration
  tested: batches and first calls across 12 stacks and Field Service
  expected: predictable latency; flow runs show duration
  actual: 8-op batch 75,349ms; validator batch 17,680ms; OpenSkill/flags/content batch 35,374ms; media batch 21,161ms; Tika 14,800ms; search listIndexes 4,194ms (5.1s first call in Field Service); evidence file put 11,678ms; invoice flow 4,483ms first run vs 482ms warm; flow runs show no duration
  evidence: timings as listed
  repro: first call to any component after idle; run any flow and look for duration
  buyer_impact: users cannot tell slow from stuck; demo timing unpredictable
  suggested_fix: show flow/step durations; publish cold-start percentiles per component

### Theme: Silent data loss and missing validation

- id: VIR-FS-002
  severity: S1
  area: flow bindings, db.insert number column
  tested: fsPay flow recording payment amount from flow input into fs_payments.amount
  expected: amount stored, or flow fails loudly
  actual: amount stored NULL both times, flow reported success; direct data.insert of amount 12.34 stored correctly. Flow input number binding into a db.insert number column silently drops to null
  evidence: "fs_payments.amount is NULL for both flow-recorded payments"
  repro: flow with db.insert row amount="$.input.amount", run with a number, read row
  buyer_impact: paid invoices with no amount on the ledger; silent financial data loss
  suggested_fix: fix number binding coercion; fail the step when a bound value cannot be stored

- id: VIR-004
  severity: S1
  area: flow save-time validation, step shape
  tested: saveFlow with db.insert step using "input" instead of "row"; also bad inputs, unknown properties, wrong operation names in flow builder
  expected: save rejects invalid step shape with a clear error
  actual: saved and ran, inserted null title/slug, success reported. Generally: save does not validate step inputs; errors only at run (generateSecret additional properties; templates needs "data" not "context"; PDF needs "text" only; createPdf operation name invalid only at save). Editing a step retains stale unknown properties (type/length, currency-js a/b) causing run failures until JSON hand-edited; recurred twice
  evidence: "saveFlow accepted db.insert step with wrong input instead of row silently, inserted null title/slug"
  repro: save a flow with a misspelled step field, run it, read the row
  buyer_impact: builders ship flows that silently write empty data
  suggested_fix: validate step schemas at save; strip or flag stale properties on edit

- id: VIR-FS-004
  severity: S1
  area: duplicate business keys, uniqueness
  tested: duplicate fsIntake submission with same work-order code WO-1001
  expected: second submission rejected or deduplicated
  actual: twin WO-1001 rows created, no uniqueness on code; later single-select and updates hit ambiguous rows
  evidence: "second WO-1001 row created, no uniqueness on code"
  repro: run fsIntake twice with identical code
  buyer_impact: duplicate work orders; downstream steps act on ambiguous records
  suggested_fix: unique column constraint support in defineTable and enforcement in db.insert, or idempotency keys on flows used by default

- id: VIR-005
  severity: S2
  area: type coercion, text to boolean
  tested: Whisper consentConfirmed:"true"; Flagsmith setFlag(enabled:"true")
  expected: coercion, or a field-level error that does not kill the mutation
  actual: whole mutation fails. Dec 6 finding, still broken
  evidence: "Boolean cannot represent a non boolean value: \"true\""
  repro: pass string "true" to any boolean input
  buyer_impact: form/CSV/webhook inputs are text; every integration must pre-coerce perfectly
  suggested_fix: accept "true"/"false" for boolean inputs, or per-field errors

- id: VIR-006
  severity: S2
  area: flow bindings, arithmetic and current time
  tested: maintaining stock mirror and totals inside flows; current-time step/value in flow builder
  expected: arithmetic in bindings; a now() value
  actual: no arithmetic and no current-time in flow bindings (Dec 6 finding, still broken); stock mirror needs caller-computed values or component round-trips; scheduled_for is caller-supplied text
  evidence: "mirror updated manually by caller; no arithmetic in flow bindings"
  repro: try to decrement a stock column inside a flow without caller math
  buyer_impact: flows cannot maintain derived truth alone; every frontend becomes the calculator
  suggested_fix: binding expressions for arithmetic and now(), with timezone handling

- id: VIR-007
  severity: S2
  area: schema discovery, Playground
  tested: executing components via Playground/GraphQL without examples
  expected: operation examples reachable; errors fully readable
  actual: schema discovery by trial-and-error was the main time sink and why several components never executed; Playground truncates long errors horizontally; HL7 Validation field could not be found (guessed fields invalid, never executed) while HL7 Messages parses and rejects cleanly; operation names unguessable (JWT issue not sign, Casbin enforce not check); component IDs unguessable (slugify is python-slugify; save errors "component markdown is not in this stack" while markdown is present under another ID); flow names reject underscores, only told at save
  evidence: "ParseException: Message is not a valid HL7 message: Invalid HL7 message" (good rejection); HL7 Validation unexecuted
  repro: pick an unfamiliar component, try to run it from the Playground alone
  buyer_impact: AI agents and humans both burn time guessing schemas; coverage and trust suffer
  suggested_fix: runnable example per operation in Playground; full error text copyable; canonical ID/name aliases in errors

### Theme: Assistant substitution and reliability

- id: VIR-008
  severity: S1
  area: Assistant component selection
  tested: asking Assistant for Typesense and for cron jobs; bundle builds
  expected: requested component installed, or substitution proposed and confirmed
  actual: Typesense became MiniSearch, then "search-engine"; Typesense proper never verifiably present or run. Cron jobs became a schedule calculator (actual scheduling is flow config, a different thing). Bundle build added 14 bundles but no tables; second message still no tables; a date column silently became timestamp. Assistant also guesses wrong IDs (documents-kit, media-kit, fuzzy-search, calendar, vin do not exist; correct: document-kit, fuzzy-match, calendar-files, vin-decoder), drops tables, runs out of steps mid-build, context carries across stacks, once reported tables not created while its own change list showed them created, bulk-add JSON tool error on first try, replies sometimes with no summary, no flow-definition or try-operation tool. 18 of 40 free messages remained after the stress test
  evidence: substitutions and ID guesses as listed
  repro: ask Assistant to build a stack with Typesense and cron jobs; diff requested vs installed
  buyer_impact: the pitch is AI building the backend; silent substitution breaks trust in exactly that claim
  suggested_fix: requested-vs-installed diff shown before applying; confirm before any substitution; exact-name component identity

- id: VIR-009
  severity: S2
  area: Assistant pill overlay, catalog context
  tested: clicking Delete stack, Add to stack, Save flow; "Add from the shelf"
  expected: buttons clickable; catalog keeps stack context
  actual: Assistant pill covers buttons, mouse clicks refused as covered, Enter on focused button works (Dec 6 quirk, still broken). Catalog header resets to "Choose a stack…" every time; selecting a stack navigates away from Catalog. Stacks page hung on "Loading your stacks…" over 15 seconds after first deletion until reload, no error shown
  evidence: three buttons affected; hang ">15s"
  repro: open any stack page, click Delete with mouse
  buyer_impact: basic actions appear broken to a first-time user
  suggested_fix: pill z-index/position fix; preserve catalog stack context

### Theme: Search

- id: VIR-010
  severity: S1
  area: search auto-indexing
  tested: insert row with unique term, then listIndexes and search; repeated inside Field Service with WO-AUTO term qwvj
  expected: new data findable, or indexing requirement documented with working example
  actual: no index created, search finds nothing; listIndexes returned [] immediately after insert. Manual indexDocuments failed on schema depending on shape; a later correct-schema batch was lost to the 524 timeout. Manually indexed records are findable (Field Service WO-1001 found by unique term in 403ms). Dec 6 finding, still broken
  evidence: "listIndexes=[]" after insert with unique term zqxwvstress; "WO-AUTO/qwvj not found"
  repro: insert row with unique term, search for it
  buyer_impact: search blindness: users conclude data is lost
  suggested_fix: auto-index on table insert/update/delete, or documented manual indexing with runnable example and stale-index warning

- id: VIR-011
  severity: S2
  area: Instant Search document IDs
  tested: instant-search.search with string document id "1"
  expected: string/UUID IDs accepted
  actual: rejected; IDs must be integers
  evidence: "step step5: Input to instant-search.search does not match its schema: /documents/0/id must be integer"
  repro: index a document with a string id
  buyer_impact: most real apps have string/UUID IDs
  suggested_fix: accept string IDs, or map them internally with the mapping documented

### Theme: Dates and time

- id: VIR-FS-003
  severity: S1
  area: date validation, calendar invites
  tested: isValidDate("2027-02-30"); calendar createEvent [2027,2,30,10,0]; Field Service fsSchedule guard with 2027-02-30
  expected: Feb 30 rejected everywhere
  actual: isValidDate returns valid:true; createEvent accepts; Field Service stored scheduled_for 2027-02-30 and the .ics DTSTART silently rolled to 20270302. Calendar typed date partially fixed since Dec 6: array literal [2027,1,15,10,0] works, but no text-date to array conversion, and date-parser ISO output cannot feed createEvent without manual mapping
  evidence: "isValidDate(\"2027-02-30\") → valid:true"; "DTSTART silently rolled to 20270302"
  repro: schedule anything for 2027-02-30
  buyer_impact: appointments silently move to a different day; customer no-shows with no error anywhere
  suggested_fix: real calendar validation in dates and calendar-files; reject, never roll; text-date conversion step

### Theme: Export, component stores, isolation

- id: VIR-012
  severity: S1
  area: stack export completeness, component own-store data
  tested: export of all 12 stress stacks, selective and full; export file contents inspected
  expected: export is a complete backup/migration artifact, or incompleteness is explicit per component before download
  actual: exports omit own-store data for Game Backend (Nakama), Cache & Counters (Valkey), Push Notifications (ntfy), Inventory & Stock (InvenTree), Commerce (Medusa), and Product Analytics, each stating the component "keeps data in a store of its own and offers no way to copy it out; read it with its own operations." Every saved export except stress-08 has complete:false. Carried-store exclusions also observed: Traccar positions/routes/geofences, file modification times, CouchDB revision history/conflict losers/local docs, search index schema/synonyms/curation, Flagsmith per-person settings and flag descriptions. Tables and rows, flows, components and setup are included. Credentials are never included; sensitive columns are included decrypted, so the file must be protected as the data itself. Docs/learn do not document stack export/import
  evidence: componentStoresNotCopied entries as listed; stress-03 export never landed at all
  repro: add InvenTree or Medusa, create data, export, inspect the copy
  buyer_impact: a business whose inventory lives in InvenTree or orders in Medusa cannot back up or migrate that data through stack export today
  suggested_fix: per-component export completeness matrix in docs and in the export dialog; copy-out path for system-of-record stores

- id: VIR-013
  severity: S1
  area: component-store isolation, cross-user access (UNPROVEN, not a confirmed vulnerability)
  tested: what is proven so far only: per-stack database, per-stack keys reporting other stacks as not found (404), flags isolated per stack (getFlag in another stack returned 404 "Flag 'stress-flag' was not found")
  expected: proof that component stores cannot leak across stacks/workspaces, deliberately or by accident
  actual: not proven for component stores. If Nakama/InvenTree/cache/search/ntfy and similar are shared services separated only by namespace, topic, or key naming, cross-user access is possible in principle (same cache key, predictable ntfy topic, guessed document/file IDs, search leakage). No claim is made that ViRit is vulnerable; the claim is unproven and must be tested
  evidence: isolation proven for tables/keys/flags only
  repro: canary tests across two stacks/workspaces: tables, files, search, cache, documents, flags, queues/locks, ntfy topics, Nakama/InvenTree/Medusa tenancy
  buyer_impact: first question any IT department or investor asks; currently unanswerable with evidence
  suggested_fix: publish tenancy model per stateful component (per-stack instance vs shared plus namespace), encryption, deletion propagation into stores, deletion receipt

### Theme: Catalog, counts, duplicates

- id: VIR-014
  severity: S2
  area: catalog honesty, counts
  tested: catalog claims vs counted entries vs full-stack report
  expected: numbers reconcile
  actual: claimed 289 operations, all-components stack reports 290. Category counts sum to 99, not 92 (multi-tagged, presented like a partition). All 14 bundles = 54 components/172 operations covering only about 53 unique components; 24 components are in no bundle and nothing says which
  evidence: "289 vs 290"; "99 vs 92"; "24 components in no bundle"
  repro: add all components to one stack, compare operation count to catalog claim
  buyer_impact: buyers and agents cannot trust shelf numbers
  suggested_fix: reconcile counts; label multi-tagging; list bundle coverage gaps

- id: VIR-015
  severity: S2
  area: duplicates and discovery
  tested: catalog browsing and search; Field Service component discovery
  expected: one offering per name; search finds by purpose
  actual: two offerings both named "Money Arithmetic" (11 ops and 5 ops), labels appear swapped between Catalog and Assistant. Apprise listed twice in Messaging. HTML to PDF in two areas. Three search offerings, three email routes, three push routes with no guidance on which to pick. Catalog search matches description text broadly ("pass" and "login" return Push notifications, Make a PDF, Card payments); exact phrase "PDF Builder" still returns multiple needs. Field Service: catalog searches "geocoding routing" and "queue jobs" returned nothing despite geo existing (found via "geo")
  evidence: duplicates and empty searches as listed
  repro: search catalog for "pass", "geocoding routing", "queue jobs"
  buyer_impact: wrong-component selection, agent and human alike
  suggested_fix: unique names, canonical IDs, "which one" guidance, purpose-based discovery vocabulary

### Theme: Notifications and external services

- id: VIR-016
  severity: S2
  area: ntfy push delivery proof
  tested: publish to invented topic in stress test and Field Service; recent-messages check
  expected: delivery confirmation, or privacy stronger than topic secrecy
  actual: publish succeeds (1,763ms stress; 2,351ms Field Service, unicode/emoji fine) with ID returned; recent proves server storage only, not device delivery. Privacy is only topic secrecy. Dec 6 finding, still true. Web Push VAPID keys generate fine; send not attempted
  evidence: "publish to invented topic succeeds, no delivery confirmation"
  repro: publish to a new topic, look for any delivery proof
  buyer_impact: notifications may reach nobody while the program reports success
  suggested_fix: device registration and delivery receipts, or explicit "unproven delivery" labeling in UI/docs

- id: VIR-017
  severity: S2
  area: external-config components, sandbox question
  tested: Stripe, Resend, SMTP, Twilio, Apprise, Your PostgreSQL without credentials
  expected: clear config errors, nothing sent; sandbox path documented
  actual: config errors are good and fast (492ms batch, nothing sent). Exact messages: SMTP "Email is not configured for this stack. Add the SMTP settings (host, username, password) in this stack's service configuration, then try again." Resend "Resend is not configured for this stack. Add the Resend API key in this stack's service configuration, then try again." Apprise "Notifications are not configured for this stack. Add the notification service URLs in this stack's service configuration, then try again." Twilio "SMS is not configured for this stack. Add the Twilio account SID, auth token and sender number in this stack's service configuration, then try again." Open question: sandbox mode exists for Stripe/Resend; intended test path, on by default for test stacks? Left off in both Dec 6 and Dec 17 testing
  evidence: exact messages above
  repro: call any of the six unconfigured
  buyer_impact: payments/email untestable without real keys unless sandbox is the intended path
  suggested_fix: document sandbox as the test path; consider default-on for test stacks

### Theme: Billing, usage, limits

- id: VIR-018
  severity: S2
  area: plan card vs effective limits; counters
  tested: Billing and Usage pages before, during, after stress test
  expected: card matches effective limits; counters reconcile
  actual: Studio $79/mo active, renews Jan 6, 2027, test mode, no real charge. Plan card: 30 stacks / 4 services / 1,000,000 calls. Effective: 12 stacks / 2 services / 1,000,000 calls; page attributes lower limits to an installation cap. After stress test: Billing calls 314 of 1,000,000; Usage component calls 193 with 49 failed (25.4%), 12 failed flow runs, "Running now 13 · 0 kept running" against "Services kept running 0 of 2". Numbers may be true under different definitions; nothing reconciles them on the pages
  evidence: "314 vs 193, 49 failed (25.4%)"; "Running now 13 · 0 kept running"
  repro: compare Billing and Usage after any test run
  buyer_impact: buyer reads the card first; unreconciled counters undermine billing trust
  suggested_fix: card shows effective limits; define each counter on-page; reconcile Billing vs Usage

### Theme: Misc correctness (compact entries)

- id: VIR-019
  severity: S1
  area: OCR, Tesseract
  tested: OCR operation in media batch
  expected: OCR runs, or fails on input quality
  actual: broken outright before looking at input; internal filesystem path leaked in error
  evidence: "Error opening data file /app/ocrText/work/tessdata/eng.traineddata"; "Failed loading language 'eng'"; "Tesseract couldn't load any languages!"
  repro: call OCR with any image
  buyer_impact: a listed component does not work at all; path leak is an information-disclosure smell
  suggested_fix: ship eng.traineddata in image; generic parser errors without internal paths

- id: VIR-020
  severity: S2
  area: Tika text extraction
  tested: extractText on "# Heading"
  expected: "# Heading"
  actual: "\# Heading", 14,800ms cold. Dec 6 finding, still broken
  evidence: "# Heading → \\# Heading"
  repro: extract text from markdown with a heading
  buyer_impact: extracted text needs cleanup in every downstream step
  suggested_fix: fix escaping in Tika output handling

- id: VIR-021
  severity: S2
  area: sitemap generation
  tested: buildSitemap with pages:[{url:"not a url"}]
  expected: invalid URL rejected
  actual: XML emitted containing "not a url" (389 bytes). Hostname required but not obvious from operation name
  evidence: "sitemap accepts url \"not a url\", emits XML containing it"
  repro: buildSitemap with an invalid URL
  buyer_impact: invalid sitemaps shipped to search engines silently
  suggested_fix: validate URLs; document hostname requirement in operation description

- id: VIR-022
  severity: S3
  area: Document Converter PDF claim
  tested: convertText to "pdf"
  expected: PDF output, or card says PDF needs another component
  actual: invalid enum; PDF requires PDF Builder or Gotenberg
  evidence: "Value \"pdf\" does not exist in \"DocumentConverterConvertTextTo\" enum. Did you mean the enum value \"pptx\"?"
  repro: convertText with to:"pdf"
  buyer_impact: wasted attempts; misleading shelf card
  suggested_fix: card text states PDF route explicitly

- id: VIR-023
  severity: S2
  area: file-storage path pattern
  tested: put "../escape.txt" and "sp ace/ünïcode 🚀.txt"
  expected: traversal rejected; normal filenames accepted
  actual: both rejected; pattern allows only A-Za-z0-9._/-
  evidence: "path must match pattern \"^[A-Za-z0-9._/-]+$\""
  repro: store a file with a space or unicode in the name
  buyer_impact: normal user filenames fail
  suggested_fix: allow spaces/unicode while keeping traversal rejection

- id: VIR-024
  severity: S3
  area: money rounding, slugify edges
  tested: money add(999999999, 0.001); slugify empty and RTL/emoji input
  expected: documented rounding; empty slug flagged
  actual: add returns 999999999 formatted "$999,999,999.00", sub-cent silently rounded, undocumented. Slugify empty string returns "" silently; "Héllo Wörld 🚀 مرحبا" becomes "hello-world-mrhb" (RTL transliterated, emoji dropped)
  evidence: as listed
  repro: call both with the inputs above
  buyer_impact: silent cent-level and identifier surprises
  suggested_fix: document rounding; warn or error on empty slug

- id: VIR-025
  severity: S3
  area: misleading errors, missing formats
  tested: image inspect on corrupt file; Diagrams diagramType mermaid; Page Metadata with inline HTML; OpenSkill invalid mu/sigma
  expected: accurate errors; common formats supported or stated
  actual: image inspect corrupt error says "Input file is missing" for a file that was provided. Diagrams is graphviz/plantuml only; mermaid rejected at run. Page Metadata requires a URL, no inline HTML, so fake/offline content cannot be tested. OpenSkill error paths look swapped between teams on invalid mu/sigma; string teams and 1-team inputs fail correctly ("Expected [[SkillRatingsRateTeamsItem]]"; "Teams must contain at least 2 teams.")
  evidence: as listed
  repro: corrupt image inspect; diagramType:"mermaid"
  buyer_impact: debugging time burned on wrong error messages
  suggested_fix: accurate parser errors; state format support on cards

- id: VIR-FS-008
  severity: S3
  area: catalog discovery vocabulary (see also VIR-015)
  tested: catalog.search "geocoding routing", "queue jobs" during Field Service build
  expected: geo and queue offerings found
  actual: both searches empty; geo found via "geo"
  evidence: "catalog searches for \"geocoding routing\" and \"queue jobs\" returned nothing"
  repro: catalog.search with those phrases
  buyer_impact: agents conclude capabilities do not exist
  suggested_fix: purpose synonyms in catalog search

- id: VIR-FS-009
  severity: S3
  area: first-call latency spread (see also VIR-003)
  tested: Field Service first calls
  expected: bounded first-call latency
  actual: evidence file put 11.7s; invoice flow 4.5s first run vs 482ms warm; search listIndexes 5.1s first call
  evidence: timings as listed
  repro: first call per component in a fresh stack
  buyer_impact: demo pacing unpredictable
  suggested_fix: pre-warm; publish per-component cold percentiles

## What works / fixed since Dec 6

- PDF output FIXED: PDF Builder and HTML-to-PDF (Gotenberg) produce real PDFs in Playground and flows (869–888 bytes; Gotenberg about 5kB). Dec 6 "no PDF output" is fixed.
- Usage chart FIXED: renders. Checkbox clicks FIXED: toggles and persists.
- Kitchen sink: all 78 components / 290 operations in one stack, bundles and members co-exist, re-adding idempotent, no conflict refusals.
- Chained flows across components completed in all 12 stress stacks.
- Export/import fidelity verified (stress-08): preview with no conflicts, tables/rows/flows/components restored, flow ran all 6 steps, keys/people excluded by design.
- State guards: Field Service illegal complete, pay-before-invoice, and duplicate pay all refused 409 with clear messages.
- Identity: Argon2id hash stored and withheld on read; JWT issue/verify correct with claims (issue 2,250ms cold-ish, verify 318ms); tampered JWT rejected; Casbin dispatcher-assign allowed=true (1,726ms), technician-assign allowed=false (400ms); passkey registration options returned a challenge (2,367ms); TOTP secret issued.
- Validators: invalid email/phone/IBAN rejected; geo latitude 999 rejected with clear schema message ("step step3: Input to geo.distance does not match its schema: /from/1 must be <= 90"); HL7 garbage rejected cleanly; Whisper/scanner/PDF corrupt inputs rejected cleanly ("Invalid data found when processing input", "No barcode found in image", "Failed to load PDF document", "Invalid PDF structure"); OpenSkill string-teams and 1-team rejected clearly; Markdown stripped script tags; CSV formula "=2+2" kept as text; unicode/RTL rows stored fine; file-storage path pattern rejected "../escape.txt".
- Unconfigured services fail fast and clearly and send nothing (exact messages in VIR-017).
- Agent access: build key shapes stacks sub-second warm; build-key boundary refusals are clear 403s; other stacks 404; client key scopes to ticked flows only, no operations; guide/MCP/REST/A2A all answered; CORS allows the browser frontend to call the stack with the client key.
- Stack limit enforced cleanly; flags isolated per stack; email confirmed in Settings.

Dec 6 recheck verdicts, compact: PDF fixed; Usage fixed; checkbox fixed; calendar typed date partially fixed (array works, text date still cannot feed it, Feb 30 accepted); search auto-index still broken; Tika "#" still broken; text-to-boolean still broken; current-time still missing; flag must pre-exist still true; external keys still required (six components); ntfy delivery still unproven; Assistant pill still broken; duplicates/counts still there, now measured; cold starts still there, worse at extremes.

## Field Service program

- Stack: agent-access-test (stk_fraye7hoxvbz), built entirely through the agent API with the build key. Fake data only, no credential components. Pre-existing python-slugify, agent_probe table, probeSlug flow left in place.
- Components (21, all catalog-verified, zero substitutions): python-slugify, password-hasher, auth-tokens, access-control (Casbin), calendar-files, dates, money, pdf-builder, templates, search-engine, cache, flagsmith-flags, qr-generator, file-storage, push-notifications (ntfy), inventory (InvenTree), input-validation, humanize, geo, cron-schedule, ids. Adds 424–844ms each, all ready, none missing config.
- Tables (9): fs_customers, fs_technicians, fs_work_orders, fs_appointments, fs_parts, fs_invoices, fs_payments, fs_notifications, fs_audit.
- Flows (7, state guards via fail+when): fsIntake, fsSchedule, fsStart, fsComplete, fsInvoice, fsPay, fsSearch.
- Seed: CUST-1 Fake Bakery, TECH-1 (Argon2id hash stored, withheld on read), DISP-1, PART-1 filter stock 10 in InvenTree location Fake Van 1 plus fs_parts mirror, search index fs-work-orders, flag fs-new-dispatch enabled.
- Hero journey WO-1001 timings: intake 1,574ms, illegal complete 409 correct, Feb 30 schedule accepted 2,428ms (defect VIR-FS-003), reserve 2 filters inventory 581ms with partStock 8 = mirror 8, start 781ms, evidence file put 11,678ms, QR svg 1,427ms, complete 325ms, illegal pay-before-invoice 409 correct, invoice 4,483ms total $318.98 (labor 190 + parts 99.98 = 289.98, tax 29.00, total 318.98), pay 436ms, duplicate pay 409 correct, search found WO-1001 in 403ms, ntfy publish 2,351ms with message stored server-side.
- Warm journey WO-1002: intake 443ms, schedule 441ms, start 372ms, complete 338ms, invoice 482ms ($159.49), pay 412ms. Flow total about 2.5s.
- Consistency verdicts: money PASS (fs_invoices = work-order total = rendered text = PDF input, $318.98 and $159.49); stock PASS with manual mirror (InvenTree inStock 8 = fs_parts stock 8 after reserving 2 of 10; mirror cannot be maintained inside a flow alone, VIR-006); state machine PASS (illegal transitions 409); search truth FAIL for auto-index, PASS for manually indexed (VIR-010); duplicate intake FAIL (VIR-FS-004); payment amount FAIL silent NULL (VIR-FS-002); dates FAIL Feb 30 with silent shift (VIR-FS-003); notification UNPROVEN (VIR-016); cold starts FAIL S1 (VIR-FS-001).
- Remaining for this program: frontend space sharing by Joel, chaos/security passes, concurrency, export/import of this stack, cold-journey retest after idle, duplicate-code uniqueness and payment-amount binding fixes or workarounds.

## Open questions for Tony

Reproduce verbatim in any summary:

1. Component-store isolation: for each stateful component (Nakama, InvenTree, Medusa, Valkey cache, search, document DB, file store, ntfy), is it a per-stack instance or a shared service separated by namespace/topic/key naming? What prevents one user from accessing another user's component-store data, deliberately or by accident?
2. Export completeness: is there a per-component export completeness matrix? Which components' own-store data cannot be copied out today, and is a copy-out path planned for system-of-record stores (InvenTree inventory, Medusa commerce, Nakama game state)?
3. Deletion propagation: when a stack is deleted, does deletion propagate into every component store, and is there a deletion receipt or proof?
4. Fix order: do you agree with cold starts, silent wrong results, and search/date truth as the first three fix areas? What is your planned order?
5. Sandbox mode for Stripe/Resend: is that the intended way to test payments/email without real keys, and should it be on by default for test stacks?
6. Studio limits: is 12 stacks / 2 services the intended Studio tier, or is the installation cap temporary? The plan card says 30 stacks / 4 services.
7. Search indexing: is auto-index on table insert planned, or is manual indexing the design? If manual, will the schema be documented with a working example?
8. OCR: known broken, or did my stack hit a bad image?
9. Assistant component substitution (Typesense to MiniSearch and similar): should it confirm before swapping, or is name-mapping still being tuned?
10. "Services kept running" vs "Running now": what does each count, and why do Billing calls (314) and Usage component calls (193) differ?
11. Encryption: are component-store data and sensitive columns encrypted at rest, and with what key management?

## Appendix

### Stack inventory (stress test, all deleted after export except as noted)

| # | Stack | ID | Components | Export saved |
|---|---|---|---|---|
| 1 | stress-01-kitchen-sink | stk_qcwdrzuthtpa | 78 (290 ops) | yes, 44,656 bytes |
| 2 | stress-02-identity-security | stk_tlupb7pxmnwd | 14 | yes, 16,901 bytes |
| 3 | stress-03-commerce | stk_7irbbbmidhi5 | 15 | NO — export never landed |
| 4 | stress-04-documents-media | stk_jytspihxixlj | 18 | yes, 12,195 bytes |
| 5 | stress-05-data-search | stk_5xy7uscfbjmx | 16 | yes, 18,182 bytes |
| 6 | stress-06-vehicles-time-place | stk_nwoz75xtxbyv | 17 | yes, 13,796 bytes |
| 7 | stress-07-games-health-business | stk_ralkvvxs6rin | 14 | yes, 16,725 bytes |
| 8 | stress-08-content-web-i18n | stk_1ricrxxiipkn, imported as stk_tkr7rew91m45 | 19 | yes, 11,540 bytes, import verified |
| 9 | stress-09-automation-messaging-media | stk_fu3g777vstlk | 18 | yes, 17,136 bytes |
| 10 | stress-10-validation-security-edge | stk_vmy3cn2lwtxl | 12 | yes, 9,741 bytes |
| 11 | stress-11-extremes-commerce-data | stk_wzadzbw1ikvb | 16 | yes, 21,254 bytes |
| 12 | stress-12-regression-bundle-max | stk_ct831f0tpnxc | 54 (all 14 bundles) | yes, 26,836 bytes |
| - | agent-access-test (remains, holds Field Service) | stk_fraye7hoxvbz | 21 | not exported |

Billing at stress-test end: Stacks 12/12, Services 0/2, Calls 314/1,000,000, test mode. Assistant free messages: 18 of 40 remaining after stress test.

### Coverage numbers

- Shelf: 78 components + 14 bundles = 92 entries; claimed 289 operations, counted 290 in full stack; category counts sum to 99.
- Presence coverage 78/78; execution coverage approximately 55–60 of 78 executed at least once.
- Bundles: all 14 = 54 components / 172 operations, about 53 unique components; 24 components in no bundle.
- External-config components (6): Stripe, Resend, SMTP, Twilio, Apprise, Your PostgreSQL.

### Not verified (no pass/fail claimed)

- About 24MB file-upload cap.
- Nakama, Web Analytics, Document Database CRUD, Typesense proper, Medusa, InvenTree happy paths beyond Field Service stock use, Traccar, Vehicle Data proper, OBD proper, Spreadsheets happy paths.
- FFmpeg probe/convert; HL7 Validation; QR generate-to-scan round-trip and oversized QR; PDF encrypt/decrypt/split; image resize/huge dimensions.
- Flagsmith warm duplicate-create retest; Web Push send (VAPID keys generate OK); Page Metadata success; invalid-locale exact error.
- Component-store cross-user isolation (VIR-013); deletion propagation into stores; chaos/security/concurrency passes on Field Service; export/import of the Field Service stack; cold journey after idle.

---
