# Assisted Living Cost Allocation & Management Accounting Excel Template for Multi-Facility Operators

A lightweight **Multi-Unit Financial Reporting & Cost Allocation Engine (`.xlsx`)** built for multi-facility assisted living operators, CEOs, CFOs, financial controllers, management accountants, and regional directors. Designed around one discipline—**One Source Transaction $\rightarrow$ Controlled Allocation $\rightarrow$ Unit Profitability $\rightarrow$ Reconciled Consolidated Reporting**—it turns single-entry general-ledger transactions into **unit-level profit and loss (P&L) statements**, **direct contribution margins vs. shared-cost burdens**, **editable allocation rules validated to $100\%$**, and a **three-way consolidated reconciliation targeting $\$0$ variance** across six structured worksheets offline.

Rather than functioning as a generic expense tracker or a fragile 15-tab spreadsheet, this workbook gives leadership **multiple management views from one source transaction**—reliably answering two executive questions every month without double-counting a single dollar: ***"How is each facility actually performing?"*** and ***"How is the company performing overall?"***

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Unit-Management/) — Explore a representative multi-facility cost allocation and unit-profitability workflow in your browser to see how single-entry shared expenses, editable allocation percentages, and facility margins interact. This browser trial demonstrates the problem-solving process; it does not include the full six-worksheet Excel architecture, structured `tbl_*` audit tables, three-way general-ledger reconciliation, or permanent month-end close archiving.

**Use the Excel workbench:** [Get the Assisted Living Cost Allocation Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README) — Run recurring monthly and annual closes locally on your own accounting exports while keeping resident revenue, staffing costs, facility margins, and corporate overhead schedules completely offline.

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to walk through how shared-cost allocation rules shape facility net income before you adopt the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline management-accounting engine built across **six interconnected worksheets** (`00_Setup`, `01_Transactions`, `02_Allocation_Engine`, `03_Unit_PL`, `04_Consolidated_PL`, and `05_Dashboard`)—delivering full rule governance, double-counting controls, and scalable multi-building reporting without ERP complexity.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| ----- | ----- | ----- |
| **Best For** | Exploring multi-facility overhead allocation and unit profitability logic on sample figures | Running recurring monthly closes, multi-building P&Ls, and reconciled consolidated reporting locally |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local drive; facility revenues, payroll/nursing costs, and GL exports stay in your own files |
| **Save & Month-End Close Archiving** | Session-based trial only; does not retain close records | Save dated local workbook copies for every monthly or annual reporting period |
| **Centralized Setup & Editable Allocation Rules** | Representative preset rules | Dedicated `00_Setup` managing active units, chart of accounts, tolerances, and editable $100\%$ validated allocation rules (`CORP-001`, `VEH-001`, etc.) |
| **Single-Entry Transaction Ledger** | Simplified sample input | Dedicated `01_Transactions` recording each direct or shared expense once with automated pre-allocation gatekeeping |
| **Dynamic 1-to-Many Allocation Engine** | Basic demonstration | Automated `02_Allocation_Engine` expanding shared transactions across selected facilities via `REDUCE`, `LAMBDA`, `VSTACK`, and `HSTACK` |
| **Unit P&L & Contribution Separation** | Representative facility summary | Dynamic `03_Unit_PL` auto-expanding active buildings (`TOROW`) and separating Direct Contribution Margin from Shared-Cost Burden |
| **Zero-Double-Counting Three-Way Reconciliation** | — | Dedicated `04_Consolidated_PL` verifying $\text{Source Transactions} = \text{Allocation Engine} = \text{Unit Roll-Up}$ within tolerance (target variance: $\$0$) |
| **Executive Ranking & Burden Dashboard** | Basic visual output | Automated `05_Dashboard` answering company-wide and per-unit performance, ranking margins, and surfacing burden alerts |
| **Multi-Building Growth Scalability** | Fixed sample facilities | Add new assisted living units in `00_Setup` without redesigning sheets or rewriting summary formulas |

*Note: Current pricing, licensing, and delivery terms for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README).*

## What It Helps You Track

Multi-unit assisted living and senior care operators manage buildings that generate resident revenue independently while sharing corporate administration, regional nursing directors, fleet vehicles, HR, and marketing. This workbook establishes one unified **multi-facility management accounting standard** to resolve six recurring executive and controller bottlenecks:

| User Question / Financial Pain Point | What the Workbook Handles | Result or Decision Supported |
| ----- | ----- | ----- |
| **How much does each facility truly earn after corporate overhead?** | Calculates unit-level resident revenue, direct operating expenses, allocated shared-cost burden, net income, and profit margin in `03_Unit_PL`. | Evaluates every facility or operating building on a standardized, comparable monthly and annual P&L basis. |
| **How do we allocate shared expenses without entering them multiple times?** | Records each shared bill once in `01_Transactions` (e.g., a $\$10{,}000$ corporate overhead bill split $25\%/30\%/20\%/25\%$ across four units, or a $\$3{,}000$ shared vehicle split $40\%/35\%/25\%$ across three units) and assigns an editable rule ID. | Eliminates manual invoice splitting, saves close time, and lets finance adjust allocation percentages centrally without rewriting historical rows. |
| **Are shared costs being double-counted between corporate and unit P&Ls?** | Treats allocation strictly as a reporting lens in `02_Allocation_Engine` and runs a three-way reconciliation across `01_Transactions`, `02_Allocation_Engine`, and `03_Unit_PL` inside `04_Consolidated_PL`. | Prevents a $\$3{,}000$ shared expense from appearing as $-\$6{,}000$ in consolidated results and confirms unit P&Ls roll up cleanly to company net income. |
| **Is a facility underperforming locally or simply carrying heavy corporate overhead?** | Separates **Direct Contribution Margin** from **Allocated Shared Costs** in `03_Unit_PL` and computes a **Shared Burden Ratio** in `05_Dashboard`. | Helps CEOs and regional directors distinguish local site efficiency from corporate overhead weight before cutting frontline care budgets. |
| **Are any allocation rules leaving expenses unallocated or over-allocated?** | Audits every active rule in `00_Setup` against a strict $100\%$ closure check (within configured numerical tolerance) and blocks non-compliant rules from entering valid calculations. | Stops $95\%$ under-allocations or $105\%$ over-allocations from quietly distorting facility margins. |
| **Will our reporting model break when we open or acquire another building?** | Uses structured Excel Tables (`tbl_*`) and dynamic array lookups (`TOROW`/`FILTER`) driven from `00_Setup`. | Lets operators add new facilities and new allocation rules cleanly without rebuilding worksheets every time the portfolio grows. |

## Quick Start Workflow

The workbook runs on a strict, auditable one-directional data chain—**Setup $\rightarrow$ Single-Entry Transactions $\rightarrow$ Dynamic Allocation Engine $\rightarrow$ Unit & Consolidated P&Ls $\rightarrow$ Executive Dashboard**—in four steps:

### Step 1: Define Facilities, Accounts & Editable Allocation Rules (`00_Setup`)

Configure your reporting currency, analysis year, target profit margin, numerical reconciliation tolerance, active assisted living units (`tbl_Dim_Unit`), chart of accounts (`tbl_Dim_Account` classifying Revenue, Direct, and Shared categories), and reusable shared-cost allocation rules (`tbl_Allocation_Rules`—for example, `CORP-001` across four buildings at $25\%/30\%/20\%/25\%$, or `VEH-001` across three buildings at $40\%/35\%/25\%$). Because allocation rules are maintained as editable parameters rather than hardcoded formulas, you can update splits as operations evolve—while confirming every active rule displays a valid $100\%$ closure status (`✅ OK`).

### Step 2: Enter or Import Each General Ledger Transaction Once (`01_Transactions`)

Paste raw transactions from QuickBooks, Xero, or your accounting system into `01_Transactions` (`tbl_Transactions`). Record every economic event **exactly once**: tag `Direct` transactions with a single target unit ID, and tag `Shared` transactions with an allocation rule ID. Built-in pre-allocation validation flags invalid amounts, cross-year dates, unmapped accounts, conflicting assignments, or incomplete rules before calculations run.

### Step 3: Review Automated Allocations & Unit-Level Profitability (`02_Allocation_Engine` & `03_Unit_PL`)

With Excel calculation set to **Automatic**, `02_Allocation_Engine` passes valid direct transactions through at $100\%$ and dynamically expands valid shared transactions into unit-level analytical rows (`Source Expense` $\times$ `Allocation %`). Open `03_Unit_PL` to toggle between `All-Year` and individual months (`yyyy-mm`), comparing resident revenue, direct expense, contribution margin, allocated shared cost, net income, margin percentage, and health status per facility.

### Step 4: Verify Zero-Variance Reconciliation & Executive Rankings (`04_Consolidated_PL` & `05_Dashboard`)

Confirm in `04_Consolidated_PL` that Source Expense Total, Allocation Engine Expense Total, and Unit P&L Roll-Up tie out within tolerance (target difference: $\$0$). Then review `05_Dashboard` for company-wide KPIs, unit profitability rankings, monthly trends, and shared-cost burden ratios before saving a dated month-end close copy.

> **Browser Demo vs. Full Excel Scope:** You can explore a simplified walkthrough of Steps 1–3 on sample facilities in the [Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Unit-Management/). Full `01_Transactions` validation, dynamic `02_Allocation_Engine` expansion, multi-period `03_Unit_PL` switching, three-way `04_Consolidated_PL` auditing, and local month-end archiving require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README).

## The Business Logic & Methodology

### The Industry Logic Behind Multi-Facility Cost Allocation (and 4 Costly Blind Spots)

> **Core Principle:** In multi-facility management accounting, **shared-cost allocation is a management reporting lens—never a second company expense**. One source transaction must remain intact in the ledger while controlled rules project it across unit views so that $\text{Source Expense} = \text{Allocated Expense} = \text{Consolidated Expense}$ every single month.

The biggest executive risk in multi-unit reporting is not that Excel fails to calculate a margin—it is presenting leadership with a **polished-looking P&L whose unit numbers do not reconcile to company reality**. Assisted living controllers and regional operators routinely run into four structural blind spots in ad-hoc spreadsheets:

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

- **What happens in practice:** A corporate overhead rule distributes expenses across four locations with percentages summing to $95\%$ (leaving $5\%$ orphaned) or $105\%$ (fabricating $5\%$ phantom expense) after a quick budget edit.
- **Why the common approach fails:** A shared expense represents a complete economic event. Leaving even $5\%$ of a $\$3{,}000$ bill unallocated hides $\$150$ from unit managers and inflates building margins; a $105\%$ rule overstates unit costs by $\$150$.
- **The consequence:** Unit results drift away from actual company spending without triggering obvious errors in standard `SUMIFS` sheets.
- **How this workbook addresses it:** `00_Setup` audits every `Rule_ID` total against $100\%$ within `cfg_Tolerance`, and `01_Transactions` blocks any transaction linked to an under-allocated or over-allocated rule from entering valid calculations.

#### 4. The "Blended Margin" Blind Spot (Confusing Local Operations with Corporate Overhead)

- **What happens in practice:** Management sees Facility C reporting an $11.4\%$ net margin while Facility A reports $26.0\%$, and assumes Facility C's local administrator is overspending on care staff or supplies.
- **Why the common approach fails:** Headline net margin blends site-controlled direct expenses with allocated corporate overhead. Facility C may have softer local contribution *and* carry a heavier share of regional administrative overhead.
- **The consequence:** Executives apply blunt cost-cutting mandates across buildings without seeing whether margin drag comes from local operations or corporate allocation weights.
- **How this workbook addresses it:** `03_Unit_PL` isolates **Direct Contribution Margin** ($\text{Revenue} - \text{Direct Expense}$) before deducting **Allocated Shared Cost**, and `05_Dashboard` tracks each building's **Shared Burden Ratio** ($\text{Shared Cost} \div \text{Total Cost}$).

> **Executive Governance Boundary — Policy vs. Execution:** Excel cannot decide whether a shared vehicle *should* be split by mileage, usage trips, or bed count, nor which corporate expenses belong in unit P&Ls. **Leadership defines the allocation policy; this workbook enforces it with mathematical discipline.** Separating commercial judgment from repeatable spreadsheet execution keeps finance reviews focused on operational decisions rather than formula debugging.

### Why Understanding Cost Allocation Is Easy — But Applying It Yourself Breaks Down

Multiplying an invoice by $40\%$ or summing facility revenues is simple arithmetic. Maintaining a trustworthy multi-facility P&L model across recurring monthly closes breaks down in DIY spreadsheets because six operational controls must stay synchronized simultaneously:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| ----- | ----- | ----- |
| **1-to-1 Direct vs. 1-to-Many Shared Expansion** | Mixing direct building charges and multi-facility corporate bills in one flat table requires fragile manual row duplication every month. | Uses dynamic `LET`, `FILTER`, `REDUCE`, `LAMBDA`, `VSTACK`, and `HSTACK` logic in `02_Allocation_Engine` to pass direct rows at $100\%$ and expand shared rows by rule automatically. |
| **Variable Rule Scopes & Editable Splits** | Different shared expenses cover different subsets of facilities (e.g., corporate across 4 units, vehicle across 3 units); hardcoding percentages breaks whenever splits change. | Treats every allocation rule (`CORP-001`, `VEH-001`, `ADMIN-001`) as an editable business object in `00_Setup`, updating downstream views immediately when rules are revised. |
| **Rule Integrity ($100\%$ Closure)** | Manual percentage columns edited during quarterly or annual updates easily drift to $95\%$ or $105\%$ without raising visible alerts. | Audits every `Rule_ID` in `00_Setup` against `cfg_Tolerance` and rejects transactions referencing invalid rules in `01_Transactions`. |
| **Pre-Calculation Transaction Hygiene** | Negative amounts, cross-year dates, unknown account codes, or revenue tagged as shared expense silently corrupt downstream `SUMIFS`. | Runs multi-condition `IFS()` validation in `01_Transactions` so only clean (`✅ 校验通过` / Pass) transactions enter `02_Allocation_Engine`. |
| **Portfolio Growth (Adding New Facilities)** | Acquiring or opening a new building forces inserting columns across P&L tabs and manually repairing cross-sheet summary formulas. | Expands active facilities dynamically across `03_Unit_PL` via `TOROW(FILTER(...))` whenever a new `Active` unit is added in `00_Setup`. |
| **Double-Counting & Three-Way GL Verification** | Manual consolidations rarely check whether source exports, intermediate allocations, and final facility roll-ups match to the cent. | Computes $\lvert \text{Source} - \text{Engine} \rvert + \lvert \text{Engine} - \text{Unit Roll-Up} \rvert$ in `04_Consolidated_PL` against `cfg_Tolerance` to enforce zero-variance consolidation. |

### Everyday DIY Spreadsheets vs. This Workbook

Experienced controllers can build ad-hoc allocation tabs from scratch given enough hours each close. The practical difference is **lightweight maintainability, unbroken source-to-P&L traceability, and built-in double-counting protection**:

| Real-World Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It |
| ----- | ----- | ----- |
| **Recording Shared Corporate & Resource Bills** | Manually splitting one supplier invoice across multiple building tabs during data entry, breaking the source audit trail. | Imports each source transaction once in `01_Transactions` and expands shared bills dynamically via editable, validated rules. |
| **Preventing Double-Counting & Unallocated Drift** | Percentage splits typed into cells with no automated $100\%$ check and separate consolidation tabs that risk counting shared bills twice. | Enforces centralized $100\%$ rule validation in `00_Setup` and verifies $\text{Source} = \text{Engine} = \text{Unit Roll-Up}$ in `04_Consolidated_PL`. |
| **Keeping Workbook Architecture Maintainable** | Sprawling 12–20 tab custom files (one tab per building or per month) that break whenever a new facility opens. | Compresses the entire reporting workflow into **6 structured worksheets** with dynamic unit expansion and single-click monthly/`All-Year` switching. |
| **Answering Executive Performance Questions** | Reviewing a single bottom-line margin per building without isolating local operating contribution from corporate overhead burden. | Separates Contribution Margin, Allocated Shared Cost, Net Income, and Shared Burden Ratio across `03_Unit_PL` and `05_Dashboard`—while keeping allocation policy and statutory GL sign-off under your finance team's control. |

## Who Uses It & Supported Scenarios

### Intended Users

- **CEOs & Multi-Facility Founders:** Get fast, trustworthy answers to *"How is each unit performing?"* and *"How is the company performing overall?"* without waiting for enterprise ERP customization.
- **Financial Controllers & CFOs:** Run disciplined month-end closes across multi-facility senior care groups with an unbroken audit trail and three-way reconciliation from GL transaction to consolidated P&L.
- **Management Accountants:** Eliminate manual spreadsheet overhead splitting while enforcing $100\%$ rule closure and preventing double-counting.
- **Regional Operators & Facility Administrators:** Understand each building's direct operating contribution separately from absorbed corporate overhead.
- **Senior Living Owners & Investors:** Compare standardized facility margins and shared-cost burdens across a multi-property portfolio in a familiar offline spreadsheet.

### Supported Scenarios

- **Monthly & Annual Month-End Close (MEC):** Converting accounting exports (such as QuickBooks, Xero, or ERP transaction dumps) into reconciled facility-by-facility P&Ls and consolidated board summaries.
- **Corporate Overhead & Shared Resource Reviews:** Evaluating how regional nursing, HR, fleet vehicles, and administrative costs impact individual facility profitability.
- **Portfolio Expansion & New Unit Onboarding:** Adding newly opened or acquired assisted living buildings into a standardized management-accounting structure without rebuilding the model.
- **M&A Due Diligence Normalization:** Standardizing historical direct vs. shared expenses across target properties to assess localized operating EBITDA.
- **Annual Budgeting & Allocation Baseline Setup:** Establishing transparent shared-cost rules and target margins for upcoming fiscal-year facility budgets.

### Scope Boundaries & Limitations

This workbook is an **offline multi-unit management-accounting, shared-cost allocation, and profitability reporting engine** in Microsoft Excel. Understanding the boundary between spreadsheet execution, management policy, and enterprise systems ensures smooth adoption:

- **What Requires Management Policy (Not Software):** Selecting which costs are direct vs. shared, deciding which units share corporate overhead, and determining whether a shared resource (such as a vehicle) should be allocated by mileage, usage count, headcount, or bed count remain leadership policy decisions. The workbook executes and validates the rules your team defines.
- **Out of Scope by Design:** Not intended to replace statutory bookkeeping software, a formal general-ledger system of record, clinical/resident billing ERPs (such as Yardi or PointClickCare), payroll processing, tax-filing platforms, or a real-time multi-user database accounting system.
- **Excel Compatibility & Volume Bounds:** Relies on modern Excel dynamic-array and lambda functions (`LET`, `FILTER`, `UNIQUE`, `SORT`, `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, `CHOOSECOLS`). Requires **Microsoft 365** (Windows or Mac), **Excel 2024**, or **Excel for the Web**; Excel 2016, Excel 2019, and **perpetual Excel 2021** (which does not natively support `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, or `CHOOSECOLS`) are not supported. Recommended practical volume is up to approximately **100,000 source transaction rows** per workbook (use separate annual workbooks for larger transaction volumes).

## Technical Details

Expand the reference block below to inspect the six-worksheet data pipeline, browser trial scope, worked numerical example, core dynamic-array formulas, validation controls, and monthly close SOP.

<details>
<summary><strong>Expand Technical Reference: Architecture, Worked Example, Formulas, Validation Rules &amp; Monthly SOP</strong></summary>

### Workbook Architecture (6 Worksheets Across One-Directional Flow)

```text
00_Setup
   │
   ├── System parameters
   ├── Unit master data
   ├── Account master data
   └── Shared-cost allocation rules
          │
          ▼
01_Transactions
   │
   ├── Direct transactions
   └── Shared transactions
          │
          ▼
02_Allocation_Engine
   │
   ├── Direct -> 1-to-1 unit assignment
   └── Shared -> 1-to-many rule-based expansion
          │
          ├──────────────────────────────┐
          ▼                              ▼
03_Unit_PL                     04_Consolidated_PL
   │                              │
   ├── Unit revenue               ├── Consolidated P&L
   ├── Direct cost                ├── Source total
   ├── Contribution margin        ├── Allocated total
   ├── Allocated shared cost      ├── Unit roll-up
   ├── Total cost                 └── Reconciliation
   └── Net income
          │
          └───────────────┐
                          ▼
                   05_Dashboard
```

| Sheet | Role | Primary Responsibility |
| ----- | ----- | ----- |
| `00_Setup` | Configuration & Master Data | Global parameters (`cfg_AnalysisYear`, `cfg_TargetMargin`, `cfg_Tolerance`), active units (`tbl_Dim_Unit`), chart of accounts (`tbl_Dim_Account`), and shared-cost rules (`tbl_Allocation_Rules`) |
| `01_Transactions` | Source Data & Gatekeeper | Single entry point (`tbl_Transactions`) for original transactions with pre-allocation validation |
| `02_Allocation_Engine` | Calculation Engine | Converts validated direct (1-to-1) and shared (1-to-many) transactions into unit-level analytical rows |
| `03_Unit_PL` | Unit Profitability | Dynamic monthly (`yyyy-mm`) or `All-Year` P&L matrix across active facilities |
| `04_Consolidated_PL` | Consolidation & Audit | Company-wide P&L and three-way reconciliation ($\text{Source} = \text{Engine} = \text{Unit Roll-Up}$) |
| `05_Dashboard` | Management View | Company KPIs, facility profitability ladder, shared-cost burden ratios, and trends |

**End-to-End Audit Path:** `Source Transaction -> Allocation Rule -> Target Unit + Applied Rate -> Allocated Amount -> Unit P&L -> Consolidated P&L -> Three-Way Reconciliation`.

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/Multi-Unit-Management/`) provides a client-side interactive walkthrough of multi-facility shared-cost allocation and unit profitability. It does not replicate the six-worksheet Excel architecture, `tbl_Transactions` pre-allocation validation rules, dynamic `REDUCE`/`LAMBDA` expansion engine, `04_Consolidated_PL` three-way reconciliation, or local month-end `.xlsx` archiving.

### Illustrative Worked Example (3 Active Facilities)

*The following scenario uses illustrative figures (not actual facility results) to show how direct contribution and shared-cost absorption combine without double-counting:*

| Unit | Resident Revenue | Direct Expense | Contribution Margin | Vehicle ($\$3{,}000$: $40\%/35\%/25\%$) | Corporate ($\$24{,}000$: $25\%/35\%/40\%$) | Total Shared Cost | Net Income | Net Margin |
| ----- | -----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
| **Unit A** | $\$180{,}000$ | $\$126{,}000$ | $\$54{,}000$ | $\$1{,}200$ | $\$6{,}000$ | $\$7{,}200$ | $\$46{,}800$ | $26.0\%$ |
| **Unit B** | $\$150{,}000$ | $\$112{,}500$ | $\$37{,}500$ | $\$1{,}050$ | $\$8{,}400$ | $\$9{,}450$ | $\$28{,}050$ | $18.7\%$ |
| **Unit C** | $\$120{,}000$ | $\$96{,}000$ | $\$24{,}000$ | $\$750$ | $\$9{,}600$ | $\$10{,}350$ | $\$13{,}650$ | $11.4\%$ |
| **Total** | **$\$450{,}000$** | **$\$334{,}500$** | **$\$115{,}500$** | **$\$3{,}000$** | **$\$24{,}000$** | **$\$27{,}000$** | **$\$88{,}500$** | **$19.7\%$** |

**Diagnostic Takeaway:** Unit C reports the lowest net margin ($11.4\%$) both because its local direct contribution is weakest ($\$24{,}000$, or $20.0\%$) *and* because it absorbs the largest share ($40\%$) of the $\$24{,}000$ corporate overhead—making Unit C the clear priority for both local operational review and allocation-driver verification, while consolidated company net income reconciles cleanly to $\$88{,}500$ with $\$0$ variance.

### Formula Reference

*(Note: Certain status/alert string literals in the documented reference formulas below reflect implementation labels and should match the language/labels of the delivered workbook.)*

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

- **Allocation Amount (`02_Allocation_Engine`):** `=ROUND(row_amt * target_pcts, 2)` — filters `tbl_Transactions` for valid rows, passes `Direct` rows at $100\%$, expands `Shared` rows against `tbl_Allocation_Rules` using `REDUCE`, `LAMBDA`, `HSTACK`, `VSTACK`, and `EXPAND`, and assigns sequential allocation IDs.
- **Dynamic Active Unit Columns & Margin Health (`03_Unit_PL`):**

```excel
=TOROW(FILTER(tbl_Dim_Unit[Dim_Unit_ID], tbl_Dim_Unit[Dim_Unit_Status] = "Active"))

=LET(
    margin, C23#,
    target, cfg_TargetMargin,
    MAP(margin, LAMBDA(m, IFS(
        m >= target, "🟢 经营优秀",
        m >= target * 0.5, "🟡 达标预警 (需控本)",
        m >= 0, "⚠️ 微利边际 (风险)",
        TRUE, "🔴 严重亏损 (需整改)"
    )))
)
```

- **Three-Way Reconciliation (`04_Consolidated_PL`):** Compares Source Expense Total (`I5`), Allocation Engine Expense Total (`I6`), and Unit P&L Roll-Up (`I7`) via `=ABS(I5 - I6) + ABS(I6 - I7)` against `cfg_Tolerance`.
- **Unit Performance Ladder & Burden Ratio (`05_Dashboard`):** Uses `HSTACK` and `SORT(..., 7, -1)` to rank active facilities by profit margin and computes shared-cost burden as $\text{Shared Cost} \div \text{Total Cost}$.

### Validation Rules

| Field / Control | Rule | Error Behavior |
| ----- | ----- | ----- |
| `Tx_ID` & `Tx_Date` | Unique source transaction ID; valid Excel date; year matching `cfg_AnalysisYear` | Duplicate check required; invalid date breaks period grouping; cross-year triggers `⚠️` warning |
| `Tx_Amount` | Must be $> 0$ | Rejected from valid calculation population |
| `Tx_Account_Code` & `Tx_Cost_Type` | Account exists in `tbl_Dim_Account`; `Tx_Cost_Type` is `Direct` or `Shared`; Revenue cannot be `Shared` | Rejected with explicit account or classification error |
| Direct vs. Shared Assignment | `Direct` requires `Tx_Direct_Unit_ID` and blank rule; `Shared` requires `Tx_Allocation_Rule_ID` and blank unit | Conflicting or missing assignments rejected prior to allocation |
| Shared Allocation Rule (`Rule_ID`) | Exists in `tbl_Allocation_Rules` and sums to $100\%$ within `cfg_Tolerance` | Under- or over-allocated rules flagged and blocked from normal allocation |
| Active Unit & Spill Hygiene | Target unit exists in `tbl_Dim_Unit`; spill ranges unobstructed; formulas not overwritten | Unmapped units excluded from roll-ups; blocked ranges trigger `#SPILL!` |
| Three-Way Reconciliation | $\lvert \text{Source} - \text{Engine} \rvert + \lvert \text{Engine} - \text{Unit Roll-Up} \rvert \le \text{cfg\_Tolerance}$ | Consolidated audit status flags red review alert |

### Standard Monthly Operating Procedure & Troubleshooting

1. **Review Allocation Rules (`00_Setup`):** Confirm analysis year, active facilities, account master, and $100\%$ rule closure.
2. **Load Transactions (`01_Transactions`):** Enter or import direct and shared transactions once (never split shared bills manually at entry).
3. **Clear Validation Alerts (`01_Transactions`):** Filter audit alerts and resolve all errors before reviewing P&Ls.
4. **Confirm Three-Way Reconciliation (`04_Consolidated_PL`):** Verify the green balanced state ($\text{Variance} \le \text{cfg\_Tolerance}$) prior to management reporting.
5. **Review Unit Profitability (`03_Unit_PL`):** Switch between `All-Year` and individual months to compare direct contribution vs. shared-cost burden.
6. **Present Executive Dashboard (`05_Dashboard`):** Share consolidated KPIs, unit rankings, monthly trends, and burden ratios.

- **Multi-User Editing Guidance:** Suitable for shared storage on OneDrive or SharePoint for routine transaction entry, but restrict `00_Setup` rule edits and month-end reconciliation sign-off to a single controlled owner during close.
- **Troubleshooting:** Clear any values, spaces, or merged cells blocking `#SPILL!` ranges; verify `Dim_Unit_Status = "Active"` if a new facility column does not appear in `03_Unit_PL`; trace red reconciliation alerts back through `01_Transactions` $\rightarrow$ `00_Setup` $\rightarrow$ `02_Allocation_Engine` $\rightarrow$ `03_Unit_PL` rather than manually overriding summary cells.

</details>

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Assisted Living Cost Allocation bug report form](https://github.com/HyVoid/Multi-Unit-Management/issues/new?template=bug-report.yml) *(include your workbook version, Excel version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, resident identities or health/care records, facility addresses, actual facility P&Ls, staff payroll or nursing schedules, vendor contracts, or accounting credentials in public GitHub issues or discussions. Use fictional unit codes, account numbers, and transaction figures. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—test with synthetic data whenever uncertain.*

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Assisted Living Cost Allocation Excel Workbook](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If your multi-facility management accounting workflow connects to cross-entity expense distribution, rolling cash-flow forecasting, integrated three-statement modeling, or workforce payroll capacity, these adjacent tools cover related financial decisions:

- [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — Distributes shared corporate and vendor invoices across multiple legal entities and operating assets using configurable, auditable methodologies.
- [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) — Forecasts short- and medium-term cash liquidity under changing facility operating, staffing, and financing assumptions.
- [**3-statement-financial-forecast**](https://github.com/HyVoid/3-statement-financial-forecast) — Links income statement, balance sheet, and cash flow forecasts with working capital and debt schedules for portfolio-level planning.
- [**workforce-payroll-planning-**](https://github.com/HyVoid/workforce-payroll-planning-) — Consolidates payroll spending, contracted hours, overtime ratios, and staffing utilization across departments and facilities.

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [`LICENSE`](LICENSE) file for the complete license text. You are free to use, modify, reproduce, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your facility cost allocation and month-end closes clearer, smoother, and more rewarding.
