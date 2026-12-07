# GJ Assistant AI — Master Feature Checklist

**Checklist version:** 1.0.0  
**Workspace baseline:** master-workspace-0.2.0  
**Review date:** 2026-12-07  
**Purpose:** Consolidated product requirements from accessible GJ Assistant AI project conversations, saved project notes, approved calculation specification, supplied business reference document, and available source files.

> **Important:** This is the master *requirements and acceptance checklist*. An unchecked item means that its implementation has not yet been accepted as complete. A source file, mock screen, written test, or feature specification alone does not count as a completed feature.

## Status legend

- `[ ]` Acceptance work remains; feature is not accepted as complete.
- `[~]` Some code or a prototype exists, but it is incomplete, unintegrated, or unverified.
- `[S]` Business requirement/specification is documented; application implementation is still pending.
- `[?]` The broad requirement is known, but a detailed business rule or workflow still needs a decision before implementation.
- **Completed** will only be recorded after implementation, tests, integration, and acceptance checks pass. No full application module is currently marked completed.

---

# A. Product identity and operating requirements

**Current evidence:** The product direction is confirmed in the project brief and prior discussions. These are product-wide requirements, not separately implemented modules.

- [ ] Product name: **GJ Assistant AI**.
- [ ] Product purpose: a private, Bangla-first jewellery-business operating system and AI business assistant for GJ and Diamonds House—not merely a gold calculator or chatbot.
- [ ] Primary users: owner/admin and authorised showroom employees.
- [ ] Primary market and operational rules: Bangladesh jewellery retail, while allowing international gold-market inputs.
- [ ] Primary UI language: Bangla-first; familiar English labels can appear secondarily.
- [ ] Branding: GJ logo; black-and-gold visual identity.
- [ ] Android is the first target platform.
- [ ] Flutter/Dart is the single master application codebase; iOS is a later target.
- [ ] Private distribution for a small approved group; selected sensitive features may be limited to 1–5 approved people.
- [ ] Essential shop operations must work offline/local-first.
- [ ] Cloud AI and external market feeds are optional services, not prerequisites for basic shop operations.
- [ ] Support multiple showrooms/branches and consolidated business visibility.
- [ ] Preserve manual input and authorised override wherever a value may be fetched, suggested, or calculated.
- [ ] Every important calculation and transaction must be traceable to its original inputs and applied rules.

# B. App shell, navigation and dashboard

**Current evidence:** A basic legacy Android home screen exists; a complete Flutter app shell has not been implemented.

- [~] Basic legacy home screen / app entry.
- [ ] Create the master Flutter app shell, navigation and module routing.
- [ ] Dashboard with daily sales, purchase, exchange, old-gold intake, cash position, dues and key alerts.
- [ ] Showroom selector and owner-level consolidated dashboard.
- [ ] Quick actions for Gold Calculator, Old Gold, Sale, Exchange, Purchase and Customer Search.
- [ ] Recent transaction list and searchable activity feed.
- [ ] Pending approvals, overdue dues, pledge alerts and stock warnings.
- [ ] Bangla-first labels, forms, validation messages and number formatting.
- [ ] Settings for business identity, showrooms, units, rates, permissions and app preferences.
- [ ] App onboarding / initial business setup without requiring a cloud account for offline operation.

# C. Gold rate management and market price inputs

**Current evidence:** Dart `GoldRateSnapshot` model and legacy manual rate fields exist. No verified live rate feed, rate ledger or multi-source integration exists.

- [~] Rate snapshot model with rate-per-bhori, source label, captured/effective time and approval metadata.
- [~] Legacy manual new-gold and 24K reference-rate fields saved locally.
- [ ] Separate configurable rate types: 24K pure reference rate, shop selling rate, old-gold purchase rate, exchange rate and other business-defined rates.
- [ ] Save multiple rate snapshots over time; never silently overwrite history.
- [ ] Select active rate by showroom, transaction type and effective time.
- [ ] Capture source, timestamp, currency, unit, retrieval status and freshness for every imported rate.
- [ ] Manual rate entry, correction, approval and override reason.
- [ ] Prevent unapproved or stale rates from silently being used for a final transaction.
- [ ] Support multiple external data sources rather than relying on one website.
- [S] Kitco was named as a key international gold-price reference in the supplied gold-market guide.
- [ ] Add XAU/USD spot price input and source validation.
- [ ] Add USD/BDT exchange-rate input from more than one permitted source where available.
- [ ] Add local Bangladesh market/shop rate comparison and manual shop-rate setting.
- [ ] Validate the supplied conversion reference `X × Y × 0.3855` and its unit assumptions before implementation; do not hardcode it until the conversion basis is proven.
- [ ] Independently verify the working gram-per-bhori and gram-per-troy-ounce constants (including the earlier 11.86 g/bhori and 31.1035 g/troy-ounce reference) against the business-approved standard before coding conversions.
- [ ] Review the other traditional conversion references in `GOLD 🪙.docx`; label ambiguous formulas as unverified until reconciled.
- [ ] Rate update history, source disagreement warning and manual selection when sources conflict.
- [ ] API terms, licensing, attribution, rate limits and source availability review.

# D. Weight, unit and precision engine

**Current evidence:** Dart weight core logic and legacy weight-entry UI exist; tests are written but have not been executed.

- [~] Bhori–Ana–Rati–Point model and conversions in Dart source.
- [~] Legacy UI accepts Bhori, Ana, Rati and Point fields.
- [ ] Use Bhori–Ana–Rati–Point as the primary input and display format across all relevant modules.
- [S] 1 Bhori = 16 Ana = 96 Rati = 960 Points.
- [S] 1 Ana = 6 Rati.
- [S] 1 Rati = 10 Points.
- [ ] Support gram and milligram conversion; document exact conversion basis used by the business.
- [ ] Support additional international units such as troy ounce where needed for market feeds, with explicit unit labels.
- [ ] Preserve exact precision internally; do not round intermediate gold calculations.
- [ ] Normalise carries correctly: 10 points → 1 rati; 6 rati → 1 ana; 16 ana → 1 bhori.
- [ ] Define final display precision and rounding rules separately from calculation precision.
- [ ] Validate negative values, invalid component ranges, zero weight and extreme/overflow inputs.
- [ ] Add boundary and property-based tests for all conversions.

# E. Karat, fineness and purity engine

**Current evidence:** Dart karat/fineness primitives exist and a detailed karat calculation specification is saved. Full UI and acceptance tests are pending.

- [~] Initial Dart karat and fineness primitives.
- [S] Support 18K, 21K, 22K, 24K and configurable other karats.
- [S] Support 750, 875, 916 and other configurable fineness values.
- [S] Keep karat (`K/24`) mathematically distinct from fineness (`parts per 1000`); e.g. 22K is 22/24 while 916 is 916/1000.
- [ ] Accept purity by karat, fineness or manually verified purity percentage.
- [ ] Warn when separately entered karat and fineness/purity disagree; show which input is authoritative.
- [ ] Calculate pure-gold content and alloy/impurity quantity.
- [ ] Support mixed-gold input using weighted purity calculations.
- [ ] Store purity test method, result, operator, evidence/reference and approving user.
- [ ] Purity verification must be manually approved; automatic/AI suggestions are never silently marked verified.
- [ ] Clearly distinguish theoretical purity calculations from actual assay or melting results.
- [ ] Support manual override with reason and audit event.

# F. Karat converter and “Paka Porota” calculator

**Current evidence:** The business requirement and calculation outline are documented; complete app workflow is not implemented.

- [S] Mode 1: analyse existing gold and calculate theoretical pure-gold quantity / alloy quantity.
- [S] Mode 2: calculate how to make target-karat jewellery from available 24K pure gold.
- [ ] “Make or Get Karat” calculator: source weight + source purity + added gold/alloy → resulting weight and purity.
- [ ] Reverse calculator: target karat and desired final weight → required pure gold and alloy quantities.
- [ ] “Paka Porota” / 24K-equivalent calculator: convert target-karat weight to equivalent pure-gold quantity and value.
- [ ] Show the detailed formula and every intermediate result in Bhori–Ana–Rati–Point.
- [ ] Do not assume production loss; make it a separate explicit input when used.
- [ ] Label all theoretical outputs clearly; actual metal yield must be recorded separately.
- [ ] Add approved example calculations and edge-case tests for each mode.

# G. Old-gold purchase and valuation — highest-priority business workflow

**Current evidence:** Dart old-gold valuation has percentage-deduction and impurity-subtraction logic. Legacy Java includes a simplified karat + percentage deduction calculator. Full purchase workflow is not implemented.

- [~] Dart percentage-deduction valuation logic.
- [~] Dart impurity-subtraction valuation logic.
- [~] Configurable cash-purchase and exchange deduction preset model with manual basis-point override.
- [~] Legacy basic old-gold valuation screen using selected karat and percentage deduction.
- [ ] Old-gold intake transaction with customer, showroom, date/time, staff and transaction number.
- [ ] Enter gross weight in Bhori–Ana–Rati–Point.
- [ ] Record stones, non-gold parts, dirt or other excluded weight separately where applicable.
- [ ] Record manually verified karat/fineness/purity and approval information.
- [ ] Method 1: subtract manually assessed impurity/alloy weight from gross weight to calculate “paka shorno” quantity.
- [ ] Method 1: value remaining pure-gold quantity against the approved 24K shop rate.
- [ ] Method 1: show gross weight, impurity deduction, remaining/paka weight, rate and value separately.
- [ ] Preserve the user's practical example as a test case: 1 bhori 22K with 8 rati impurity deduction leaves 88 rati for valuation, subject to manual verification.
- [ ] Method 2: apply percentage deduction to the eligible value/weight basis and show gross value, deduction and net payable separately.
- [ ] Different configurable default deduction policies for cash purchase and gold exchange.
- [ ] Allow transaction-specific manual deduction override and record why it changed.
- [ ] Do not hardcode the illustrative 15% cash / 10% exchange example as universal policy.
- [ ] Allow different deduction policy by showroom, transaction type and business configuration.
- [ ] Support manual negotiation and counter-offer records.
- [ ] Compare both valuation methods side by side where the owner chooses.
- [ ] Save the chosen method, all inputs, approved rate snapshot, formula, deduction and final offer.
- [ ] Record customer acceptance/rejection and final settlement.
- [ ] Add reversal/correction path; never silently edit a completed purchase.
- [ ] Test purity mismatch, zero weight, impurity greater than gross weight, 0–100% deduction boundaries and precision.

# H. Gold exchange and new jewellery sale

**Current evidence:** Dart sale-pricing helper exists; legacy UI has a simplified new-gold total-price calculation and old-gold estimate. A complete combined exchange workflow is not present.

- [~] Dart jewellery sale-pricing breakdown for gold amount, making charge, discount and VAT.
- [~] Legacy new-gold price calculator using a manually entered per-bhori rate.
- [ ] Create a new jewellery sale transaction with item, weight, karat/fineness, rate and showroom.
- [ ] Add old-gold value as a credit in an exchange transaction.
- [ ] Calculate new jewellery price and old-gold credit separately.
- [ ] Calculate customer payable balance or cash refund when the exchange credit is greater than the sale amount.
- [ ] Support partial exchange plus cash payment.
- [ ] Support more than one old-gold item in one exchange.
- [ ] Link each incoming old-gold item to its valuation record.
- [ ] Show making charge, labour/wage, discount, VAT/tax and other charges separately.
- [ ] Support fixed and percentage-based making-charge methods where configured.
- [ ] Allow manual edits to rates, weights, making, discount and VAT with validation and audit history.
- [ ] Make VAT calculation order configurable (before or after discount); do not imply tax-law compliance without a separately approved tax rule.
- [ ] Support advance, split payments, payment methods, due balance and receipt.
- [ ] Generate customer invoice/memo with detailed weight and price breakdown.
- [ ] Update stock, gold balance, customer ledger and cashbook consistently after transaction approval.
- [ ] Add returns, cancellation and adjustment flows with corresponding ledger reversals.
- [ ] Save transaction history and immutable calculation/audit details.

# I. Purchase and supplier management

**Current evidence:** No verified purchase/supplier management module in the master source.

- [ ] Register suppliers, gold dealers, manufacturers and service providers.
- [ ] Record raw-gold purchases with weight, karat/fineness, rate, premium/charges and payment.
- [ ] Record finished-jewellery purchases with item details, quantity, weight, purity and unit cost.
- [ ] Capture supplier invoice/reference, date, showroom and receiving employee.
- [ ] Support partial payment, supplier due and supplier ledger.
- [ ] Track average purchase cost and purchase-rate history.
- [ ] Link received purchase to inventory and accounting entries.
- [ ] Handle purchase returns, corrections and supplier settlements.

# J. Jewellery catalogue and inventory / stock control

**Current evidence:** No verified inventory database or stock ledger in the master source.

- [ ] Product master with SKU/code, name, category, design, photo and description.
- [ ] Configurable jewellery categories (e.g. chain, ring, bracelet, necklace and shop-specific categories).
- [ ] Store each item’s karat/fineness, gross/net weight, stone/non-gold weight and other relevant attributes.
- [ ] Record cost price, purchase rate, making cost, sale price and margin inputs.
- [ ] Track stock by showroom, display/store location, item and stock status.
- [ ] Stock in/out ledger linked to purchase, sale, exchange, return and production.
- [ ] Transfer stock between showrooms with dispatch/receipt confirmation.
- [ ] Multi-showroom stock visibility and consolidated stock reports.
- [ ] Stock count, physical verification and discrepancy reconciliation.
- [ ] Track repair, service, return, damaged or reserved items.
- [ ] Search/filter by SKU, design, category, purity, weight and showroom.
- [ ] Prevent negative or duplicate stock movements unless an authorised correction workflow is used.
- [ ] Preserve item-level and total gold-weight balances.

# K. Artisan / Karigar and manufacturing management

**Current evidence:** Manufacturing requirements have been discussed in the karat spec, but there is no verified module implementation in the master source.

- [ ] Artisan/karigar profiles and agreed wage/job-work rates.
- [ ] Jewellery design/sample or job card linked to production.
- [ ] Issue pure gold, alloy and/or materials to an artisan with weight and purity details.
- [ ] Record expected return date and expected finished quantity.
- [ ] Record returned finished jewellery, leftover metal, dust/scrap and other recoverable material.
- [ ] Record actual assay/purity result separately from theoretical calculation.
- [ ] Record actual production loss/wastage explicitly; never assume a fixed percentage silently.
- [ ] Calculate metal reconciliation: issued = returned + recoverable remainder + recorded loss/variance.
- [ ] Support multiple production stages and job-work status.
- [ ] Record labour/making cost, artisan payable and payment history.
- [ ] Supervisor review and approval of weight/purity variances.
- [ ] Link completed production to inventory.
- [ ] Reports for artisan balance, pending jobs, loss and production cost.

# L. Customer relationship and customer ledger

**Current evidence:** No customer database in the master source. Legacy Business Assistant contains static customer FAQ content only.

- [ ] Customer profile with a unique ID and necessary contact fields.
- [ ] Customer purchase, sale, exchange and old-gold transaction history.
- [ ] Customer payment, advance, due and refund history.
- [ ] Customer ledger and current receivable/payable balance.
- [ ] Search customers by name, phone or transaction reference.
- [ ] Add notes and authorised follow-up reminders.
- [ ] Show customer-specific rates/negotiation only where owner policy permits.
- [ ] Link pledge records to customer profile.
- [ ] Protect personal data with role-based access and minimum necessary collection.

# M. Employee, role and showroom management

**Current evidence:** No verified employee authentication or permission module.

- [ ] Owner/admin account and authorised employee accounts.
- [ ] Role-based permissions for owner, manager, cashier, sales staff, stock staff and other configured roles.
- [ ] Assign users to one or more showrooms.
- [ ] Restrict sensitive operations (rate changes, purity approval, deduction override, void/refund, stock adjustment, pledge release).
- [ ] Require approval for configured high-value or sensitive transactions.
- [ ] Record who created, approved, edited, cancelled or reversed each transaction.
- [ ] Employee activity history and exception report.
- [ ] Session security, logout and account disable/revoke controls.
- [ ] Optional PIN/biometric re-authentication for sensitive actions, subject to device capability.

# N. Gold pledge management

**Current evidence:** Requirement confirmed at a high level: both pledge use cases must be supported, with simple interest. Detailed pledge workflow and implementation remain pending.

- [ ] Support both pledge record/workflow types previously requested; do not collapse them into one ambiguous record type.
- [?] Write explicit names and field-level differences for the two pledge use cases from the original business workflow before final schema approval.
- [ ] Record customer, showroom, pledged gold description, weight, purity and verification approval.
- [ ] Record principal/amount, start date, maturity/due date and agreed simple-interest rate.
- [ ] Calculate simple interest using a configurable, documented day/month convention.
- [ ] Record partial interest payments, principal repayments, renewals/extensions and overdue status.
- [ ] Show outstanding principal, accrued interest and total settlement amount separately.
- [ ] Record redemption/release only after settlement and authorised approval.
- [ ] Support pledge memo/receipt and full pledge history.
- [ ] Add overdue alerts and pledge reports.
- [ ] Restrict pledge module access to the approved small user group where required.
- [ ] Audit every amount, rate, date, renewal and release change.

# O. Cashbook, accounting and financial control

**Current evidence:** Legacy Business Assistant includes a simple contribution/break-even estimate; no business accounting ledger exists.

- [~] Legacy prototype: per-item cost/sale contribution, fixed-cost break-even and rough profit/loss estimate.
- [ ] Daily cash opening/closing balance.
- [ ] Cash-in and cash-out entries with categories, notes, payment method and employee.
- [ ] Record bank/mobile payment and cash separately.
- [ ] Income and expense management.
- [ ] Customer receivable and supplier payable ledgers.
- [ ] Advance, partial payment, refund and settlement accounting.
- [ ] Showroom-wise cashbook and consolidated cash position.
- [ ] Gold/metal balance ledger separate from BDT cash balances.
- [ ] Purchase cost, cost of goods sold, making/wage cost and other operating expenses.
- [ ] Profit & Loss reporting with clear calculation basis.
- [ ] Daily, weekly, monthly and custom-period summaries.
- [ ] Reconcile transactions, cash, bank/mobile payments, customer dues and physical gold/stock.
- [ ] Correct or reverse records through traceable adjustment entries; do not erase financial history.
- [ ] Validate accounting totals against source transactions and stock/metal movements.

# P. AI Business Assistant

**Current evidence:** Legacy Java AI chat UI and an OpenAI-compatible HTTPS client are present as an integration preview. Offline AI runtime class/dependency is not present in the verified workspace; online service requires a separate backend. No business-data integration exists.

- [~] Legacy Online AI / Offline AI selection and chat UI.
- [~] Legacy HTTPS client for an OpenAI-compatible chat-completions backend.
- [~] Legacy offline-model download/load UI for a Gemma 3 1B LiteRT model; runtime dependency and real-device operation are not verified.
- [ ] Build the master Flutter AI assistant interface.
- [ ] Local LLM option for private/offline use when device capability permits.
- [ ] Optional cloud LLM routing with provider credentials stored server-side only.
- [ ] Model/provider selection, endpoint settings, timeout and safe error handling.
- [ ] Ground answers in authorised business records (sales, stock, rates, dues, expenses and reports).
- [ ] Business Q&A and Bangla-first explanations.
- [ ] Explain gold/purity calculations with formulas and input assumptions.
- [ ] Summarise showroom performance, sales trends, stock risks, outstanding dues and expenses.
- [ ] Generate suggested actions and reports without directly committing transactions.
- [ ] Require authorised confirmation before any AI-proposed financial or stock mutation.
- [ ] AI must distinguish recorded facts, user input, external data, estimates and model-generated opinions.
- [ ] AI must never invent live gold rates, business records or completed actions.
- [ ] Permission-check every data retrieval and action request.
- [ ] Protect customer/employee private data from unauthorised AI prompts and outputs.

# Q. Gold market intelligence — Buy / Hold / Sell decision support

**Current evidence:** User requirements and reference inputs are documented; no market data engine or recommendation model exists in master source.

- [ ] Daily Bangladesh-oriented market brief for pure gold and shop-relevant old-gold decisions.
- [ ] Show international spot gold price and timestamp.
- [ ] Track USD/BDT exchange rate and timestamp.
- [ ] Track US Dollar Index (DXY) as a contextual input.
- [ ] Track US Treasury yields as contextual inputs.
- [ ] Compare Kitco and other permitted/reliable sources; record source disagreement.
- [ ] Add relevant local Bangladesh gold-market/shop rate observations.
- [ ] Store historical observations with source, time, currency and unit.
- [ ] Separate verified numerical market data from news, commentary and analyst opinion.
- [ ] Use multi-source validation, freshness checks, missing-data checks and outlier review.
- [ ] Allow manual correction/override with audit trail.
- [ ] Provide transparent Buy / Hold / Sell scenarios, assumptions, risks and uncertainty.
- [ ] Distinguish educational/analytical signals from guaranteed price predictions.
- [ ] Monthly and shorter-horizon trend summaries for business planning.
- [ ] Backtest any signal against historical data before showing performance claims.
- [ ] Never train ML directly on unlabelled opinion/news as if it were verified market-price data.

# R. Data pipeline and machine learning

**Current evidence:** User asked to use multiple internet websites as data inputs; architecture and governance requirements are recorded, but no pipeline or ML model is implemented.

- [ ] Source registry for websites/APIs and data owner/terms.
- [ ] Check API availability, licensing, usage terms, rate limits and attribution requirements.
- [ ] Capture timestamps, source identifiers, units, currencies and raw observations.
- [ ] Validate missingness, duplicates, stale values, unit mismatches and source conflicts.
- [ ] Maintain immutable raw data and a cleaned/validated dataset separately.
- [ ] Label market prices, currency rates, macro indicators, local shop rates, news and opinions as different data types.
- [ ] Keep human review/approval for business-critical data.
- [ ] Build historical datasets before model training.
- [ ] Define prediction target, evaluation period, baselines and error metrics before ML deployment.
- [ ] Monitor drift and model performance; allow disabling/reverting a model.
- [ ] Keep all ML output advisory and explain material assumptions/limits.

# S. Jewellery design, sample library and CAD

**Current evidence:** CAD/design module requested; Android first and basic scope preferred. Tool options discussed, but no implementation or integration verified.

- [ ] Jewellery sample/design library (“গয়নার নমুনা”).
- [ ] Store design photos, reference number, category, size, target karat, weight estimate and notes.
- [ ] Search/filter designs and link a design to quotation, sale or production job card.
- [ ] Basic CAD workflow appropriate for Android-first use.
- [ ] Investigate simple/free CAD options and practical file formats before selecting integration.
- [ ] Evaluate Rhino 3D, MatrixGold, ZBrush and JewelCAD as discussed options; do not assume all can run natively on Android.
- [ ] Link design revisions, approved sample and manufacturing instructions.
- [ ] Store design files and backups securely.
- [ ] Record the design-to-production weight/cost estimate and compare with actual result.

# T. Gold pledge, transactions and system-wide audit trail

This section cross-checks auditability across all business modules.

- [ ] Unique ID and timestamp for each transaction.
- [ ] Preserve original entered values and final approved values.
- [ ] Preserve rate snapshot and source used by the calculation.
- [ ] Preserve purity verification and approving user.
- [ ] Preserve formula/policy version, deduction basis and override reason.
- [ ] Record actor, approver, device/session where appropriate and showroom.
- [ ] Use append-only audit events for edits, approvals, voids and reversals.
- [ ] Provide a readable audit history for an owner/admin.
- [ ] Ensure calculations can be reconstructed from stored inputs and policy versions.
- [ ] Ensure transaction corrections propagate consistently to stock, customer, cash and gold ledgers.

# U. Reports, analytics and exports

**Current evidence:** No verified reporting/dashboard engine in master source.

- [ ] Owner dashboard and showroom comparison.
- [ ] Daily sales, purchase and exchange reports.
- [ ] Old-gold intake and deduction-method reports.
- [ ] Gold/metal balance and purity-wise stock reports.
- [ ] Item/design-wise stock valuation reports.
- [ ] Customer due and collection reports.
- [ ] Supplier payable reports.
- [ ] Cashbook, income, expense and P&L reports.
- [ ] Employee activity and approval reports.
- [ ] Artisan/job-work and production loss reports.
- [ ] Pledge outstanding, interest and overdue reports.
- [ ] Market-rate history and Buy/Hold/Sell scenario reports.
- [ ] PDF and Excel export with date range, showroom and access controls.
- [ ] Every report number should drill down to its source records.

# V. Security, backup, sync and reliability

**Current evidence:** Legacy client enforces HTTPS for its online AI endpoint and warns against embedding provider keys. No complete app security, backup or sync implementation exists.

- [~] Legacy online AI client rejects non-HTTPS backend endpoints and advises keeping API keys server-side.
- [ ] Local database encryption and secure handling of sensitive data.
- [ ] Authentication, role-based authorization and session expiry.
- [ ] Protect rate approval, purity approval, refunds, stock adjustment and pledge release.
- [ ] Local-first operation for essential business workflows.
- [ ] Encrypted backup and verified restore process.
- [ ] Scheduled/manual backup options and clear last-backup status.
- [ ] Export/portability path for business-owned data.
- [ ] Optional cloud sync with conflict detection and resolution rules.
- [ ] No silent overwrite when multiple devices/showrooms edit the same data.
- [ ] Network interruption and app-crash recovery.
- [ ] Audit and alert for failed logins, sensitive exports and privileged changes.
- [ ] Data retention and access policies for employees and customer information.

# W. Notifications and reminders

**Current evidence:** User has requested progress reporting/reminder concepts; a complete app notification module has not been specified or implemented.

- [ ] Alerts for customer dues, supplier payments and pledge maturity/overdue items.
- [ ] Alerts for stock discrepancies, pending approvals and failed backups.
- [ ] Optional scheduled business summary/progress report.
- [?] Confirm which reminders should be delivered inside the app versus external notifications, and who receives each one.

# X. Quality assurance and release acceptance

**Current evidence:** Dart test source is present, but tests have not been executed in the verified workspace. No integrated app or final APK has been accepted.

- [~] Dart unit-test file exists for the initial Gold Engine.
- [ ] Install/use a supported Flutter/Dart toolchain in the build environment.
- [ ] Run formatter, static analyzer and all unit tests; record exact results.
- [ ] Add golden test vectors for every gold-weight, purity, valuation and sale formula.
- [ ] Add regression tests for real business examples approved by the owner.
- [ ] Add database migration and repository tests.
- [ ] Add transaction-to-stock/customer/cash/metal-ledger integration tests.
- [ ] Add role/permission and audit-event tests.
- [ ] Add backup/restore and offline/online conflict tests.
- [ ] Test on real Android devices and supported screen sizes.
- [ ] Test Bangla text, currency formatting, weight entry and accessibility.
- [ ] Test app restart, low storage, interrupted network and backup recovery.
- [ ] Complete security review and sensitive-data checks.
- [ ] Produce release candidate only after source and integration acceptance gates.
- [ ] Do not build the final APK before the agreed 80% source-code milestone and release QA gates.

# Y. Separate / optional scope — do not mix into core ERP checklist

These items have appeared in adjacent project conversations but are not yet confirmed as core app modules.

- [?] Companion website for jewellery product display and contact only; keep separate from the private shop ERP unless explicitly brought into scope.
- [?] Business learning/course content inside the app; current learning programme is a separate learning plan, not a confirmed core ERP feature.
- [?] Public customer-facing e-commerce, online checkout and payment gateway; not part of the confirmed current scope.

---

# Current implementation evidence register

| Area | Evidence in available files | Correct status |
|---|---|---|
| Flutter Gold Engine | `src/flutter_gold_engine/lib/src/` includes weight, purity, old-gold valuation, rate snapshot, rational arithmetic and sale-pricing helpers | Partial core code; not app-integrated; tests not executed |
| Gold calculation specification | `docs/requirements/GJ_Assistant_AI_Karat_Calculation_Spec_BN.md` | Business logic specification; not full implementation |
| Legacy gold UI | `legacy_android_source/MainActivity.java` | Prototype; not master Flutter app; simplified pricing logic |
| Legacy business tools | `legacy_android_source/BusinessAssistantActivity.java` | Prototype: break-even/contribution estimate, negotiation helper and static FAQs |
| Legacy AI chat | `legacy_android_source/ChatActivity.java`, `OnlineAiClient.java` | Integration preview; online backend required; offline runtime not verified |
| Database / transactions / inventory / customer / accounting / employee / pledge / CAD / reports | No verified implementation in master workspace | Not implemented in verified master source |
| Android project build files / complete offline runtime | Not present in the consolidated master source set | Source inventory/migration work required |

## Important audit notes

1. Available chat summaries and project files were consolidated, but this is not proof that every historical conversation transcript has been exhaustively exported. New project requirements must be added here rather than left only in chat.
2. A legacy UI prototype does not automatically satisfy the approved Dart/Flutter requirement.
3. The supplied gold-market reference contains conversion formulas and traditional deduction references whose units/basis need verification before they become executable business rules.
4. Example deduction percentages discussed previously are examples only, not approved universal policy.
5. Pledge’s two use cases are confirmed as a requirement, but their exact field-level differences need to be transcribed from the original workflow before schema finalisation.
6. No module should be marked complete until code, tests, integration and business acceptance have all passed.

## How to update this checklist

For every new requirement: add it under the correct module, record its source/date, and do not delete an approved requirement without an explicit scope decision. For every completed feature: retain the checkbox until tests and acceptance pass, then mark it complete and update `PROJECT_STATUS.md`, `CHANGELOG.md` and the versioned workspace backup together.
