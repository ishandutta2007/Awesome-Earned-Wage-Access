# Awesome-Earned-Wage-Access

# Top Earned Wage Access Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on On-Demand Pay (EWA), Real-Time Wage Accrual Engines, Double-Entry Financial Ledgers, Instant Payout Rails & Automated Payroll Settlement*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Earned Wage Access (EWA)**. These platforms allow employees and gig workers to access accrued net earnings ahead of traditional bi-weekly or monthly pay cycles—integrating time-and-attendance punch data, real-time net wage accrual calculators, double-entry financial ledgers, instant push-to-card/ACH/RTP/UPI disbursement rails, and automated payroll deduction reconciliation.

**Examples** include Paylocity On Demand Payment, DailyPay, Payactiv, Branch, Rain, Clair, Even (One@Work), Instant Financial, EarnIn, and Wisely by ADP (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, strictly serializable double-entry ledgers (TigerBeetle, Formance, Blnk), open-source timekeeping and payroll engines (ERPNext HR, Horilla, Payroll Engine), instant payment switches (Hyperswitch, Apache Fineract, Mojaloop), and NACHA/ISO 20022 clearing libraries — ideal for fintech engineers, HR/payroll architects, embedded finance developers, and digital banking teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Paylocity On Demand Payment](https://paylocity.com)**  
  Native Earned Wage Access feature built into Paylocity's HR and payroll suite allowing employees to access earned wages prior to payday with automatic reconciliation against payroll runs.

- **[DailyPay](https://dailypay.com)**  
  Enterprise on-demand pay platform integrating with employer timekeeping and payroll systems so workers can transfer accrued earnings immediately to any bank account, debit card, or prepaid card.

- **[Payactiv](https://payactiv.com)**  
  Holistic financial wellness and Earned Wage Access SaaS offering instant wage transfers, Visa payroll cards, bill-pay tools, and automated payroll settlement for hourly and salaried staff.

- **[Branch](https://branchapp.com)**  
  Workforce payments platform providing free instant earned wage payouts, digital wallets, physical/virtual Mastercard paycards, and automated tip disbursements.

- **[Rain](https://rainus.com)**  
  Employer-sponsored Earned Wage Access platform connecting directly to HRIS and time-and-attendance systems to compute real-time net accrued wages and disburse funds on demand.

- **[Clair](https://getclair.com)**  
  Embedded Earned Wage Access API and digital banking infrastructure enabling payroll, HR, and shift-scheduling platforms to launch instant wage advances and Mastercard debit cards.

- **[One@Work (formerly Even)](https://one.app)**  
  Employer-integrated financial wellness and on-demand pay platform featuring real-time net earnings tracking, Instapay transfers, and automated savings goals.

- **[Instant Financial](https://instant.co)**  
  Earned Wage Access and digital paycard solution built for hospitality, retail, and gig enterprises to deliver fee-free daily pay and tips immediately after shifts.

- **[EarnIn](https://earnin.com)**  
  Mobile Earned Wage Access platform enabling workers to cash out accrued hours prior to payday with real-time bank balance protection and savings tools.

- **[Wisely by ADP](https://mywisely.com)**  
  Digital paycard and early-pay platform integrated with ADP payroll offering early direct deposit, reloadable Visa/Mastercard accounts, and mobile financial management.

## Open-Source GitHub Projects

- **[TigerBeetle](https://github.com)**  
  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers, accrued wage holds, and instant balance verification.

- **[Formance Ledger (Numary)](https://github.com)**  
  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency worker wallets, earned wage accruals, and payroll clawbacks.

- **[Blnk](https://github.com)**  
  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, automated bank reconciliation, and real-time webhook notifications.

- **[Apache Fineract](https://github.com)**  
  Enterprise-grade open-source core banking platform offering deposit accounts, reloadable worker wallets, automated batch disbursements, and double-entry general ledger accounting.

- **[Midaz (Lerian Studio)](https://github.com)**  
  Cloud-native, open-source multi-asset financial ledger built in Go and Rust for high-concurrency payment clearing, multi-entity accounting, and real-time balance tracking.

- **[Hyperswitch (Juspay)](https://github.com)**  
  Fast, modular open-source payments switch written in Rust providing unified payout APIs, instant bank/push-to-card routing, and multi-processor reconciliation.

- **[Mojaloop](https://github.com)**  
  Open-source real-time interoperable payment switch engineered for instant push-payment clearing, settlement, and mobile wallet disbursements across financial institutions.

- **[ERPNext (Frappe HR & Payroll)](https://github.com)**  
  Complete open-source HR, Time Attendance, and Payroll suite featuring shift check-ins, prorated salary structures, employee advance deductions, and automated payroll reconciliation.

- **[Horilla HRMS & Payroll](https://github.com)**  
  Modern open-source Human Resource Management and Payroll system built on Python/Django offering attendance tracking, wage accrual calculations, and employee self-service portals.

- **[Kimai](https://github.com)**  
  Open-source web-based time-tracking platform with REST APIs and webhooks for streaming real-time worked hours and hourly wage accruals into downstream EWA calculation engines.

- **[Payroll Engine (`payroll-engine`)](https://github.com)**  
  Extensible, open-source payroll calculation engine built in C#/.NET supporting country-agnostic wage rules, progressive tax/garnishment estimations, and auditable payrun history.

- **[Moov `ach` (NACHA File Generator & Parser)](https://github.com)**  
  Industry-standard open-source Go library, CLI, and HTTP server for generating, validating, and batching Same-Day and Next-Day US NACHA ACH direct deposit and debit settlement files.

- **[Moov `iso20022` & `fednow`](https://github.com)**  
  Comprehensive open-source financial messaging libraries in Go for constructing ISO 20022 (`pain.001`, `pacs.008`) and real-time instant bank transfer payloads.

- **[Prowide ISO 20022](https://github.com)**  
  Open-source Java framework for parsing, building, and validating ISO 20022 MX instant payment and account statement reconciliation messages.

- **[Kill Bill](https://github.com)**  
  Battle-tested open-source billing and payments platform supporting automated payment runs, account credits, and plugin-based bank/processor connectors.

- **[Temporal](https://github.com)**  
  Durable execution workflow engine widely used in fintech to guarantee idempotent, exactly-once instant wage disbursements and multi-day payroll deduction sagas.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF declarative policy-as-code engine used to enforce dynamic EWA risk guardrails (e.g., max 50% accrued net-wage cap, minimum shift tenure, cooling-off periods, and velocity limits).

- **[Vault / OpenBao](https://github.com)**  
  Open-source secrets management and encryption engine used to tokenize sensitive bank account routing numbers, debit card tokens, and bank API/HSM keys.

- **[Ory Hydra & Kratos](https://github.com)**  
  Cloud-native open-source identity, OAuth2, and MFA infrastructure for securing worker mobile EWA apps and employer administrative portals.

- **[Metabase](https://github.com)**  
  User-friendly open-source BI and analytics workspace enabling finance and risk teams to monitor EWA utilization rates, advance settlement ratios, and ledger discrepancies.

### Additional Strong Open-Source Options

- **[jPOS](https://github.com)** — Industry-standard open-source ISO 8583 financial transaction processing framework in Java for building push-to-card and paycard authorization switches.
- **[Mifos X (OpenMF)](https://github.com)** — Open-source digital financial services web application built on Apache Fineract for managing worker savings accounts, micro-advances, and wallets.
- **[hledger & Beancount](https://github.com)** — Plain-text double-entry accounting tools ideal for prototyping and auditing EWA advance-to-payroll settlement journal entries.
- **[n8n](https://github.com)** — Self-hostable workflow automation platform for syncing shift-completion webhooks from timekeeping systems into ledger accrual engines.
- **[OrangeHRM](https://github.com)** — Widely deployed open-source HR information system providing employee directory, attendance, and payroll export integrations.
