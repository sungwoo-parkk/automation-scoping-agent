# Automation Planning Checklist

## 1. Core planning

- [ ] **Process discovery** *(Deep / Light / N/A)*
  Map how the work is done, including exceptions, workarounds and differences between people. Capture volume, frequency and time per case. Standardize an unstable process before automating it.
- [ ] **Problem definition and success criteria** *(Deep / Light / N/A)*
  Define what "done" means and the target metric: hours saved, error rate, turnaround or cost per case. Agree on the threshold that justifies the build.
- [ ] **Baseline metrics** *(Deep / Light / N/A)*
  Measure current performance against those criteria before you build, so the improvement can be proven afterward.
- [ ] **End-user needs and preferences** *(Deep / Light / N/A)*
  Learn how users want to interact with the output, where it fits in their day, and what would make them stop using it.
- [ ] **Non-technical requirements** *(Deep / Light / N/A)*
  Capture deadlines, budget, approvals, business rules and the constraints stakeholders assume but don't state.
- [ ] **Data and inputs** *(Deep / Light / N/A)*
  Identify sources, formats, quality and ownership. Pull a representative sample early, including messy and unstructured cases.
- [ ] **Systems and integration** *(Deep / Light / N/A)*
  Confirm which APIs exist, how authentication works (service accounts, app registrations, scopes), rate limits, vendor terms, and which systems may be replaced soon.
- [ ] **Exception handling and human-in-the-loop** *(Deep / Light / N/A)*
  Define confidence thresholds, escalation paths and who handles the cases the automation can't. Assume some share always needs a human.
- [ ] **Risk, compliance and security** *(Deep / Light / N/A)*
  Identify sensitive data, applicable regulations, retention rules and audit-trail needs. For LLMs, confirm where data goes and the vendor's training and retention terms.
- [ ] **Ownership and support** *(Deep / Light / N/A)*
  Name a post-launch owner and a backup. Plan monitoring, alerting, documentation and runbooks so someone else can fix it or turn it off.
- [ ] **Testing and rollout** *(Deep / Light / N/A)*
  Build a test set from real historical cases with known outcomes. Run in parallel with the manual process before cutover, and set rollback criteria in advance.
- [ ] **Cost and build vs. buy** *(Deep / Light / N/A)*
  Count run costs (tokens, licenses, hosting) and maintenance, not just build time. Check whether an existing platform feature already solves it.
- [ ] **Change management** *(Deep / Light / N/A)*
  Win stakeholder buy-in early, address job-impact concerns honestly, and plan training and communication.

## 2. Minimums for every project

Even a small script gets these four. Each takes minutes and prevents most of the pain later.

- [ ] **Named owner** *(Deep / Light / N/A)*
  One person is accountable for it, with a backup.
- [ ] **Defined failure path** *(Deep / Light / N/A)*
  Decide what happens when it breaks, and who finds out.
- [ ] **Known data footprint** *(Deep / Light / N/A)*
  List what data it reads and writes, and where that data goes.
- [ ] **Off-switch documentation** *(Deep / Light / N/A)*
  Write enough that someone else could understand it and turn it off.

## 3. Long-term risks to watch

- [ ] **Automation bias in review** *(Deep / Light / N/A)*
  Reviewers start rubber-stamping once output is usually right. Show sources beside outputs, spot-check at random, and track how often reviewers change anything.
- [ ] **Silent failures** *(Deep / Light / N/A)*
  Monitor outcomes, not just whether it ran: record counts, expected volumes and output sanity checks.
- [ ] **Upstream fragility** *(Deep / Light / N/A)*
  Scraping, email parsing, report formats and vendor UIs change without notice. Prefer stable interfaces and track which automations depend on brittle ones.
- [ ] **Personal credentials** *(Deep / Light / N/A)*
  Never run automations under one person's account. Use service accounts or app registrations from day one.
- [ ] **Governance and inventory** *(Deep / Light / N/A)*
  Keep a register of every automation, what it touches and who owns it. Learn the approval and change-control process before you build.
- [ ] **Automating the wrong thing** *(Deep / Light / N/A)*
  Ask why a step exists before automating it. Some steps should simply be eliminated.
- [ ] **Realized benefit** *(Deep / Light / N/A)*
  Confirm freed time becomes real throughput or faster turnaround, so the ROI holds up at the next budget request.
- [ ] **Deskilling** *(Deep / Light / N/A)*
  Keep a documented manual fallback for critical processes in case the people who knew them move on.
- [ ] **LLM expectations** *(Deep / Light / N/A)*
  Set expectations early on accuracy, why some cases go to humans, and that tuning continues after launch.
- [ ] **Scope creep** *(Deep / Light / N/A)*
  Decide upfront how new requests are taken in, so a clean tool doesn't become a pile of special cases.
