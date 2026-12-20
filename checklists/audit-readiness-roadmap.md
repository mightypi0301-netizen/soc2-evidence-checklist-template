# 8-Week SOC 2 Audit Readiness Roadmap

A practical preparation checklist for a first **SOC 2 Type I** or the start of a **Type II** observation window. Adjust timing with your CPA firm. Track evidence in [`cc1-cc9-evidence-checklist.csv`](cc1-cc9-evidence-checklist.csv).

> **Disclaimer:** Operational readiness template only. Not a CPA audit opinion, a SOC 2 attestation or report, or legal advice. Your CPA firm sets scope, timing and evidence requirements.

## Week 1: Scope and ownership
- [ ] Decide Type I, Type II, or Type I followed by Type II
- [ ] Choose the Trust Services Categories in scope (Security is required)
- [ ] List in-scope products, infrastructure, data, people and subservice organizations
- [ ] Name a program owner and a backup; agree a target as-of date or observation window
- [ ] Short-list or engage a CPA firm and ask for their evidence request list format
- [ ] Get a baseline with the free [SOC 2 Readiness Score Calculator](https://mightypi0301-netizen.github.io/trustsheet/soc2-readiness-score-calculator.html)

## Week 2: System description and governance (CC1, CC2)
- [ ] Draft the system description: services, infrastructure, software, people, data, boundaries
- [ ] Document and approve core security policies; record approval dates
- [ ] Publish an org chart and role descriptions with security responsibilities
- [ ] Confirm background checks (where permitted) and signed confidentiality agreements
- [ ] Set up the evidence folder structure (one folder per criteria group)

## Week 3: Risk assessment and monitoring (CC3, CC4)
- [ ] Run a documented risk assessment covering security, fraud and significant change
- [ ] Build a risk register with owner, likelihood, impact and treatment for each risk
- [ ] Schedule periodic risk reviews and control evaluations
- [ ] Open a corrective action log for deficiencies

## Week 4: Access control (CC5, CC6)
- [ ] Enforce MFA on production, cloud consoles, the identity provider and code repositories; export settings
- [ ] Document access request and approval flow; keep a role / permission matrix
- [ ] Reconcile the employee list against active accounts; remove stale access
- [ ] Write an offboarding checklist and keep removal timestamps
- [ ] Schedule user access reviews and define who signs off
- [ ] Confirm encryption in transit and at rest, and key management access controls
- [ ] Confirm endpoint management (disk encryption, screen lock, updates, endpoint protection)
- [ ] Review firewall / security group rules and remote access configuration

## Week 5: Operations, incidents and change (CC7, CC8)
- [ ] Centralize logs, set retention, define alert rules and who triages them
- [ ] Schedule vulnerability scans and define remediation SLAs by severity
- [ ] Plan or complete a penetration test
- [ ] Approve an incident response plan and run a tabletop exercise
- [ ] Confirm automated, protected backups; run and record a restore test and a DR test
- [ ] Enforce change management: branch protection, pull request review and approval, deployment records
- [ ] Define how emergency changes are documented and reviewed afterwards

## Week 6: Vendors, continuity and people (CC9, CC2)
- [ ] Inventory critical vendors and subprocessors with owners
- [ ] Collect vendor SOC 2 reports or questionnaires and record reviews
- [ ] Document business continuity and vendor dependency risks
- [ ] Complete security awareness training and keep completion records
- [ ] Communicate policies and incident reporting steps to staff

## Week 7: Evidence dry run
- [ ] Walk every row of the evidence tracker; mark gaps and assign owners and dates
- [ ] Check each artifact shows a date, system name and scope
- [ ] For Type II: confirm recurring controls have dated records for each occurrence since the window opened
- [ ] Open an issue for each open auditor evidence request using the **Auditor evidence request** template
- [ ] Build an evidence room index mapping each request to its file location

## Week 8: Readiness review and kickoff
- [ ] Review the tracker with leadership; sign off on remaining gaps and dates
- [ ] Confirm scope, report type and timeline with the CPA firm
- [ ] Share the evidence room index and assign response owners
- [ ] For Type II: start or confirm the observation window and keep the evidence calendar running

## Type II: keep it running during the window
- [ ] Collect recurring evidence on schedule (access reviews, scans, alert triage, change approvals)
- [ ] Record onboarding and offboarding events as they happen
- [ ] Keep training, vendor review, tabletop and restore test records dated
- [ ] Log changes to scope, systems or key personnel

## Common causes of delays
- Unclear scope or system boundary
- Policies that exist but are not approved or current
- Missing recurring evidence for Type II
- Offboarding gaps (accounts still active after people leave)
- Evidence without dates or context
- Evidence requests without an owner
- Unreviewed critical vendors
- Backups or DR plans never tested

---

Want ready-made policies, registers and evidence templates instead of starting from scratch? See the [SOC 2 Fast-Track Evidence & Policy Pack, Solo & Startup ($149)](https://mightybyte.gumroad.com/l/soc2-fast-track-solo) or [Team, vCISO & Agency ($349)](https://mightybyte.gumroad.com/l/soc2-fast-track-team). Operational templates, not an attestation.
