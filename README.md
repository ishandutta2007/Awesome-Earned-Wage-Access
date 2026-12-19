# Awesome-Earned-Wage-Access

## Top Earned Wage Access Ecosystem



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

| Platform | Description | Pricing | Free Tier / Limits |
| :--- | :--- | :--- | :--- |
| **[Paylocity On Demand Payment](https://paylocity.com)** | Native Earned Wage Access feature built into Paylocity's HR and payroll suite allowing employees to access earned wages prior to payday with automatic reconciliation against payroll runs. | Employer suite from ~$20–$35+ PEPM; employee instant transfers typically $1–$3 (or $0 if employer-subsidized). | Free standard bank transfers for employees (up to 50% of eligible gross pay); no standalone free tier for employers. |
| **[DailyPay](https://dailypay.com)** | Enterprise on-demand pay platform integrating with employer timekeeping and payroll systems so workers can transfer accrued earnings immediately to any bank account, debit card, or prepaid card. | Instant transfers: $2.49–$3.99 flat fee (most commonly $3.49) per transfer. | Free forever standard/next-day ACH transfers (1–3 business days) at $0 fee. |
| **[Payactiv](https://payactiv.com)** | Holistic financial wellness and Earned Wage Access SaaS offering instant wage transfers, Visa payroll cards, bill-pay tools, and automated payroll settlement for hourly and salaried staff. | $1.00 program fee per day used (capped at $5.00/pay period) without direct deposit; instant transfers $2.49 (Payactiv card) or $3.49 (external debit/Venmo/PayPal). | Free for employers; $0 standard ACH transfers (1–3 business days), $0 Amazon loads, and $0 instant transfers to Payactiv Visa Card with ≥$200/pay period direct deposit. |
| **[Branch](https://branchapp.com)** | Workforce payments platform providing free instant earned wage payouts, digital wallets, physical/virtual Mastercard paycards, and automated tip disbursements. | Instant external debit card transfers: 2% of transfer amount ($2.99–$4.99 minimum); out-of-network ATMs $2.00. | Free forever instant earned wage payouts to the Branch Digital Wallet ($0), $0 monthly maintenance/overdraft fees, and $0 standard ACH transfers. |
| **[Rain](https://rainus.com)** | Employer-sponsored Earned Wage Access platform connecting directly to HRIS and time-and-attendance systems to compute real-time net accrued wages and disburse funds on demand. | Instant debit card transfers: $3.99 per transfer; $0 monthly subscription fee. | Free for employers; $0 standard ACH transfers to a linked bank account. |
| **[Clair](https://getclair.com)** | Embedded Earned Wage Access API and digital banking infrastructure enabling payroll, HR, and shift-scheduling platforms to launch instant wage advances and Mastercard debit cards. | Instant transfers: $4.99 flat fee ($4.50 on select partner integrations like Gusto). | Free forever standard ACH transfers (1–3 business days) at $0; $0 monthly maintenance or overdraft fees on Clair Spending Account. |
| **[One@Work (formerly Even)](https://one.app)** | Employer-integrated financial wellness and on-demand pay platform featuring real-time net earnings tracking, Instapay transfers, and automated savings goals. | Employer-sponsored (e.g., Walmart): $0 for Instapay; non-sponsored setups may charge a small instant transfer fee per employer agreement. | Free forever for employer-sponsored users (up to 50% of accrued net earnings per pay period) and $0 cash pickup at partnered customer service desks. |
| **[Instant Financial](https://instant.co)** | Earned Wage Access and digital paycard solution built for hospitality, retail, and gig enterprises to deliver fee-free daily pay and tips immediately after shifts. | External bank transfers or out-of-network ATM withdrawals may incur standard/third-party fees. | Free for employers ($0); free forever for employees to receive instant wages/tips on the Instant Visa Prepaid Card with $0 monthly or overdraft fees. |
| **[EarnIn](https://earnin.com)** | Mobile Earned Wage Access platform enabling workers to cash out accrued hours prior to payday with real-time bank balance protection and savings tools. | Lightning Speed instant transfers: $3.99 (≤$75), $5.99 ($75.01–$150), $8.99 (>$150) (or 5% with $3.99 min in select states); Early Pay $2.99. | Free forever standard bank transfers (1–2 business days) at $0. |
| **[Wisely by ADP](https://mywisely.com)** | Digital paycard and early-pay platform integrated with ADP payroll offering early direct deposit, reloadable Visa/Mastercard accounts, and mobile financial management. | Cash reloads (Green Dot/Western Union), out-of-network ATMs, and expedited check cashing carry third-party/scheduled fees. | Free forever early direct deposit (up to 2 days early) and standard direct deposit transfers at $0. |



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
