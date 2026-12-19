# Awesome-New-Hire-State-Reporting

# Top New Hire State Reporting Ecosystem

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

- **[ADP New Hire Reporting](https://www.adp.com/)**  
  **Complete coverage of all 50 states and four territories**—supports new hires, employees moving to another state, and rehires . **Automated daily data pulls** from HR and payroll systems; **pre-transmission error checks** show what to fix in your system of record . **State regulation updates** handled automatically by ADP SmartCompliance . **Real-time visibility** through the SmartCompliance portal . **Best for**: enterprises wanting comprehensive, automated multi-state reporting with error checking before transmission.

- **[Rippling](https://www.rippling.com/)**  
  **New hire filing** included alongside W-2, W-4, and 1099 filing—automatically calculates and files payroll taxes with the right federal, state, and local agencies . **Pricing**: starting at **$12 per user per month plus a $35 per month base fee** . **Best for**: companies wanting new hire reporting bundled with payroll, HR, and IT in one unified system.

- **[Gusto](https://gusto.com/)**  
  **New hire reporting** included in payroll—automatically calculates, files, and pays federal, state, and local taxes in all 50 states . When expanding to a new state, Gusto handles registration and ongoing filings automatically. **Best for**: SMBs and mid-sized businesses wanting hands-off multi-state compliance.

- **[BambooHR](https://www.bamboohr.com/)**  
  **Onboarding compliance** with built-in **I-9 and E-Verify workflows** powered by Mitratech—submits forms instantly, flags issues early, keeps records secure. New hire reporting included within the onboarding packet and HRIS workflow. **Best for**: SMBs and mid-market companies wanting onboarding bundled with HRIS and compliance.

- **[Paychex](https://www.paychex.com/)**  
  Payroll and HR services with **tax filing, withholding calculations, and agency communication**—new hire reporting included within payroll service tiers. **Best for**: SMBs and mid-market businesses wanting bundled payroll and compliance.

- **[OnPay](https://onpay.com/)**  
  Full-service payroll starting at **$49/month + $6 per employee**—**automates federal, state, and local tax filings and payments**; includes W-2s, 1099s, and year-end filings. **Best for**: small businesses wanting transparent pricing with automated tax filing and new hire reporting.

- **[QuickBooks Payroll](https://quickbooks.intuit.com/payroll/)**  
  Payroll integrated with QuickBooks accounting—**new hire reporting** included with automated tax calculations and filings. **Best for**: businesses already on QuickBooks wanting payroll that syncs with their books.

- **[Greenshades](https://www.greenshades.com/)**  
  Payroll tax filing with **approval-before-filing control**—nothing leaves your account until you approve. Submits and pays federal and state filings after approval; includes **new hire reporting** within its tax filing workflows. **Best for**: businesses wanting control over when tax money leaves their account, with dedicated support.

- **[WorkBright](https://workbright.com/)**  
  **Paperless, mobile-first I-9 compliance** for distributed and seasonal workforces—**pre-boarding checklists** track completion per employee and date. **Best for**: high-volume, remote, or seasonal hiring needing fast I-9/E-Verify workflows alongside new hire reporting.

- **[Zenefits](https://www.zenefits.com/)**  
  HR platform with **payroll processing add-on at $6 PEPM**—new hire reporting included within payroll and HR compliance workflows. **Best for**: businesses wanting HR and payroll with advisory services; verify all fees before committing.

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
