# Awesome-New-Hire-State-Reporting

## Top New Hire State Reporting Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Multi-State Compliance, Automated Filing & Self-Hosted HRMS Foundations*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **New Hire State Reporting**. These tools help employers comply with federal and state mandates to report newly hired and rehired employees—typically within 20 days of hire, though some states require 7, 10, or 14 days—to the designated state agency for child support enforcement and income withholding purposes .



**Examples** include Gusto, Rippling, ADP, Paychex, BambooHR, OnPay, QuickBooks Payroll, Greenshades, WorkBright, Zenefits, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has **no dedicated open-source new hire reporting platform**. The gap is structural: new hire reporting is a compliance filing obligation tied to state-specific formats and transmission channels, not a feature that open-source HRMS projects prioritize. **Frappe HR** and **Horilla** provide employee lifecycle and payroll foundations but do not ship state new hire reporting workflows . **HRKit** runs locally with employee records but has no compliance filing module . Organizations needing automated multi-state reporting will not find an open-source replacement—they will find HRMS foundations that require custom development for state transmission.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Key Features & Best For | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[ADP New Hire Reporting](https://www.adp.com/)** | Coverage of all 50 states & 4 territories; automated daily data pulls, pre-transmission error checks, SmartCompliance updates. **Best for:** enterprises wanting automated multi-state reporting. | ~$50–$80/mo base + per-employee fee (RUN Powered by ADP; ~$500/yr for 1-employee setup) | No free tier or self-service free trial; guided product demo & sales consultation only | ~$21.95B annual revenue (~$126B market cap) |
| **[QuickBooks Payroll](https://quickbooks.intuit.com/payroll/)** | Payroll integrated with QuickBooks accounting; new hire reporting included with automated tax calculations and filings. **Best for:** businesses already on QuickBooks. | $50/mo base + $7/employee/mo (Core plan) | 30-day free trial (or introductory promotional discount) | ~$21.45B annual revenue (Intuit) |
| **[Paychex](https://paychex.com/)** | Payroll and HR services with tax filing, withholding calculations, agency communication, and new hire reporting. **Best for:** SMBs and mid-market businesses wanting bundled payroll & compliance. | ~$39–$65/mo base + $5–$8/employee/mo | No self-service free trial; guided product demo (occasional promo months on signup) | ~$6.51B annual revenue (~$38.5B market cap) |
| **[Rippling](https://rippling.com/)** | New hire filing alongside W-2, W-4, and 1099 filing; automated federal, state, and local payroll tax filings. **Best for:** companies wanting HR, payroll, and IT in one unified system. | $8/employee/mo + mandatory monthly platform base fee | No free tier or self-service free trial; guided sales demo only (startup promos for eligible VC-backed startups) | $1B+ ARR (~$16.8B valuation) |
| **[Gusto](https://gusto.com/)** | New hire reporting included in payroll; calculates, files, and pays taxes in all 50 states with automatic state registration. **Best for:** SMBs and mid-sized businesses wanting hands-off compliance. | $49/mo base + $6/person/mo (Simple plan) | No free trial on core payroll tiers; occasional trials on specific HR/time-tracking add-ons | $1B+ TTM revenue (~$9.3B valuation) |
| **[BambooHR](https://bamboohr.com/)** | Onboarding compliance with built-in I-9 and E-Verify workflows (Mitratech); new hire reporting within onboarding/HRIS. **Best for:** SMBs and mid-market companies wanting onboarding + HRIS. | $10/employee/mo (Core plan; $250/mo flat rate for ≤25 employees) | No self-service free trial; guided product demo & walkthroughs via sales | ~$270M–$350M+ est. ARR (private) |
| **[Zenefits](https://www.zenefits.com/)** | HR platform (TriNet Zenefits) with new hire reporting included within payroll and HR compliance workflows. **Best for:** businesses wanting HR and payroll with advisory services. | $8–$10/employee/mo (Essentials, 5-employee min) + $6 PEPM payroll add-on | No self-service free trial or sandbox; guided demo via sales only | $209M acquisition price by TriNet (2022) |
| **[Greenshades](https://www.greenshades.com/)** | Payroll tax filing with approval-before-filing control; submits federal/state filings and new hire reporting after approval. **Best for:** businesses wanting approval control over tax funds. | ~$100–$500/mo est. baseline (quote-based by employee count & modules) | No free tier or self-service free trial; personalized live demo upon request | ~$27.3M est. ARR (private) |
| **[OnPay](https://onpay.com/)** | Full-service payroll automating federal, state, and local tax filings, W-2s, 1099s, and new hire reporting. **Best for:** small businesses wanting transparent pricing. | $49/mo base + $6/active person/mo | 30-day free trial (first month free, full access to payroll runs & HR tools) | ~$10M–$50M est. revenue (~$27M est.; ~$250M–$500M est. valuation) |
| **[WorkBright](https://workbright.com/)** | Paperless, mobile-first I-9 compliance and pre-boarding checklists alongside new hire reporting. **Best for:** high-volume, remote, or seasonal workforces. | ~$9.50/user/mo (Smart I-9 Starter; ~$158–$192+/mo minimum) | Up to 60-day risk-free trial on select packages (activated via sales/demo) | ~$2.5M total funding (early-stage private; revenue undisclosed) |

## Open-Source GitHub Projects



- **[Frappe HR](https://github.com/frappe/hrms)**  

  Open-source HR and payroll platform (GPL-3.0) with **Employee Lifecycle** covering onboarding, promotions, transfers, and exit interviews . **Payroll & Taxation**: salary structures, income tax slabs, standard payroll, additional salaries, and off-cycle payments . **Critical limitation**: **no dedicated new hire state reporting module**—employee records exist but state transmission workflows are not included. **Best for**: organizations wanting an HRMS foundation; new hire reporting requires custom development.



- **[Horilla](https://github.com/horilla/horilla-hr)**  

  Open-source HRMS (LGPL-2.1) covering employee directory, attendance, leave, payroll with allowances and deductions, recruitment, and onboarding . **Critical limitation**: **no new hire state reporting module**—onboarding tracks tasks but does not transmit to state agencies. **Best for**: SMBs wanting a complete HRMS foundation; compliance filing requires custom development.



- **[HRKit](https://pypi.org/project/hrkit/)**  

  Local-first HR app (Python + SQLite, AGPL-3.0) running entirely on the HR person's laptop—**Employees** module covers master record, contact info, salary, manager chain . **Critical limitation**: **no compliance or reporting modules**—no state transmission, no tax filing, no new hire reporting. **Best for**: solo HR practitioners wanting local employee records without infrastructure; not a compliance platform.



### Additional Strong Open-Source Options



- **None identified.** The search results do not surface any open-source project with dedicated new hire state reporting, multi-state transmission, or compliance filing capabilities.



**Frameworks for building custom systems**: **Frappe HR** and **Horilla** provide employee lifecycle foundations with payroll and onboarding—but **no state new hire reporting workflows**. Building a self-hosted compliance system would require: state-specific file format generation, transmission channels (SFTP, API, or web portal), rehire detection logic (60+ day separation or new W-4), multistate employer registration with HHS, and error handling for rejected submissions. **No open-source project provides these capabilities**—new hire reporting is a commercial SaaS and payroll provider function.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Critical scope note**: No production-grade open-source new hire reporting platform exists. **Frappe HR**, **Horilla**, and **HRKit** provide employee records and payroll foundations but **do not include state reporting transmission**—state filing requires custom development or a commercial payroll provider.

- **Federal deadline is 20 days, but states vary**: Federal law requires reporting within 20 days of hire, but **Alabama and Maine require 7 days**, **Georgia and Vermont require 10 days**, **Massachusetts requires 14 days**, and **Iowa requires 15 days** . Verify each state's deadline before configuring any workflow.

- **Rehires must be reported**: A returning employee who was separated for **at least 60 consecutive days** or must complete a new Form W-4 must be reported again . Missing rehires is a common compliance gap.

- **Multistate employers have two options**: Report each employee to the state where they work, or **register with HHS** and send all new hire reports electronically to one state where you have employees . Remote employees must be reported to the state where they work, not the headquarters state.

- **Penalties apply**: States may fine employers up to **$25 per newly hired employee**, or up to **$500** if the employer and employee conspire not to report . Individual states can impose their own fines on top of federal penalties.



---



**Made for HR compliance teams, payroll administrators, and developers evaluating new hire reporting and multi-state compliance infrastructure.**  

Let's be honest about the gap between open-source HRMS foundations and commercial compliance filing platforms.
