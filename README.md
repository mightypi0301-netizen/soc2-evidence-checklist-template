# SOC 2 Type I & Type II Evidence Checklist Template

A free, plain-file **SOC 2 evidence tracker** for startups, developers and CTOs preparing for a SOC 2 Type I or Type II examination. No GRC platform required: use a spreadsheet, Markdown and an organized evidence folder.

- ✅ 26-row auditor evidence tracker mapped to the Trust Services common criteria **CC1–CC9** (CSV, opens in Excel, Google Sheets or Numbers)
- ✅ Practical **8-week SOC 2 prep roadmap** for Type I and Type II
- ✅ GitHub **issue template** for tracking auditor evidence requests (PBC list items)
- ✅ MIT licensed, private-repo friendly, nothing to install

> **Disclaimer:** This repository is an operational readiness template. It is **not** a CPA audit opinion, a SOC 2 attestation or report, or legal advice. SOC 2 examinations are performed by independent licensed CPA firms, which determine scope, evidence requests, testing and the examination outcome. Criteria descriptions here are plain-language summaries, not AICPA text.

## Use this template

1. Click **Use this template** → **Create a new repository** (choose **Private** if your evidence locations are sensitive).
2. Open [`checklists/cc1-cc9-evidence-checklist.csv`](checklists/cc1-cc9-evidence-checklist.csv) in a spreadsheet and fill in `owner`, `status` and `evidence_link` for each row.
3. Follow the [`checklists/audit-readiness-roadmap.md`](checklists/audit-readiness-roadmap.md) week by week.
4. For every item on your auditor's evidence request list, open a new issue from the **Auditor evidence request** template and assign an owner and due date.
5. Store evidence in access-controlled folders (for example one folder per criteria group, with sub-folders per period for Type II) and link it from the CSV.

Suggested status values: `Not started` · `In progress` · `Evidence collected` · `Reviewed` · `N/A`.

## SOC 2 Type I vs Type II in one minute

| | Type I | Type II |
| --- | --- | --- |
| What is examined | Whether controls are suitably **designed and implemented** | Design and implementation **plus operating effectiveness** |
| Time span | A specific **point in time** (the as-of date) | A **period of time** (the observation window, often a few months for a first report) |
| Typical evidence | Approved policies, procedures, configuration settings, system description | Everything for Type I, **plus** recurring dated records across the window (access reviews, change approvals, scans, alert triage, training, restore tests, vendor reviews) |
| Typical buyer expectation | Often accepted as an early milestone | Often requested by enterprise customers |

## CC1–CC9 summary

| Criteria | Focus | Common evidence artifacts | Type II recurring evidence |
| --- | --- | --- | --- |
| CC1 | Control environment: integrity, oversight, structure, competence, accountability | Code of conduct, org chart, role descriptions, background check and confidentiality records | Onboarding records, signed acknowledgements, oversight meeting notes |
| CC2 | Communication and information | Policy communication records, training materials, internal announcements | Training completion and policy acknowledgement records |
| CC3 | Risk assessment | Risk assessment methodology, risk register, fraud risk considerations | Periodic risk review records, updated registers |
| CC4 | Monitoring activities | Internal reviews, control evaluations, deficiency tracking | Periodic review results, corrective action log |
| CC5 | Control activities | Procedures that implement policies, segregation of duties | Procedure execution and review records |
| CC6 | Logical and physical access controls | MFA settings, access approvals, access listings, encryption settings, endpoint management, network rules | Quarterly access reviews, onboarding/offboarding tickets, access changes |
| CC7 | System operations: monitoring, vulnerabilities, incidents, recovery | Logging and alert configuration, vulnerability scans, IR plan, backup configuration | Alert triage, scan remediation, incident records, tabletop and restore tests |
| CC8 | Change management | Change procedure, branch protection, review and approval requirements | Sampled pull requests with approvals, deployments, emergency changes |
| CC9 | Risk mitigation, including vendor and business disruption risk | Vendor inventory and reviews, BC/DR plans, risk transfer decisions | Vendor reviews during the period, BC/DR test results |

The Security category (CC1–CC9) is required. Availability, Confidentiality, Processing Integrity and Privacy are optional categories you may add to scope with your CPA firm.

## Free interactive tools

- 🧮 [SOC 2 Readiness Score Calculator](https://mightypi0301-netizen.github.io/trustsheet/soc2-readiness-score-calculator.html): 15 questions → instant Type I / Type II readiness score and prioritized gaps (runs in your browser)
- 📋 [SOC 2 Type I & Type II Evidence Checklist (interactive)](https://mightypi0301-netizen.github.io/trustsheet/soc2-type-1-type-2-evidence-checklist.html)
- 🧾 [SOC 2 Security Questionnaire Answers](https://mightypi0301-netizen.github.io/trustsheet/soc2-security-questionnaire-answers.html)
- 🛠️ [TrustSheet Workbench](https://mightypi0301-netizen.github.io/trustsheet/workbench.html): free, local-first browser tool that drafts security questionnaire answers from a 10-control sample library, with a citation on every answer

## Skip the blank page: SOC 2 Fast-Track Evidence & Policy Pack

If you would rather start from ready-made documents, the **SOC 2 Fast-Track Evidence & Policy Pack** includes 62 editable operational templates (policies, registers, evidence records, checklists, procedures, playbooks and audit documents), a master gap assessment workbook and an offline readiness workbench. One-time purchase, runs offline.

| Edition | Best for | Price | Link |
| --- | --- | --- | --- |
| Solo & Startup | One company preparing for its first SOC 2 | $149 one-time | [Get Solo & Startup](https://mightybyte.gumroad.com/l/soc2-fast-track-solo) |
| Team, vCISO & Agency | Teams and advisors preparing multiple clients | $349 one-time | [Get Team, vCISO & Agency](https://mightybyte.gumroad.com/l/soc2-fast-track-team) |

## Repository layout

```
.
├── README.md
├── LICENSE
├── checklists/
│   ├── cc1-cc9-evidence-checklist.csv
│   └── audit-readiness-roadmap.md
└── .github/
    └── ISSUE_TEMPLATE/
        └── evidence-request.md
```

## Contributing

Issues and pull requests that improve clarity or add generally applicable evidence examples are welcome. Please do not commit confidential company evidence to a public repository.

## License

[MIT](LICENSE) © 2026 MightyByte. Operational templates only; not a CPA audit opinion, SOC 2 attestation or legal advice.
