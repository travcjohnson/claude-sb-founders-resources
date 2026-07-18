# AI-Native Ladder — How It Translates Into Every Department

## Engineering (the reference implementation)
1: One dev pairs with one agent, reviews every diff.
2: Each dev runs 5–10 worktree-isolated agents; tests/build/lint/e2e/security scan gate output; humans review final diffs; the maintenance backlog shrinks.
3: Maintenance runs itself — dependency upgrades, flaky-test fixes, small bugs auto-PR'd continuously; retros ask what context the model was missing.
4: Migrations and feature streams are workflows you kick off and check on; fleets run via the Agent SDK.
Verification: build + tests + lint + typecheck + e2e + security scan. Wedge queue: bugs, flaky tests, dependency upgrades. Stays human: architecture, irreversible production changes.

## Product
1: PRD drafts, research summaries, competitor notes on demand.
2: PM orchestrates parallel user-interview synthesis, competitor teardowns, spec variants, and working prototypes; every claim must cite source data.
3: The feedback firehose is auto-triaged into weekly insight briefs; prototypes are auto-built for every concept; specs stay synced to what actually shipped.
4: "Explore pricing-page friction" spawns research→prototype→test workflows; PM steers by intent.
Verification: source-linked citations to real user data; design-system conformance. Wedge queue: the unread-feedback mountain. Stays human: roadmap bets and tradeoff calls.

## Data & Analytics
1: SQL help, chart drafts, ad-hoc analysis assistance.
2: Parallel dashboard builds and pipeline migrations with dbt-style data tests as the gate.
3: Pipelines self-monitor; schema drift auto-fixed; routine stakeholder questions answered from the semantic layer.
4: Leaders ask questions in plain language; fleets return vetted analyses; analysts curate the semantic layer like a codebase.
Verification: data tests, freshness SLAs, tie-outs to source. Wedge queue: the dashboard-request queue. Stays human: metric definitions, causal claims behind big decisions.

## Sales
1: Call prep, email drafts, meeting summaries.
2: One rep runs parallel account research and personalized outreach across an entire segment; CRM-hygiene and claim-accuracy checks run before anything sends.
3: Agents watch the pipeline — pre-meeting briefs appear automatically, calls log themselves, at-risk deals get flagged, renewal drafts are ready before the rep asks.
4: The long tail of accounts is nurtured autonomously within guardrails; humans steer segment strategy and show up to close.
Verification: CRM field validation, factual grounding against account data, messaging compliance. Wedge queue: the untouched long-tail lead list; stale CRM. Stays human: negotiation, pricing exceptions, the relationship.

## Marketing
1: Copy drafts, campaign briefs, social variants.
2: Variant factories gated by a brand CLAUDE.md that lints tone, claims, and style; parallel SEO refreshes and localizations.
3: Competitor moves auto-briefed; content refreshes trigger on rank drops; campaign post-mortems write themselves.
4: "Launch in DACH" is an intent — a workflow produces research→assets→localization→QA; humans review exceptions and brand-critical pieces.
Verification: brand-lint, legal/claims gates, performance thresholds. Wedge queue: the SEO/content-refresh backlog. Stays human: brand strategy, flagship launches.

## Customer Support / Success
1: Agents draft replies; humans send them.
2: A lead orchestrates KB rewrites, macro updates, and backlog triage in parallel, gated by policy-conformance checks.
3: Tier-1 resolves end-to-end within CSAT and policy guardrails; the KB updates itself from resolutions; humans get the exceptions.
4: Support becomes a feedback engine — recurring issues auto-file reproduced bugs and draft fixes straight into engineering's loops.
Verification: policy conformance, CSAT gates, escalation triggers. Wedge queue: ticket backlog + KB rot. Stays human: high-stakes customers, refunds past thresholds.

## Finance & Accounting
1: Variance-analysis drafts, reconciliation help, memo writing.
2: The close runs as parallel agent work — reconciliations, accruals, flux analysis — each tying out to source systems before a human sees it.
3: Continuous close: anomaly monitors run daily; the board pack drafts itself from live numbers.
4: Exception-only close; scenario models on demand; a full audit trail on everything.
Verification: tie-outs to source systems, materiality thresholds, immutable audit logs. Wedge queue: the reconciliation backlog / close cycle time. Stays human: judgments, estimates, disclosures, attestations.

## Legal & Compliance
1: Contract summaries, first-draft clauses, research memos.
2: An entire contract stack reviewed in parallel against the playbook, with clause-level conformance checks.
3: Inbound NDAs and standard MSAs auto-redlined within the playbook; deviations flagged; the obligations database maintains itself.
4: Self-serve legal for routine agreements; counsel maintains the playbook the way engineers maintain code.
Verification: playbook conformance, deviation detection, privilege handling. Wedge queue: the NDA/contract review queue. Stays human: novel terms, disputes, anything involving a regulator.

## People / HR
1: JD drafts, policy Q&A, survey summaries.
2: Parallel interview-note synthesis, onboarding-doc generation, engagement-survey analysis — gated by bias/EEO and PII lint.
3: Onboarding runs as a workflow; the handbook answers questions itself; interview logistics are proactive.
4: "Open five reqs in EMEA" spins up sourcing, screening prep, and scheduling; humans make every people decision.
Verification: bias/EEO checks, PII handling, policy conformance. Wedge queue: policy Q&A load + onboarding checklist sprawl. Stays human: hiring, compensation, and performance decisions — permanently and by policy.

## IT & Security
1: Ticket assistance, script drafting, log analysis help.
2: Patch and config batches run in parallel behind change gates.
3: SOC triage automated; access reviews run on schedule; runbook remediations auto-execute with rollback plans.
4: Self-healing infrastructure within change management; humans command incidents.
Verification: change gates, canary deploys, rollback plans. Wedge queue: the patch/access-review backlog. Stays human: production-critical approvals, incident command.

## Operations & Procurement
1: Vendor research, PO drafting, process documentation.
2: Parallel vendor comparisons and contract-vs-invoice reconciliation with three-way-match checks.
3: Spend anomalies flagged continuously; renewals surface with negotiation briefs attached.
4: Procurement loops run to policy; humans handle strategic vendors.
Verification: three-way match, policy thresholds. Wedge queue: invoice-reconciliation and renewal backlog. Stays human: strategic vendor relationships.
