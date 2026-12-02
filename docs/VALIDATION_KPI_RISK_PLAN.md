# Validation, KPIs & Risk Plan

## 1. Biggest assumptions to validate

A1. Homeowner wants an independent benchmark, not only free marketplace quotes.
A2. User will upload contractor quote if privacy/value proposition is clear.
A3. We can normalize Serbian quote formats with acceptable manual correction.
A4. Local actual-price dataset can reach useful density.
A5. User will return during renovation to track commitments/changes.
A6. Contractor/retailer monetization can coexist with perceived neutrality.

## 2. Pre-code validation

### Experiment 1 — Manual Decision Report
Collect 20+ anonymized offers from recent renovations. Manually produce our ideal report.
Measure:
- would user have changed decision?
- most valuable section;
- willingness to upload quote;
- willingness to pay a one-time small fee.

### Experiment 2 — Scope Builder prototype
Clickable bathroom flow. Target: user can complete without knowing construction jargon.

### Experiment 3 — Contractor interview
Ask what causes bad leads and disputes. Validate whether standardized scope makes leads more attractive.

### Experiment 4 — Data bootstrap
Test how many quote rows map cleanly to taxonomy and what percentage remain ambiguous.

## 3. Product KPIs

### Acquisition
- organic impressions/clicks;
- landing → scope start;
- calculator completion.

### Decision value
- quote upload rate;
- quote extraction completion;
- correction rate per line;
- second quote upload rate;
- compare report views;
- clarification checklist usage/export.

### Project control
- accepted quote imported to committed budget;
- invoice/payment entries;
- change orders created;
- 30-day project return rate;
- completed project confirmation.

### Data flywheel
- verified observations/month;
- % Tier A/B evidence;
- work-item benchmark coverage;
- city coverage;
- median benchmark age;
- N distribution;
- number of user corrections to normalized mappings.

### Business
- paid project conversion;
- revenue / 1,000 qualified sessions;
- lead acceptance rate;
- revenue per qualified lead;
- CAC only after paid acquisition begins.

## 4. Quality gates

### Benchmark publish rule
No „local market range“ unless:
- minimum N threshold is met;
- dispersion is within defined bounds or clearly flagged;
- evidence mix is acceptable;
- data is fresh enough.

Otherwise fallback to broader geography and show lower confidence.

### Quote AI release rule
Before release:
- regression dataset covers common scanned/native PDF formats;
- critical amounts/units are validated;
- low-confidence lines are surfaced;
- user can correct before final report.

## 5. Legal/product safety risks

### Personal data
Quotes can contain names, phones, addresses and business identifiers. Follow Serbian data-protection obligations and minimize collection. [S14]

### Consumer-service workflow
Consumer law regulates additional works and notification where service price is significantly higher than reasonably expected. [S13] Product should help document consent, but not claim to provide legal advice.

### Engineering/safety
Do not calculate structural adequacy, electrical safety certification, gas work safety or other licensed engineering judgments as a consumer estimate. Route to qualified professional.

### Reviews/defamation
Avoid unverified accusations. Quote comparison describes document/scope. Contractor reviews require moderation and verified-job status where possible.

## 6. Competitive risks

### Ne Radi Sam / Daibau add our features
Mitigation: focus on independent benchmark/data quality and integrations; data flywheel before marketplace expansion.

### HouseLog localizes to Serbia
Mitigation: local price dataset, SEO acquisition, actuals, material/contractor ecosystem.

### ChatGPT/AI improves
Mitigation: product owns local structured data, document lifecycle and project state. AI becomes interface/client, not the moat.

## 7. Kill/pivot criteria

Consider pivot if after validation:
- users do not upload quote even when report is free;
- quote formats are too unstructured to normalize affordably;
- actual-price contribution remains near zero;
- SEO intent is dominated purely by „give me a phone number“ marketplace behavior;
- data confidence cannot be made transparent enough.

Possible pivots:
- B2B quote-normalization tool for designers/property managers;
- data/API layer for existing marketplaces;
- pure quote-checker without long-term project control.

## 8. Success gates before marketplace

Do NOT build own broad contractor marketplace until:
- decision layer has meaningful organic/direct usage;
- users generate standardized scopes;
- at least one city/trade has useful benchmark density;
- quote upload/compare is used repeatedly;
- qualified leads can be manually matched successfully.

## 9. 2026-09-24 promotion gates

### Gate R0 — data comparability
Pass candidate:
- 30–50 real bathroom documents;
- >=80% economically material value normalized medium/high confidence;
- <=20 min median manual cleanup after taxonomy stabilizes;
- evidence from more than one acquisition/source channel.

### Gate R0-D — decision value
Pass candidate:
- 5–10 manual reports;
- >=60% users discover a material new omission/difference;
- >=40% repeat-use intent;
- >=3 credible willingness-to-pay signals.

If R0-D fails, do not build project-control breadth.

### Gate R1 — public estimate
Pass candidate:
- completion rate sufficient to collect structured scope (target >=40% from qualified starts);
- users understand range/confidence, not a fake precise price;
- no major systematic error in golden fixtures/manual review.

### Gate R2 — quote extraction
Release to users only when economically material line items are extracted/mapped reliably on a held-out real-document set. Measure value-weighted accuracy, not only row count.

### Gate R3 — benchmark publication
Require minimum sample/evidence criteria by work item/location. If not met, show wider/older/lower-confidence context transparently or suppress the precise local number.

## 10. New opportunity experiments

### Post-purchase readiness
Interview 10 recent apartment buyers and 5 buyer agents/agencies. Test whether renovation-adjusted acquisition cost changes purchase/renovation decisions.

### Professional report channel
Give 3–5 architects/designers a manual branded Decision Report workflow. Measure whether it saves explanation/admin time and whether they would pay per report/project.

### Financing readiness
Interview at least 2 authorized professionals and 2 lending/broker stakeholders before building any “bank-ready” feature. Validate exact document boundaries.

### Energy-subsidy context
No generic feature until official data freshness can be maintained cheaply. Prefer official deep-links over copied eligibility logic.

## 11. Additional kill signals

Narrow/pivot if:
- benchmark data remains too sparse after a focused city/trade collection effort;
- the majority of useful value comes from human expert interpretation that cannot be standardized;
- users want contractor discovery but do not value independent quote analysis;
- privacy/consent makes actual-data contribution impractical;
- partner monetization pressures the benchmark toward sponsored outcomes.

## 11. 2026-12-01 — 30-day buyer-first experiments (candidate thresholds, not results)

R0-B (managers): 10 qualified interviews across distinct organizers where possible. Ask about last actual roof/facade/lift/maintenance comparison, projects/buildings, chooser/payer, offer requirements, existing software, assembly workflow, disputes, time/budget. Obtain 3 anonymized quote sets, produce 3 manual comparison packs and observe decision feedback. Probe RSD 2,000/5,000 per report or RSD 5,000/12,000 monthly (hypotheses only). Continue if >=3 recurring cases, >=2 organizers submit documents and use/schedule second report, >=1 paid or signed invoice-ready pilot. Stop/pivot if authority, access, trust or unit economics fail.

R0-W (windows): 10 real offers from >=3 suppliers/channels, permission for anonymized use. Capture dimensions/count/opening, frame/profile, glass composition, Uw vs Ug, hardware, sealing, installation/removal, finishing, shutters, delivery, VAT/warranty, official call eligibility. Candidate >=80% material-value mapping medium/high confidence, <=20 min median cleanup after stabilization; measure critical omission false positives/clarification response; compare to bathroom. Separate offer/accepted/invoice/paid evidence. Screening only, not R0 replacement or benchmark release.

R0-C (contractors): 5 registered contractors, last change/dispute/payment workflow; 2 real cases of versioned scope/additional-work clarification by manual report. Compare Viber/phone baseline, payer and repeat frequency. No actual payment processing or consent compliance claim. Counsel before live digital authorization. Optional 3 diaspora owners test milestone/photo checklist and paid independent review; photos are not quality certification.

Subsidy: 2 municipal programme operators/authorized installers to clarify process and actual gap; no fraud inference or public buyer assumed. Portal: 2 buyer agents test manual readiness report, no integration. Manual link/opted-in messaging; bot only after cost/consent proof.

Capture role/authority (pseudonym), dated incident, baseline, permissions, report, decision change, time/cost-to-serve, price offered, commitment, disconfirming evidence. No invented data or public PII. Day 30 CONTINUE / ADJUST / STOP by repeat paid demand, normalization cost, decision value and acquisition friction. Existing R0 gates remain intact pending explicit reviewed amendment. No production MVP authorization.

### Second-pass experiment amendments (2026-12-01; supersede price anchors as first test, not R0 gates)

R0-B: add incumbent kill-check (S41–S42) before any UI build. Ask 10 managers for last comparable project, existing software and price actually paid, who authorized expenditure, original redacted offers, work to reconcile scope, decision timeline and disputes. Try three actual decision packs with manager/assembly. Start at RSD 1,500–3,000 per standard report, not recurring subscription; RSD 5,000+ only for complex scoped work with cost-to-serve disclosed and any required specialist separately priced. Portfolio test RSD 2,000–3,000/month only after demonstrated repeat use and clear limits; compare existing RSD 2,699/30-building full platform. All prices HYPOTHESIS, not validated; prior higher anchors reserved for demonstrated high-value cases. If no paid/contracted pilot after 10 qualified interviews and 3 genuine reports, or existing software meets need, stop standalone B1. Track recipient decision change, actual paid commitment, median analyst time and gross contribution. At RSD 1,500 and 1h manual work the revenue ceiling before costs/tax is RSD 1,500/h; if not sustainable, narrow scope or price higher, don't automate a loss.

R0-W: compare 10 windows quotes with bathroom R0 by economically weighted mapping, median cleanup, material omission errors and decision value; no market range from ten quotes. Ask for existing manufacturer calculator outputs and installed-price breakdown; validate quotes vs actuals separately. Use manual Excel/PDF; no integrations.

R0-C/B5: ask last actual unpaid/changed work, amount, evidence used, who paid, existing app/inspection provider; propose a scoped report or versioned paper clarification, no payment escrow or approval guarantee. Do not count informal interviews as legal validation.

Single-founder capacity envelope (HYPOTHESIS, subject to availability): combined AgentsWatch + Renovation + counsel research 8–10h/week, no parallel feature development. Days 1–30: interviews, 3 comparison packs, windows screening, small benchmark and supplier/client receipt discovery; cash ceiling EUR 150 excluding separately approved counsel. Days 31–60: repeat only paid/decision-changing cases; compare actual hours, direct costs, acquisition and repeat use; no production approval. Days 61–90: continue one strongest paid/repeat lane only if relevant existing gates pass; otherwise adjust/stop and record negative evidence. No paid marketing, new bot, dashboard, shared engine or speculative data collection. Record actual outcomes, not planned counts.
