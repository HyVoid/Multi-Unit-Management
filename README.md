# Assisted Living Cost Allocation & Management Accounting Excel Template for Multi-Facility Operators
<img width="1920" height="897" alt="image" src="https://github.com/user-attachments/assets/16007e97-6fcf-49c7-a8ce-c1f034eb8058" />


A lightweight **Multi-Unit Financial Reporting & Cost Allocation Engine (`.xlsx`)** built for multi-facility assisted living operators, CEOs, CFOs, financial controllers, management accountants, and regional directors. Designed around one discipline—**One Source Transaction $\rightarrow$ Controlled Allocation $\rightarrow$ Unit Profitability $\rightarrow$ Reconciled Consolidated Reporting**—it turns single-entry general-ledger transactions into **unit-level profit and loss (P&L) statements**, **direct contribution margins vs. shared-cost burdens**, **editable allocation rules validated to $100\%$**, and a **three-way consolidated reconciliation targeting $\$0$ variance** across six structured worksheets offline.

Available in two Excel workbook editions (**Free Core** for 3-unit portfolios on a 2026 calendar, and **Full Version** scaled up to 30 active facilities on a 2027 calendar with a redesigned `P1`–`P6` executive action dashboard), this product gives leadership **multiple management views from one source transaction**—reliably answering three executive questions every month without double-counting a single dollar: ***"How is each facility actually performing?"***, ***"How is the company performing overall?"***, and ***"Which buildings require immediate management action first?"***

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Unit-Management/). Explore a representative multi-facility cost allocation and unit-profitability workflow in your browser to see how single-entry shared expenses, editable allocation percentages, and facility margins interact. This browser trial demonstrates the problem-solving process; it does not include the full six-worksheet Excel architecture, structured `tbl_*` audit tables, three-way general-ledger reconciliation, or permanent month-end close archiving.

**Use the Excel workbench:** [Compare Free Core & Full Version on Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README). Choose the Excel workbook edition that fits your facility count and reporting depth, and run recurring monthly and annual closes locally while keeping resident revenue, staffing costs, facility margins, and corporate overhead schedules completely offline.

## Browser Demo vs. Free Core vs. Full Version at a Glance

Both Excel editions (**Free Core** and **Full Version**) share the same six-worksheet one-directional accounting architecture (`00_Setup`, `01_Transactions`, `02_Allocation_Engine`, `03_Unit_PL`, `04_Consolidated_PL`, and `05_Dashboard`), single-entry transaction validation, $100\%$ rule-closure governance, and three-way general-ledger reconciliation. **Free Core** provides a focused 3-unit model pre-configured for **2026** with a streamlined executive dashboard. **Full Version** scales the workbook for regional operators—expanding capacity to **30 active facilities**, **60 unit master rows**, **300 allocation rule rows**, and **20,000 reserved engine rows**, pre-configuring **full-year 2027** out of the box, adding live capacity alerts, and upgrading `05_Dashboard` to a three-section Health Status and `P1`–`P6` Action Priority command center with a pre-loaded 30-unit synthetic benchmark dataset. The **Browser Demo** is a separate, limited browser trial experience—not a full Excel edition.

| Capability / Component | Browser Demo (Trial Experience) | Free Core (`.xlsx`) | Full Version (`.xlsx`) |
| ----- | ----- | ----- | ----- |
| **Best For** | Exploring multi-facility overhead allocation logic on sample figures | Small operators running a 3-unit monthly close or evaluating the core workflow on real books | Growing and regional operators managing up to 30 facilities with full 2027 reporting and `P1`–`P6` executive triage |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Free local `.xlsx` workbook via [Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README) | Paid local `.xlsx` workbook via [Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local drive; financial exports stay in your own files | Runs fully offline on your local drive; financial exports stay in your own files |
| **Save & Month-End Archiving** | Session-based trial only; does not retain close records | Save dated local workbook copies for monthly/annual closes | Save dated local workbook copies for monthly/annual closes |
| **Built-In Reporting Calendar** | Sample period walkthrough | Pre-configured for **full-year 2026** | Ready out of the box for **full-year 2027** |
| **Active Facility Capacity (`03_Unit_PL`)** | Fixed sample facilities | **3 active units** (core P&L matrix) | Up to **30 active units** (`D:AG`), with live `Active Units / Capacity` red overflow alert (`F5`) |
| **Master & Rule Table Capacity (`00_Setup`)** | Representative preset rules | Core setup tables for 3-unit portfolios with $100\%$ rule closure | **60-row** unit master (`tbl_Dim_Unit`) and **300-row** editable allocation rule table (`tbl_Allocation_Rules`) |
| **Allocation Engine Headroom (`02_Allocation_Engine`)** | Simplified web demonstration | Core dynamic `REDUCE`/`LAMBDA` single-entry expansion | Expanded **20,000-row** `SUMIFS` scan ceiling (through row `20004`) + live `Used / Reserved` capacity monitor (`N9`) |
| **Three-Way GL Reconciliation (`04_Consolidated_PL`)** | — | Included ($\text{Source} = \text{Engine} = \text{Unit Roll-Up}$, target $\$0$ variance) | Included ($\text{Source} = \text{Engine} = \text{Unit Roll-Up}$, target $\$0$ variance) |
| **Executive Dashboard (`05_Dashboard`)** | Basic visual output | **Simplified Dashboard:** Company KPIs, core unit profitability ranking, and shared-cost burden ratios | **Redesigned 3-Section Dashboard:** (A) Health Status Groups, (B) `P1`–`P6` Action Priority Groups (`P1`/`P2` red, `P6` green), and (C) Enhanced Ranking Ladder (+ Direct Cost Ratio & Action Recommendation) |
| **Bundled Sample Dataset** | Interactive sample scenario | Pre-loaded **3-unit** 2026 baseline dataset | Pre-loaded synthetic **30-unit, 577-transaction** 2027 multi-regional dataset (5 regional vehicle pools + HQ, IT & Procurement rules) |

*Note: Both **Free Core** and **Full Version** are selected from the same [official product page](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README), where current pricing, licensing, and delivery terms are listed.*

## What It Helps You Track

Multi-unit assisted living and senior care operators manage buildings that generate resident revenue independently while sharing corporate administration, regional nursing directors, IT systems, centralized procurement, and regional vehicle pools. This workbook establishes one unified **multi-facility management accounting standard** to resolve seven recurring executive and controller bottlenecks:

| User Question / Financial Pain Point | What the Workbook Handles | Result or Decision Supported |
| ----- | ----- | ----- |
| **How much does each facility truly earn after corporate overhead?** | Calculates unit-level resident revenue, direct operating expenses, allocated shared-cost burden, net income, and profit margin in `03_Unit_PL` (3 units in Free Core; up to **30 active buildings** in Full Version). | Evaluates every facility or operating building on a standardized, comparable monthly and annual P&L basis. |
| **How do we allocate shared expenses without entering them multiple times?** | Records each shared bill once in `01_Transactions` (from simple 3-way splits in Free Core up to regional vehicle pools and 10-way/26-way HQ, IT, and procurement splits in Full Version) and links it to an editable rule ID in `00_Setup`. | Eliminates manual invoice splitting, saves close time, and lets finance adjust allocation percentages centrally without rewriting historical rows. |
| **Are shared costs being double-counted between corporate and unit P&Ls?** | Treats allocation strictly as a reporting lens in `02_Allocation_Engine` and runs a three-way reconciliation across `01_Transactions`, `02_Allocation_Engine`, and `03_Unit_PL` inside `04_Consolidated_PL` (included in both Excel editions). | Prevents a $\$3{,}000$ shared expense from appearing as $-\$6{,}000$ in consolidated results and confirms unit P&Ls roll up cleanly to company net income. |
| **Is a facility underperforming locally or simply carrying heavy corporate overhead?** | Separates **Direct Contribution Margin** from **Allocated Shared Costs** in `03_Unit_PL` and tracks **Shared-Cost Burden** in `05_Dashboard` (plus **Direct Cost Ratio** across all cohorts and rankings in **Full Version**). | Helps CEOs and regional directors distinguish local site efficiency from corporate overhead weight before cutting frontline care budgets. |
| **With 10–30 buildings, which facilities need intervention first?** *(Full Version)* | Groups facilities in `05_Dashboard` by both **Health Status** (`EXCELLENT`, `BELOW TARGET`, `THIN MARGIN`, `LOSS`) and **Action Priority (`P1`–`P6`)**, listing exact unit IDs, revenue share, direct cost ratio, and average net income per unit. | Turns a 30-building portfolio review from raw spreadsheet scrolling into an immediate, prioritized executive action queue. |
| **Are any allocation rules leaving expenses unallocated or over-allocated?** | Audits every active rule in `00_Setup` against a strict $100\%$ closure check (up to **300 rule rows** in Full Version) and blocks non-compliant rules from entering valid calculations. | Stops $95\%$ under-allocations or $105\%$ over-allocations from quietly distorting facility margins. |
| **Will our reporting model break or silently truncate as the portfolio scales?** *(Full Version)* | Expands dynamically up to **30 active units (`D:AG`)** via `TOROW`/`FILTER`, reserves **20,000 engine rows** (through row `20004`), and provides live capacity monitors (`03_Unit_PL!F5` and `02_Allocation_Engine!N9`). | Lets regional operators onboard new buildings cleanly while providing clear, upfront visibility into matrix and engine headroom. |

## Quick Start Workflow

Both Excel editions operate on the same auditable one-directional data chain—**Setup $\rightarrow$ Single-Entry Transactions $\rightarrow$ Dynamic Allocation Engine $\rightarrow$ Unit & Consolidated P&Ls $\rightarrow$ Executive Dashboard**—in four steps:

### Step 1: Define Facilities, Accounts & Editable Allocation Rules (`00_Setup`)

Review the reporting year (**2026** pre-configured in Free Core; **2027** ready out of the box in Full Version), currency, target profit margin, numerical tolerance, facility directory (`tbl_Dim_Unit`—3-unit scope in Free Core; up to **60 rows** in Full Version), chart of accounts (`tbl_Dim_Account` classifying Revenue, Direct, and Shared categories), and reusable shared-cost allocation rules (`tbl_Allocation_Rules`—up to **300 rule rows** in Full Version). Because allocation rules live as editable parameters rather than hardcoded formulas, you can update splits as operations evolve while confirming every active rule displays a valid $100\%$ closure status (`✅ OK`).

### Step 2: Enter or Import Each General Ledger Transaction Once (`01_Transactions`)

Paste raw transactions from QuickBooks, Xero, or your accounting system into `01_Transactions` (`tbl_Transactions`). Record every economic event **exactly once**: tag `Direct` transactions with a single target unit ID, and tag `Shared` transactions with an allocation rule ID. Built-in pre-allocation validation flags invalid amounts, cross-year dates, unmapped accounts, conflicting assignments, or incomplete rules before calculations run.

### Step 3: Review Automated Allocations & Unit-Level Profitability (`02_Allocation_Engine` & `03_Unit_PL`)

With Excel calculation set to **Automatic**, `02_Allocation_Engine` passes valid direct transactions through at $100\%$ and dynamically expands valid shared transactions into unit-level analytical rows (`Source Expense` $\times$ `Allocation %`). In **Full Version**, check the live `Used / Reserved` engine row monitor in **`02_Allocation_Engine!N9`** (reserved through row `20004`) and the `Active Units / Capacity` monitor in **`03_Unit_PL!F5`** (which alerts in red if active units exceed `30`). Toggle between `All-Year` and individual months (`yyyy-mm`) in `03_Unit_PL` to compare direct contribution margin, allocated shared cost, net income, and profit margin per building.

### Step 4: Confirm Zero-Variance Reconciliation & Executive Reviews (`04_Consolidated_PL` & `05_Dashboard`)

Confirm in `04_Consolidated_PL` that Source Expense Total, Allocation Engine Expense Total, and Unit P&L Roll-Up tie out within tolerance (target difference: $\$0$). Then open `05_Dashboard` to review company-wide KPIs and unit rankings (**Free Core** simplified dashboard), or walk leadership through all three decision layers—**(A) Health Status Groups**, **(B) `P1`–`P6` Action Priority Groups**, and **(C) the Enhanced Unit Ranking Ladder** (**Full Version**)—before saving a dated month-end close copy.

> **Browser Demo vs. Excel Editions Scope:** You can explore a simplified walkthrough of Steps 1–3 on sample facilities in the [Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Unit-Management/). Running on your own local accounting exports with full `01_Transactions` validation, three-way `04_Consolidated_PL` auditing, and month-end archiving requires an Excel edition (**Free Core** for 3-unit 2026 reporting, or **Full Version** for 30-unit 2027 capacity and the `P1`–`P6` executive dashboard) via [Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README).

## The Business Logic & Methodology

### The Industry Logic Behind Multi-Facility Cost Allocation (and 4 Costly Blind Spots)

> **Core Principle:** In multi-facility management accounting, **shared-cost allocation is a management reporting lens—never a second company expense**. One source transaction must remain intact in the ledger while controlled rules project it across unit views so that $\text{Source Expense} = \text{Allocated Expense} = \text{Consolidated Expense}$ every single month.

The biggest executive risk in multi-unit reporting is not that Excel fails to calculate a margin—it is presenting leadership with a **polished-looking P&L whose unit numbers do not reconcile to company reality**, or burying critical turnaround properties inside a flat multi-building table. Assisted living controllers and regional operators routinely run into four structural blind spots in ad-hoc spreadsheets:

#### 1. The "Split at Data Entry" Blind Spot (Destroying the Audit Trail)

- **What happens in practice:** *Illustrative example:* Management wants to divide a $\$3{,}000$ shared fleet vehicle invoice across three care facilities, so the bookkeeper manually enters three separate rows ($\$1{,}200$, $\$1{,}050$, and $\$750$) directly into the transaction ledger.
- **Why the common approach fails:** Splitting an invoice during data entry shatters one real supplier bill into three synthetic rows, breaking the 1-to-1 link between bank/AP records and management reports—while creating risks of omissions, typos, or out-of-sync edits.
- **The consequence:** Auditors and executives cannot cleanly trace unit charges back to source invoices, and updating an allocation percentage requires hunting down and manually editing historical rows.
- **How this workbook addresses it:** `01_Transactions` preserves the single $\$3{,}000$ source transaction (`Rule = VEH-001`), while `02_Allocation_Engine` automatically generates the derived unit rows ($40\% \rightarrow \$1{,}200$, $35\% \rightarrow \$1{,}050$, $25\% \rightarrow \$750$) from the centralized rule table.

#### 2. The "Double-Counted Consolidated P&L" Blind Spot (The $-\$6{,}000$ Trap)

- **What happens in practice:** *Illustrative example:* A $\$3{,}000$ shared vehicle expense is recorded under Corporate ($-\$3{,}000$) and also allocated across Unit A ($-\$1{,}200$), Unit B ($-\$1{,}050$), and Unit C ($-\$750$). When the team rolls up Corporate plus all Units into a company-wide summary, both layers get added together.
- **Why the common approach fails:** Without a strict structural boundary between source transactions and allocated unit views, individual unit sheets look plausible on their own while the consolidated statement counts shared expenses twice ($-\$6{,}000$ instead of $-\$3{,}000$).
- **The consequence:** Leadership receives board reports with artificially depressed consolidated profit—or wastes hours every close hunting down why unit P&Ls fail to tie out to the general ledger.
- **How this workbook addresses it:** `04_Consolidated_PL` rolls up directly from the single controlled analytical pipeline and enforces an independent three-way reconciliation ($\text{Source Transactions} = \text{Allocation Engine} = \text{Unit P\&L Roll-Up}$) targeting $\$0$ variance before management reports are finalized.

#### 3. The "95% Is Close Enough" Blind Spot (Leaky Allocation Rules)

- **What happens in practice:** A corporate overhead rule distributes expenses across multiple locations with percentages summing to $95\%$ (leaving $5\%$ orphaned) or $105\%$ (fabricating $5\%$ phantom expense) after a quick budget edit.
- **Why the common approach fails:** A shared expense represents a complete economic event. Leaving even $5\%$ of a $\$3{,}000$ bill unallocated hides $\$150$ from unit managers and inflates building margins; a $105\%$ rule overstates unit costs by $\$150$.
- **The consequence:** Unit results drift away from actual company spending without triggering obvious errors in standard `SUMIFS` sheets.
- **How this workbook addresses it:** `00_Setup` audits every `Rule_ID` total against $100\%$ within `cfg_Tolerance`, and `01_Transactions` blocks any transaction linked to an under-allocated or over-allocated rule from entering valid calculations.

#### 4. The "Blended Margin & Flat List" Blind Spot (Confusing Local Operations with Corporate Overhead)

- **What happens in practice:** Management scans a flat spreadsheet of facilities, sees one site reporting a weak net margin, and assumes its local administrator is overspending on frontline care staff—without distinguishing direct cost pressure from absorbed corporate overhead or ranking which properties need urgent intervention.
- **Why the common approach fails:** Headline net margin blends site-controlled direct expenses with allocated corporate overhead, and once a portfolio grows past a handful of sites, an ungrouped list forces executives to mentally triage dozens of buildings every month.
- **The consequence:** Executives apply blunt cost-cutting mandates across buildings without seeing whether margin drag comes from local direct costs or corporate allocation weights—and lose focus on the highest-priority loss-making units.
- **How this workbook addresses it:** Both editions isolate **Direct Contribution Margin** ($\text{Revenue} - \text{Direct Expense}$) before deducting **Allocated Shared Cost** in `03_Unit_PL` and track **Shared-Cost Burden** in `05_Dashboard`. **Full Version** adds **Direct Cost Ratio** across all views, groups portfolios by **Health Status** and **`P1`–`P6` Action Priority**, and highlights urgent `P1`/`P2` priorities in red and top-performing `P6` units in green.

> **Executive Governance Boundary — Policy vs. Execution:** Excel cannot decide whether a regional vehicle pool *should* be split by mileage, trips, or bed count, nor which corporate expenses belong in unit P&Ls. **Leadership defines the allocation policy; this workbook enforces it with mathematical discipline.** Separating commercial judgment from repeatable spreadsheet execution keeps finance reviews focused on operational decisions rather than formula debugging.

### Why Understanding Cost Allocation Is Easy — But Applying It Yourself Breaks Down

Multiplying an invoice by $40\%$ or summing facility revenues is simple arithmetic. Maintaining a trustworthy multi-facility P&L model across recurring monthly closes breaks down in DIY spreadsheets because seven operational controls must stay synchronized simultaneously:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| ----- | ----- | ----- |
| **1-to-1 Direct vs. 1-to-Many Shared Expansion** | Mixing direct building charges and multi-facility corporate bills in one flat table requires fragile manual row duplication every month. | Uses dynamic `LET`, `FILTER`, `REDUCE`, `LAMBDA`, `VSTACK`, and `HSTACK` logic in `02_Allocation_Engine` to pass direct rows at $100\%$ and expand shared rows by rule automatically. |
| **Complex Multi-Pool & Variable Rule Scopes** | Scaling across multiple sites introduces regional vehicle pools alongside HQ, IT, and procurement pools spanning different subsets of units; hardcoded splits break immediately. | Treats every rule as an editable business object in `00_Setup` (scaled to **300 rule rows** in Full Version) so downstream reports update automatically when splits change. |
| **Rule Integrity ($100\%$ Closure)** | Manual percentage columns edited during quarterly or annual updates easily drift to $95\%$ or $105\%$ without raising visible alerts. | Audits every `Rule_ID` in `00_Setup` against `cfg_Tolerance` and rejects transactions referencing invalid rules in `01_Transactions`. |
| **Pre-Calculation Transaction Hygiene** | Negative amounts, cross-year dates, unknown account codes, or revenue tagged as shared expense silently corrupt downstream `SUMIFS`. | Runs multi-condition `IFS()` validation in `01_Transactions` so only clean (`✅ 校验通过` / Pass) transactions enter `02_Allocation_Engine`. |
| **Portfolio Growth & Silent Range Truncation** | Acquiring new buildings forces inserting P&L columns manually, and under-sized `SUMIFS` ranges (such as 5,000 rows across 30 units over 12 months) silently drop late-year rows. | **Full Version** expands up to **30 active units (`D:AG`)** dynamically via `TOROW(FILTER(...))`, scans up to **row `20004`** (20,000 allocated rows), and displays live capacity alerts in `03_Unit_PL!F5` and `02_Allocation_Engine!N9`. |
| **Double-Counting & Three-Way GL Verification** | Manual consolidations rarely check whether source exports, intermediate allocations, and final facility roll-ups match to the cent. | Computes $\lvert \text{Source} - \text{Engine} \rvert + \lvert \text{Engine} - \text{Unit Roll-Up} \rvert$ in `04_Consolidated_PL` against `cfg_Tolerance` to enforce zero-variance consolidation. |
| **Executive Triage Across Dozens of Units** | Reviewing 20–30 facility P&Ls one tab at a time makes it hard to spot which cohort drives losses or requires immediate intervention. | **Full Version** aggregates all active units in `05_Dashboard` by **Health Status** and **`P1`–`P6` Action Priority**, plus an enhanced ranking table with Direct Cost Ratio and Action Recommendations. |

### Everyday DIY Spreadsheets vs. This Workbook

Experienced controllers can build ad-hoc allocation tabs from scratch given enough hours each close. The practical difference is **lightweight maintainability, explicit capacity guardrails, unbroken source-to-P&L traceability, and action-ready executive reporting**:

| Real-World Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It |
| ----- | ----- | ----- |
| **Recording Shared Corporate & Resource Bills** | Manually splitting one supplier invoice across multiple building tabs during data entry, breaking the source audit trail. | Imports each source transaction once in `01_Transactions` and expands shared bills dynamically via editable, validated rules. |
| **Preventing Double-Counting & Unallocated Drift** | Percentage splits typed into cells with no automated $100\%$ check and separate consolidation tabs that risk counting shared bills twice. | Enforces centralized $100\%$ rule validation in `00_Setup` and verifies $\text{Source} = \text{Engine} = \text{Unit Roll-Up}$ in `04_Consolidated_PL`. |
| **Scaling From 3 to 30 Buildings Safely** | Sprawling 20–35 tab custom files that break when new facilities open or silently truncate formulas when annual allocated rows grow past a few thousand lines. | Start on 3 buildings in **Free Core** or scale up to **30 active facilities** and **20,000 engine rows** in **Full Version**—still inside **6 clean worksheets** with live `F5` and `N9` capacity monitors. |
| **Triaging Facility Performance for Leadership** | Reviewing a single bottom-line margin per building in a flat table without separating direct cost pressure from corporate overhead or prioritizing actions. | Separates Contribution Margin and Shared-Cost Burden in both editions, and adds Health Status cohorts, `P1`–`P6` Action Priorities, and Direct Cost Ratio rankings in **Full Version**—while keeping allocation policy and statutory GL sign-off under your finance team's control. |

## Who Uses It & Supported Scenarios

### Intended Users

- **Small Multi-Facility Operators (2–3 Buildings) — *Free Core or Full Version*:** Establish clean single-entry cost allocation, unit-level P&Ls, and reconciled consolidated reporting on a 2026 baseline without building formulas from scratch.
- **Regional Directors, CEOs & Multi-Facility Founders (4–30 Buildings) — *Full Version*:** Get fast, trustworthy answers to *"How is each unit performing?"*, *"How is the company performing overall?"*, and *"Which buildings need `P1`/`P2` attention now?"* without enterprise ERP customization.
- **Financial Controllers & CFOs:** Run disciplined month-end closes with an unbroken audit trail and three-way reconciliation from GL transaction to consolidated P&L.
- **Management Accountants:** Eliminate manual spreadsheet overhead splitting while enforcing $100\%$ rule closure, monitoring engine capacity, and preventing double-counting.
- **Senior Living Owners & Investors:** Compare standardized facility margins, shared-cost burdens, and health cohorts across a multi-property portfolio in a familiar offline spreadsheet.

### Supported Scenarios

- **Monthly & Annual Month-End Close (MEC):** Converting accounting exports (such as QuickBooks, Xero, or ERP transaction dumps) into reconciled facility-by-facility P&Ls and consolidated board summaries (2026 pre-configured in Free Core; 2027 ready out of the box in Full Version).
- **Regional & Multi-Pool Overhead Reviews *(Full Version)*:** Managing multi-tiered shared expenses—such as 5 regional vehicle pools alongside company-wide HQ administration, IT, and centralized procurement—without manual invoice splitting.
- **Portfolio Expansion & New Unit Onboarding *(Full Version)*:** Scaling smoothly up to **30 active facilities** without redesigning worksheets or rewriting summary formulas.
- **Executive Portfolio Triage (`P1`–`P6`) *(Full Version)*:** Pinpointing loss-making and thin-margin buildings alongside top-performing benchmarks to focus regional operational reviews.
- **M&A Due Diligence & Annual Budgeting:** Normalizing historical direct vs. shared expenses across target properties or establishing transparent shared-cost baselines for upcoming fiscal years.

### Scope Boundaries & Limitations

Both workbook editions are **offline multi-unit management-accounting, shared-cost allocation, and profitability reporting engines** in Microsoft Excel. Understanding the edition capacity boundaries, Excel requirements, and governance limits ensures smooth adoption:

- **Edition Capacity Boundaries:**
  - **Free Core (`.xlsx`):** Scoped for **3 active units**, pre-configured for **full-year 2026**, with the simplified executive dashboard. Designed for smaller operators and core workflow validation.
  - **Full Version (`.xlsx`) — Live-Monitored Capacity:**
    - **Active Facilities in Unit P&L Matrix (`03_Unit_PL`):** Supports up to **30 active units** simultaneously (`D:AG`). Cell **`03_Unit_PL!F5`** displays `Active Units / Capacity` and turns red if active units exceed 30.
    - **Setup Master Tables (`00_Setup`):** Supports up to **60 rows** in `tbl_Dim_Unit` (allowing historical/inactive buildings alongside active units) and up to **300 rows** in `tbl_Allocation_Rules`.
    - **Allocation Engine Scan Ceiling (`02_Allocation_Engine`):** Downstream `SUMIFS` formulas scan through **row `20004`** (**20,000 reserved analytical rows**). Because a single shared transaction expands into multiple unit rows (e.g., 30 facilities over a full year typically generate roughly **4,000–6,000** allocated engine rows), cell **`02_Allocation_Engine!N9`** displays live `Used / Reserved` rows so you always know remaining headroom. For portfolios exceeding 30 active buildings or 20,000 annual allocated rows, split into regional or separate annual workbooks.
- **What Requires Management Policy (Not Software):** Selecting which costs are direct vs. shared, deciding which units share corporate overhead, and determining whether a shared resource (such as a vehicle pool) should be allocated by mileage, trips, headcount, or bed count remain leadership policy decisions. The workbook executes and validates the rules your team defines.
- **Out of Scope by Design:** Not intended to replace statutory bookkeeping software, a formal general-ledger system of record, clinical/resident billing ERPs (such as Yardi or PointClickCare), payroll processing, tax-filing platforms, or a real-time multi-user database accounting system.
- **Excel Compatibility:** Relies on modern Excel dynamic-array and lambda functions (`LET`, `FILTER`, `UNIQUE`, `SORT`, `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, `CHOOSECOLS`). Requires **Microsoft 365** (Windows or Mac), **Excel 2024**, or **Excel for the Web**; Excel 2016, Excel 2019, and **perpetual Excel 2021** (which does not natively support `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, or `CHOOSECOLS`) are not supported.

## Technical Details

Expand the reference block below to inspect the shared six-worksheet data pipeline, edition-specific capacity specifications, the Full Version three-section dashboard layout, pre-loaded sample datasets (3-unit Free Core vs. 30-unit Full Version), core formulas, validation controls, and monthly close SOP.

<details>
<summary><strong>Expand Technical Reference: Shared Architecture, Edition Specs, Dashboard Layout, Sample Datasets, Formulas &amp; Monthly SOP</strong></summary>

### Shared Workbook Architecture (6 Worksheets Across One-Directional Flow)

```text
00_Setup  [Free Core: 3 Units / 2026  |  Full Version: 60-row Unit Master / 300-row Rules / 2027]
   │
   ├── System parameters (analysis year, target margin, tolerance)
   ├── Unit master data (tbl_Dim_Unit)
   ├── Account master data (tbl_Dim_Account)
   └── Shared-cost allocation rules (tbl_Allocation_Rules)
          │
          ▼
01_Transactions  [Single-Entry Source Ledger + Pre-Allocation Gatekeeper]
   │
   ├── Direct transactions
   └── Shared transactions
          │
          ▼
02_Allocation_Engine  [Full Version: 20,000 Reserved Rows (to Row 20004) | N9 Used/Reserved Monitor]
   │
   ├── Direct -> 1-to-1 unit assignment
   └── Shared -> 1-to-many rule-based expansion
          │
          ├──────────────────────────────┐
          ▼                              ▼
03_Unit_PL                              04_Consolidated_PL
   │  (Free Core: 3 Units)                 │
   │  (Full Version: D:AG = 30 Units,      ├── Consolidated P&L
   │   F5 Active Units / Capacity)         ├── Source total
   ├── Unit revenue                        ├── Allocated total
   ├── Direct cost                         ├── Unit roll-up
   ├── Contribution margin                 └── Three-Way Reconciliation ($0 target)
   ├── Allocated shared cost
   ├── Total cost
   └── Net income
          │
          └───────────────┐
                          ▼
                   05_Dashboard
                      ├── Free Core: Simplified KPI, Unit Ranking & Burden Summary
                      └── Full Version:
                            ├── A. Health Status Group Summary
                            ├── B. Action Priority Summary (P1–P6)
                            └── C. Enhanced Unit Ranking Ladder (+ Direct Cost Ratio & Action)
```

| Sheet | Role | Free Core Specification | Full Version Specification |
| ----- | ----- | ----- | ----- |
| `00_Setup` | Configuration & Master Data | `cfg_AnalysisYear` pre-set to **2026**; 3-unit baseline setup & $100\%$ rule checks | `cfg_AnalysisYear` pre-set to **2027**; **60-row** `tbl_Dim_Unit` and **300-row** `tbl_Allocation_Rules` |
| `01_Transactions` | Source Data & Gatekeeper | Single-entry `tbl_Transactions` with pre-allocation validation | Same core gatekeeper validated across multi-regional rule pools |
| `02_Allocation_Engine` | Calculation Engine | Dynamic 1-to-1 & 1-to-many expansion | Expanded `SUMIFS` scan ceiling through **row `20004`** (20,000 reserved rows) + live `Used / Reserved` readout in **`N9`** |
| `03_Unit_PL` | Unit Profitability | Dynamic monthly (`2026-01`–`2026-12`) or `All-Year` P&L across **3 active units** | Dynamic monthly (`2027-01`–`2027-12`) or `All-Year` P&L across **30 active units (`D:AG`)** + `Active Units / Capacity` monitor in **`F5`** (red alert if $> 30$) |
| `04_Consolidated_PL` | Consolidation & Audit | Company-wide P&L + three-way reconciliation ($\text{Source} = \text{Engine} = \text{Unit Roll-Up}$) | Same three-way reconciliation scaled to 30-unit roll-ups |
| `05_Dashboard` | Executive Decision View | **Simplified Dashboard:** Company KPIs, core unit rankings, and shared-cost burden | **3-Section Deep Navy Dashboard:** (A) Health Status Groups, (B) `P1`–`P6` Action Priority Groups, (C) Enhanced Unit Ranking Ladder |

**End-to-End Audit Path:** `Source Transaction -> Allocation Rule -> Target Unit + Applied Rate -> Allocated Amount -> Unit P&L -> Consolidated P&L -> Three-Way Reconciliation -> Executive Dashboard`.

### Full Version Redesigned Executive Dashboard (`05_Dashboard`)

Retaining the workbook's deep navy visual hierarchy (introducing no extraneous colors), the **Full Version** upgrades `05_Dashboard` into three synchronized layers:

1. **Section A — Grouped by Health Status (`EXCELLENT`, `BELOW TARGET`, `THIN MARGIN`, `LOSS`):** Displays for every health cohort: **Unit Count**, **Revenue**, **Net Income**, **Net Margin**, **Revenue Share**, **Direct Cost Ratio**, **Shared-Cost Burden**, **Unit Share**, **Average Net Income per Unit**, and the exact **Unit IDs** belonging to that group.
2. **Section B — Grouped by Action Priority (`P1`–`P6`):** Displays the identical diagnostic metrics organized strictly by management action priority (`P1` through `P6`). Purposeful visual coding highlights urgent intervention tiers **`P1`/`P2` in red** and benchmark **`P6` in green**, keeping intermediate tiers unshaded for clean executive scanning.
3. **Section C — Enhanced Unit Ranking Ladder:** Positioned beneath the two summary tables, the full facility leaderboard now includes **Direct Cost Ratio** and **Action Recommendation** columns alongside revenue, direct cost, shared cost, net income, margin, and burden metrics.

### Pre-Loaded Sample Datasets (Free Core vs. Full Version)

#### 1. Free Core Baseline Example (3 Active Facilities — 2026)

*Illustrative 3-facility allocation logic showing how single-entry direct contribution and shared-cost absorption combine without double-counting (sample figures only):*

| Unit | Resident Revenue | Direct Expense | Contribution Margin | Vehicle ($\$3{,}000$: $40\%/35\%/25\%$) | Corporate ($\$24{,}000$: $25\%/35\%/40\%$) | Total Shared Cost | Net Income | Net Margin |
| ----- | -----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
| **Unit A** | $\$180{,}000$ | $\$126{,}000$ | $\$54{,}000$ | $\$1{,}200$ | $\$6{,}000$ | $\$7{,}200$ | $\$46{,}800$ | $26.0\%$ |
| **Unit B** | $\$150{,}000$ | $\$112{,}500$ | $\$37{,}500$ | $\$1{,}050$ | $\$8{,}400$ | $\$9{,}450$ | $\$28{,}050$ | $18.7\%$ |
| **Unit C** | $\$120{,}000$ | $\$96{,}000$ | $\$24{,}000$ | $\$750$ | $\$9{,}600$ | $\$10{,}350$ | $\$13{,}650$ | $11.4\%$ |
| **Total** | **$\$450{,}000$** | **$\$334{,}500$** | **$\$115{,}500$** | **$\$3{,}000$** | **$\$24{,}000$** | **$\$27{,}000$** | **$\$88{,}500$** | **$19.7\%$** |

#### 2. Full Version Synthetic Multi-Regional Benchmark (30 Active Units — 2027)

*Note: The pre-loaded 30-unit dataset in **Full Version** is **synthetically designed** to demonstrate realistic multi-regional scale and executive triage—its revenue and profit distribution do not represent actual operating results of any real company.*

- **Portfolio & Transaction Scope:** Preserves the baseline 4 facilities (85 transactions) intact and expands the portfolio with **26 additional facilities (`UNIT-F` through `UNIT-AE`, 492 transactions)**—totaling **30 active units** and **577 sample transactions** across full-year **2027**.
- **Shared-Cost Rule Examples Included:** Demonstrates **5 regional vehicle pools** plus **HQ Administration, IT, and Procurement** shared-cost pools using 26-way and 10-way allocation rule structures.
- **Consolidated Synthetic Benchmark:** Total company revenue of **$\$14{,}792{,}549$** with a consolidated net profit margin of **$11.6\%$**.
- **Sample Health & Action Distribution (30 Active Units):**

| Health Status | Unit Count | Mapped Action Priority | Visual Highlight |
| ----- | -----: | ----- | ----- |
| `EXCELLENT` | $8$ | `P6` | Green |
| `BELOW TARGET` | $11$ | `P5` | Unshaded |
| `THIN MARGIN` | $7$ | `P3` | Unshaded |
| `LOSS` | $4$ | `P1` | Red |
| *(Triggered when applicable)* | $0$ | `P2` / `P4` | Red (`P2`) / Unshaded (`P4`) |

### Browser Trial Architecture vs. Excel Editions

The GitHub Pages trial (`https://hyvoid.github.io/Multi-Unit-Management/`) provides a client-side interactive walkthrough of multi-facility shared-cost allocation and unit profitability. It does not replicate the six-worksheet Excel architecture, `tbl_Transactions` pre-allocation validation rules, `04_Consolidated_PL` three-way reconciliation, Free Core local 2026 close archiving, or Full Version 30-unit / 20,000-row capacity and `P1`–`P6` dashboard groups.

### Formula Reference

*(Note: Core formulas are shared across both editions; **Full Version** extends range ceilings to row `20004` and column `AG`, adds live capacity monitors in `03_Unit_PL!F5` and `02_Allocation_Engine!N9`, and adds the grouped Health Status and `P1`–`P6` summaries in `05_Dashboard`. Certain status/alert string literals in the reference snippets below reflect implementation labels and should match the language/labels of the delivered workbook.)*

#### 1. `00_Setup` — Allocation Rule Controls

```excel
' Rule total by allocation ID
=SUMIFS(tbl_Allocation_Rules[Rule_Percent], tbl_Allocation_Rules[Rule_ID], [@Rule_ID])

' Rule status check (100% +/- cfg_Tolerance)
=LET(
    total_pct, [@[Rule_Total_Check]],
    tolerance, cfg_Tolerance,
    diff, total_pct - 1,
    IF(ABS(diff) <= tolerance, "✅ OK", IF(diff < 0, "⚠️ 欠分配", "❌ 超额分配"))
)

' Unique rule audit summary
=LET(
    u_rules, UNIQUE(tbl_Allocation_Rules[Rule_ID]),
    rule_desc, XLOOKUP(u_rules, tbl_Allocation_Rules[Rule_ID], tbl_Allocation_Rules[Rule_Desc]),
    rule_sum, MAP(u_rules, LAMBDA(r, SUMIFS(tbl_Allocation_Rules[Rule_Percent], tbl_Allocation_Rules[Rule_ID], r))),
    rule_chk, IF(ABS(rule_sum - 1) <= cfg_Tolerance, "✅ 闭环", "❌ 异常需核查"),
    HSTACK(u_rules, rule_desc, rule_sum, rule_chk)
)
```

#### 2. `01_Transactions` — Source Enrichment & Pre-Allocation Validation

```excel
' Accounting month & account master lookups
=TEXT([@Tx_Date], "yyyy-mm")
=XLOOKUP([@Tx_Account_Code], tbl_Dim_Account[Dim_Account_Code], tbl_Dim_Account[Dim_Account_Name], "⚠️ 未知科目")
=XLOOKUP([@Tx_Account_Code], tbl_Dim_Account[Dim_Account_Code], tbl_Dim_Account[Dim_Account_Category], "⚠️ 未知类别")

' Transaction validation gate
=LET(
    cost_type, [@Tx_Cost_Type],
    acct_cat, [@Tx_Calc_Category],
    unit_id, [@Tx_Direct_Unit_ID],
    rule_id, [@Tx_Allocation_Rule_ID],
    amt, [@Tx_Amount],
    tx_year, YEAR([@Tx_Date]),
    target_year, cfg_AnalysisYear,
    rule_status, XLOOKUP(rule_id, tbl_Allocation_Rules[Rule_ID], tbl_Allocation_Rules[Rule_Status], "规则不存在"),
    IFS(
        amt <= 0, "❌ 金额必须大于零",
        tx_year <> target_year, "⚠️ 跨年凭证",
        acct_cat = "⚠️ 未知科目", "❌ 科目代码未在维表中定义",
        AND(cost_type = "Direct", ISBLANK(unit_id)), "❌ 直接归属项缺少归属机构",
        AND(cost_type = "Direct", NOT(ISBLANK(rule_id))), "❌ 直接归属项不可指定分摊规则",
        AND(cost_type = "Shared", ISBLANK(rule_id)), "❌ 共享项缺少分摊规则编码",
        AND(cost_type = "Shared", NOT(ISBLANK(unit_id))), "❌ 共享项不可指定单一机构",
        AND(cost_type = "Shared", rule_status <> "✅ OK"), "❌ 关联分摊规则未达100%或不存在",
        AND(acct_cat = "Revenue", cost_type = "Shared"), "❌ 营业收入科目不支持设为共享分摊",
        TRUE, "✅ 校验通过"
    )
)
```

#### 3. `02_Allocation_Engine`, `03_Unit_PL`, `04_Consolidated_PL` & `05_Dashboard`

- **Allocation Engine (`02_Allocation_Engine`):** `=ROUND(row_amt * target_pcts, 2)` — filters `tbl_Transactions` for valid rows, passes `Direct` rows at $100\%$, expands `Shared` rows against `tbl_Allocation_Rules` using `REDUCE`, `LAMBDA`, `HSTACK`, `VSTACK`, and `EXPAND`, and assigns sequential allocation IDs. In **Full Version**, downstream `SUMIFS` scan through **row `20004`** with live `Used / Reserved` tracking in **`N9`**.
- **Dynamic Active Unit Columns (`03_Unit_PL`):**

```excel
=TOROW(FILTER(tbl_Dim_Unit[Dim_Unit_ID], tbl_Dim_Unit[Dim_Unit_Status] = "Active"))
```

  In **Full Version**, the matrix spans **`D:AG` (30 active units)** and cell **`03_Unit_PL!F5`** monitors `Active Units / Capacity`, turning red whenever active units exceed `30`.
- **Three-Way Reconciliation (`04_Consolidated_PL`):** Compares Source Expense Total (`I5`), Allocation Engine Expense Total (`I6`), and Unit P&L Roll-Up (`I7`) via `=ABS(I5 - I6) + ABS(I6 - I7)` against `cfg_Tolerance`.
- **Executive Dashboard (`05_Dashboard`):** Free Core displays company KPIs, core unit rankings, and shared-cost burden ratios. **Full Version** adds **(A) Health Status Group Summary** and **(B) `P1`–`P6` Action Priority Summary**, followed by **(C) the Enhanced Unit Ranking Ladder** (`HSTACK` / `SORT`) with **Direct Cost Ratio** and **Action Recommendation** columns.

### Validation Rules & Capacity Controls

| Field / Control | Rule | Error / Alert Behavior |
| ----- | ----- | ----- |
| `Tx_ID` & `Tx_Date` | Unique source transaction ID; valid Excel date; year matching `cfg_AnalysisYear` (**2026** Free Core / **2027** Full Version) | Duplicate check required; invalid date breaks period grouping; cross-year triggers `⚠️` warning |
| `Tx_Amount` | Must be $> 0$ | Rejected from valid calculation population |
| `Tx_Account_Code` & `Tx_Cost_Type` | Account exists in `tbl_Dim_Account`; `Tx_Cost_Type` is `Direct` or `Shared`; Revenue cannot be `Shared` | Rejected with explicit account or classification error |
| Direct vs. Shared Assignment | `Direct` requires `Tx_Direct_Unit_ID` and blank rule; `Shared` requires `Tx_Allocation_Rule_ID` and blank unit | Conflicting or missing assignments rejected prior to allocation |
| Shared Allocation Rule (`Rule_ID`) | Exists in `tbl_Allocation_Rules` (up to 300 rows in Full Version) and sums to $100\%$ within `cfg_Tolerance` | Under- or over-allocated rules flagged and blocked from normal allocation |
| Matrix & Engine Capacity Monitors *(Full Version)* | Active units $\le 30$ (`03_Unit_PL!F5`); allocated engine rows $\le 20{,}000$ (`02_Allocation_Engine!N9`, through row `20004`) | `F5` turns red when active units exceed `30`; `N9` tracks live `Used / Reserved` rows to prevent silent truncation |
| Active Unit & Spill Hygiene | Target unit exists in `tbl_Dim_Unit`; spill ranges unobstructed; formulas not overwritten | Unmapped units excluded from roll-ups; blocked ranges trigger `#SPILL!` |
| Three-Way Reconciliation | $\lvert \text{Source} - \text{Engine} \rvert + \lvert \text{Engine} - \text{Unit Roll-Up} \rvert \le \text{cfg\_Tolerance}$ | Consolidated audit status flags red review alert |

### Standard Monthly Operating Procedure & Troubleshooting

1. **Review Parameters & Allocation Rules (`00_Setup`):** Confirm analysis year (**2026** in Free Core / **2027** in Full Version), active facilities, account master, and $100\%$ rule closure.
2. **Load Transactions (`01_Transactions`):** Enter or import direct and shared transactions once (never split shared bills manually at entry).
3. **Clear Validation Alerts (`01_Transactions`):** Filter audit alerts and resolve all errors before reviewing P&Ls.
4. **Check Capacity Monitors *(Full Version)* (`02_Allocation_Engine!N9` & `03_Unit_PL!F5`):** Confirm allocated rows sit comfortably within the 20,000-row ceiling and active units stay within the 30-column matrix.
5. **Confirm Three-Way Reconciliation (`04_Consolidated_PL`):** Verify the green balanced state ($\text{Variance} \le \text{cfg\_Tolerance}$) prior to management reporting.
6. **Review Unit Profitability & Executive Dashboard (`03_Unit_PL` & `05_Dashboard`):** Switch between `All-Year` and individual months, then review the simplified dashboard (**Free Core**) or walk leadership through Health Status cohorts, `P1`–`P6` Action Priorities, and the Enhanced Unit Ranking Ladder (**Full Version**).

- **Multi-User Editing Guidance:** Suitable for shared storage on OneDrive or SharePoint for routine transaction entry, but restrict `00_Setup` rule edits and month-end reconciliation sign-off to a single controlled owner during close.
- **Troubleshooting:** Clear any values, spaces, or merged cells blocking `#SPILL!` ranges; verify `Dim_Unit_Status = "Active"` if a new facility column does not appear in `03_Unit_PL`; if `03_Unit_PL!F5` turns red in Full Version, archive inactive buildings or split into regional workbooks; trace red reconciliation alerts back through `01_Transactions` $\rightarrow$ `00_Setup` $\rightarrow$ `02_Allocation_Engine` $\rightarrow$ `03_Unit_PL` rather than manually overriding summary cells.

</details>

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Assisted Living Cost Allocation bug report form](https://github.com/HyVoid/Multi-Unit-Management/issues/new?template=bug-report.yml) *(include your edition—Free Core or Full Version—workbook version, Excel version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, resident identities or health/care records, facility addresses, actual facility P&Ls, staff payroll or nursing schedules, vendor contracts, or accounting credentials in public GitHub issues or discussions. Use fictional unit codes, account numbers, and transaction figures. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—test with synthetic data whenever uncertain.*

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook (Free Core & Full Version):** [View Assisted Living Facility Cost Allocation Model in the Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

If your multi-facility management accounting workflow connects to cross-entity expense distribution, rolling cash-flow forecasting, integrated three-statement modeling, or workforce payroll capacity, these adjacent tools cover related financial decisions:

- [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — Distributes shared corporate and vendor invoices across multiple legal entities and operating assets using configurable, auditable methodologies.
- [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) — Forecasts short- and medium-term cash liquidity under changing facility operating, staffing, and financing assumptions.
- [**3-statement-financial-forecast**](https://github.com/HyVoid/3-statement-financial-forecast) — Links income statement, balance sheet, and cash flow forecasts with working capital and debt schedules for portfolio-level planning.
- [**workforce-payroll-planning-**](https://github.com/HyVoid/workforce-payroll-planning-) — Consolidates payroll spending, contracted hours, overtime ratios, and staffing utilization across departments and facilities.

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [`LICENSE`](LICENSE) file for the complete license text. You are free to use, modify, reproduce, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Assisted Living Facility Cost Allocation Model in the Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README) to compare Free Core and Full Version editions, inspect workbook previews, and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
