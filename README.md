# Assisted Living Cost Allocation & Management Accounting Excel Template for Multi-Facility Operators

An **Assisted Living Cost Allocation and Management Accounting Excel Workbook (`.xlsx`)** built for multi-facility senior care operators, financial controllers, CFOs, management accountants, and regional directors. It transforms single-entry corporate and facility general-ledger transactions into **unit-level profit and loss (P&L) statements**, **direct contribution margins vs. shared-cost burdens**, **rule-based overhead allocations validated to $100\%$**, and a **three-way consolidated reconciliation** across source transactions, the allocation engine, and facility roll-ups inside one offline spreadsheet.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/assisted-living-cost-allocation-excel/) — Explore a representative multi-facility cost allocation and unit-profitability workflow in your browser to see how direct costs, shared overhead rules, and facility margins interact. This browser trial demonstrates the problem-solving process; it does not include the full six-worksheet Excel architecture, structured `tbl_*` audit tables, three-way general-ledger reconciliation, or permanent month-end close archiving.

**Use the Excel workbench:** [Get the Assisted Living Cost Allocation Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README) — Run recurring monthly and annual closes locally on your own accounting exports while keeping resident revenue, facility margins, and corporate overhead schedules offline.

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to walk through how shared-cost allocation rules shape facility net income before you adopt the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline management-accounting tool structured across **six interconnected worksheets** (`00_Setup`, `01_Transactions`, `02_Allocation_Engine`, `03_Unit_PL`, `04_Consolidated_PL`, and `05_Dashboard`).

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) | 
| ----- | ----- | ----- | 
| **Best For** | Exploring multi-facility overhead allocation and unit EBITDA logic on sample figures | Running recurring monthly closes, multi-building P&Ls, and GL reconciliations locally | 
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README)) | 
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local drive; facility revenues, payroll/nursing costs, and GL exports stay in your own files | 
| **Save & Month-End Close Archiving** | Session-based trial only; does not retain close records | Save dated local workbook copies for every monthly or annual reporting period | 
| **Centralized Setup & Rule Governance** | Representative preset rules | Dedicated `00_Setup` managing units, chart of accounts, tolerances, and $100\%$ validated allocation rules | 
| **Single-Entry Transaction Ledger** | Simplified sample input | Dedicated `01_Transactions` recording each direct or shared expense once with automated pre-allocation validation | 
| **Dynamic 1-to-Many Allocation Engine** | Basic demonstration | Automated `02_Allocation_Engine` expanding shared transactions across target facilities via `REDUCE`, `LAMBDA`, `VSTACK`, and `HSTACK` | 
| **Unit P&L & Contribution Separation** | Representative facility summary | Dynamic `03_Unit_PL` auto-expanding active buildings (`TOROW`) and separating Direct Contribution Margin from Shared-Cost Burden | 
| **Three-Way Consolidated Reconciliation** | — | Dedicated `04_Consolidated_PL` verifying Source Transactions $=$ Allocation Engine $=$ Unit Roll-Up within tolerance | 
| **Executive Ranking & Burden Dashboard** | Basic visual output | Automated `05_Dashboard` ranking facilities by margin, tracking shared-cost burden ratios, and surfacing health alerts | 

*Note: Current pricing, licensing, and delivery terms for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README).*

## What It Helps You Track

Multi-unit assisted living and senior care operators manage buildings that generate resident revenue independently while sharing regional nursing directors, fleet vehicles, HR, marketing, and corporate administration. This workbook resolves five recurring **multi-facility management accounting** bottlenecks:

| User Question / Financial Pain Point | What the Workbook Handles | Result or Decision Supported | 
| ----- | ----- | ----- | 
| **What is each care facility's true profitability after corporate overhead?** | Calculates unit-level resident revenue, direct operating expenses, allocated shared-cost burden, net income, and profit margin in `03_Unit_PL`. | Evaluates every facility or operating unit on a standardized, comparable P&L basis. | 
| **Is a facility struggling operationally or carrying heavy corporate overhead?** | Separates **Direct Contribution Margin** from **Allocated Shared Costs** and computes a **Shared Burden Ratio** in `05_Dashboard`. | Distinguishes local site efficiency from corporate overhead absorption before cutting facility budgets. | 
| **Where did a specific shared expense go—and which source invoice created it?** | Preserves the original transaction in `01_Transactions` and generates traceable analytical rows with source ID, target unit, and applied rate in `02_Allocation_Engine`. | Provides a clear audit trail from any facility P&L line back to the underlying GL entry. | 
| **Are any allocation rules leaving expenses unallocated or double-counted?** | Audits every rule in `00_Setup` against a strict $100\%$ total check (within configured numerical tolerance) and blocks invalid rules from allocating. | Prevents $95\%$ under-allocations or $105\%$ over-allocations from distorting facility results. | 
| **Do our facility P&Ls still reconcile to the company's total general ledger?** | Runs an independent three-way reconciliation across `01_Transactions`, `02_Allocation_Engine`, and `03_Unit_PL` inside `04_Consolidated_PL`. | Confirms that shared-cost allocation changed *where* costs appear without altering total company expense. | 

## Quick Start Workflow

The workbook operates on a strict one-directional analytical chain—**Setup -> Single-Entry Transactions -> Dynamic Allocation Engine -> Unit & Consolidated P&Ls -> Executive Dashboard**—in four steps:

### Step 1: Configure Parameters, Units, Accounts & Allocation Rules (`00_Setup`)

Enter your reporting currency, analysis year, target profit margin, numerical reconciliation tolerance, active assisted living facilities (`tbl_Dim_Unit`), chart of accounts (`tbl_Dim_Account` classifying Revenue, Direct, and Shared categories), and shared-cost distribution rules (`tbl_Allocation_Rules`, e.g., Regional Nursing Travel $\rightarrow 40\%$ Unit A / $35\%$ Unit B / $25\%$ Unit C). Confirm every active rule displays a valid $100\%$ status (`✅ OK`).

### Step 2: Import or Enter General Ledger Transactions Once (`01_Transactions`)

Paste raw transactions from QuickBooks, Xero, or your accounting system into `01_Transactions` (`tbl_Transactions`). Record each transaction **once**—assigning a target unit ID for `Direct` items or an allocation rule ID for `Shared` items. Built-in validation flags invalid amounts, cross-year dates, unknown accounts, or incomplete allocation rules before calculation.

### Step 3: Review Automated Allocations & Unit P&Ls (`02_Allocation_Engine` & `03_Unit_PL`)

With Excel calculation set to **Automatic**, `02_Allocation_Engine` passes valid direct transactions through at $100\%$ and expands valid shared transactions into unit-level analytical rows. Open `03_Unit_PL` to switch between `All-Year` and specific months (`yyyy-mm`), reviewing resident revenue, direct cost, contribution margin, allocated shared cost, net income, margin percentage, and health status per building.

### Step 4: Confirm Three-Way Reconciliation & Executive Rankings (`04_Consolidated_PL` & `05_Dashboard`)

Verify in `04_Consolidated_PL` that Source Expense Total, Allocation Engine Expense Total, and Unit P&L Roll-Up reconcile within tolerance, then review `05_Dashboard` for company KPIs, unit profitability rankings, and shared-cost burden ratios before saving a dated month-end close copy.

> **Browser Demo vs. Full Excel Scope:** You can explore a simplified walkthrough of Steps 1–3 on sample facilities in the [Interactive Browser Trial Experience](https://hyvoid.github.io/assisted-living-cost-allocation-excel/). Full `01_Transactions` validation, dynamic `02_Allocation_Engine` expansion, multi-period `03_Unit_PL` switching, three-way `04_Consolidated_PL` auditing, and local month-end archiving require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README).

## The Business Logic & Methodology

### The Industry Logic Behind Multi-Facility Cost Allocation (and 4 Costly Blind Spots)

> **Core Principle:** In multi-facility management accounting, **the original economic transaction must remain intact while the reporting allocation is applied separately**. Allocation changes *where* management sees an expense across facilities—it must never alter, duplicate, or lose a single dollar of the company's total general ledger.

Assisted living controllers and regional operators routinely encounter four structural blind spots when distributing corporate overhead in ad-hoc spreadsheets:

#### 1. The "Split at Data Entry" Blind Spot (Destroying the Source Trail)

* **What happens in practice:** *Illustrative example:* Management wants to divide a $\$3{,}000$ corporate fleet vehicle invoice across three care facilities, so the bookkeeper types three separate rows ($\$1{,}200$, $\$1{,}050$, and $\$750$) directly into the transaction sheet.

* **Why the common approach fails:** Performing the split during manual data entry fragments one real supplier invoice into three synthetic entries, breaking the 1-to-1 link between bank/AP records and management reports.

* **The consequence:** Auditors and executives can no longer trace facility charges back to original invoices cleanly, and updating an allocation percentage requires hunting down and editing historical rows.

* **How this workbook addresses it:** `01_Transactions` preserves the single $\$3{,}000$ source transaction (`Rule = VEH-001`), while `02_Allocation_Engine` generates the derived unit rows (`40%` $\rightarrow \$1{,}200$, `35%` $\rightarrow \$1{,}050$, `25%` $\rightarrow \$750$) automatically.

#### 2. The "95% Is Close Enough" Blind Spot (Incomplete Allocation Rules)

* **What happens in practice:** A corporate overhead rule distributes expenses across four facilities with percentages summing to $95\%$ (or $105\%$ due to a typo).

* **Why the common approach fails:** A shared expense represents a complete economic event. A rule totaling $95\%$ leaves $5\%$ of corporate overhead unabsorbed across operating units, artificially inflating facility margins; a $105\%$ rule fabricates phantom expenses.

* **The consequence:** Facility P&Ls look plausible on individual tabs while collectively disagreeing with company financial statements.

* **How this workbook addresses it:** `00_Setup` checks every `Rule_ID` total against $100\%$ within `cfg_Tolerance`, and `01_Transactions` blocks any transaction linked to an incomplete or over-allocated rule from entering valid calculations.

#### 3. The "Blended EBITDA" Blind Spot (Local Operations vs. Corporate Burden)

* **What happens in practice:** Management sees Facility C reporting an $11.4\%$ net margin while Facility A reports $26.0\%$, and assumes Facility C's local administrator is overspending on care staff or supplies.

* **Why the common approach fails:** Headline net margin blends direct site-controlled costs with allocated corporate overhead. Facility C may suffer from weaker local contribution *and* absorb a heavier share of regional administrative overhead.

* **The consequence:** Executives apply identical cost-cutting mandates across buildings without seeing whether margin drag stems from local operations or corporate allocation weights.

* **How this workbook addresses it:** `03_Unit_PL` calculates **Contribution Margin** ($\text{Revenue} - \text{Direct Expense}$) before deducting **Allocated Shared Cost**, and `05_Dashboard` tracks each building's **Shared Burden Ratio** ($\text{Shared Cost} \div \text{Total Cost}$).

#### 4. The "Unreconciled Roll-Up" Blind Spot

* **What happens in practice:** Regional managers review individual facility P&Ls whose totals look reasonable, without checking whether the sum of all unit P&Ls equals the source general ledger.

* **Why the common approach fails:** Plausible individual facility sheets can still omit an unmapped facility code, exclude a transaction with a typo, or double-count a row.

* **The consequence:** Board reports present unit profits that do not tie out to consolidated company net income.

* **How this workbook addresses it:** `04_Consolidated_PL` enforces an explicit three-way check ($\text{Source Transactions} = \text{Allocation Engine} = \text{Unit P\&L Roll-Up}$) before management reporting is treated as final.

### Why Understanding Cost Allocation Is Easy — But Applying It Yourself Breaks Down

Individually, multiplying a bill by $40\%$ or summing unit revenues is basic arithmetic. Maintaining a multi-facility P&L model reliably across monthly closes in an ad-hoc spreadsheet breaks down because six operational controls constantly interact:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It | 
| ----- | ----- | ----- | 
| **1-to-1 Direct vs. 1-to-Many Shared Expansion** | Mixing direct building charges and multi-facility corporate bills in one flat table requires fragile manual row duplication every month. | Uses dynamic `LET`, `FILTER`, `REDUCE`, `LAMBDA`, `VSTACK`, and `HSTACK` logic in `02_Allocation_Engine` to pass direct rows at $100\%$ and expand shared rows by rule automatically. | 
| **Rule Integrity ($100\%$ Closure)** | Manual percentage columns edited during budget updates easily drift to $95\%$ or $105\%$ without triggering visible warnings. | Audits every `Rule_ID` in `00_Setup` against `cfg_Tolerance` and rejects transactions referencing invalid rules in `01_Transactions`. | 
| **Pre-Calculation Transaction Hygiene** | Negative amounts, cross-year dates, unknown account codes, or revenue tagged as shared expense silently corrupt downstream `SUMIFS`. | Runs multi-condition `IFS()` validation in `01_Transactions` so only clean (`✅ 校验通过` / Pass) transactions enter `02_Allocation_Engine`. | 
| **Adding New Care Facilities (`UNIT-E`)** | Acquiring or opening a new facility forces inserting columns across P&L tabs and manually repairing cross-sheet summary formulas. | Expands active facilities dynamically across `03_Unit_PL` via `TOROW(FILTER(...))` whenever a new `Active` unit is added in `00_Setup`. | 
| **Monthly vs. Full-Year Switching** | Maintaining separate tabs for January–December plus Year-to-Date creates 13 copies of every formula to maintain. | Normalizes dates to `yyyy-mm` and supports dynamic `All-Year` or single-month selection across `03_Unit_PL` and `04_Consolidated_PL`. | 
| **Three-Way GL Audit Verification** | Manual aggregations rarely check whether source exports, intermediate allocations, and final facility columns match to the cent. | Computes $\lvert \text{Source} - \text{Engine} \rvert + \lvert \text{Engine} - \text{Unit Roll-Up} \rvert$ in `04_Consolidated_PL` against `cfg_Tolerance`. | 

### Everyday DIY Spreadsheets vs. This Workbook

Experienced healthcare controllers can build custom allocation sheets from scratch given enough time each close. The practical difference is audit traceability, rule enforcement, and three-way reconciliation:

| Real-World Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It | 
| ----- | ----- | ----- | 
| **Recording Shared Corporate Bills** | Manually splitting one invoice across multiple building tabs during data entry, breaking the source audit trail. | Imports each source transaction once in `01_Transactions` and expands shared bills dynamically via locked allocation rules. | 
| **Preventing Under- or Over-Allocation** | Percentage splits typed into cells with no automated $100\%$ check before P&L aggregation. | Enforces centralized $100\%$ rule validation in `00_Setup` and blocks non-compliant rules from normal allocation. | 
| **Evaluating Facility Performance** | Reviewing a single bottom-line margin per building without isolating direct operating contribution from corporate overhead burden. | Separates Contribution Margin, Allocated Shared Cost, Net Income, and Shared Burden Ratio across `03_Unit_PL` and `05_Dashboard`. | 
| **Closing the Books with Confidence** | Manually cross-checking facility tabs against accounting exports to hunt down missing or duplicated rows. | Runs an automated three-way reconciliation in `04_Consolidated_PL`—while leaving chart-of-accounts governance, allocation basis selection, and statutory GL sign-off under your finance team's control. | 

## Who Uses It & Supported Scenarios

### Intended Users

* **Financial Controllers & CFOs:** Run disciplined month-end closes across multi-facility senior care groups with an unbroken audit trail from GL transaction to consolidated P&L.

* **Management Accountants:** Eliminate manual spreadsheet overhead splitting while enforcing $100\%$ rule closure and three-way reconciliation.

* **Regional Operators & Facility Administrators:** Understand each building's direct operating contribution separately from absorbed corporate overhead.

* **Senior Living Owners & Investors:** Compare standardized facility margins and shared-cost burdens across a multi-property portfolio without deploying enterprise ERP add-ons.

### Supported Scenarios

* **Monthly & Annual Month-End Close (MEC):** Converting QuickBooks, Xero, or ERP transaction exports into facility-by-facility P&Ls and consolidated board summaries.

* **Corporate Overhead Burden Reviews:** Evaluating how regional nursing, HR, fleet, and administrative costs impact individual facility profitability.

* **M&A Due Diligence Normalization:** Standardizing historical direct vs. shared expenses across newly acquired assisted living properties to assess localized EBITDA.

* **Annual Budgeting & Allocation Baseline Setup:** Establishing transparent shared-cost rules and target margins for upcoming fiscal-year facility budgets.

### Scope Boundaries & Limitations

This workbook is an **offline management-accounting, shared-cost allocation, and facility P&L decision-support model** in Microsoft Excel. Out of the box, it is **not** intended to replace:

* Statutory accounting software, a formal general-ledger system of record, or healthcare ERP platforms (such as Yardi or PointClickCare).

* Payroll processing, resident billing/clinical care tracking, or statutory tax-filing systems.

* Judgment on whether a chosen allocation basis (e.g., bed count vs. revenue vs. square footage) is commercially appropriate for a given entity or regulatory reimbursement rule.

* **Excel Compatibility & Volume Bounds:** Relies on modern Excel dynamic-array and lambda functions (`LET`, `FILTER`, `UNIQUE`, `SORT`, `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, `CHOOSECOLS`). Requires **Microsoft 365** (Windows or Mac), **Excel 2024**, or **Excel for the Web**; Excel 2016, Excel 2019, and **perpetual Excel 2021** (which does not natively support `HSTACK`, `VSTACK`, `MAP`, `LAMBDA`, `REDUCE`, `EXPAND`, `TOROW`, or `CHOOSECOLS`) are not supported. Recommended practical volume is up to approximately **100,000 source transaction rows** per workbook (use separate annual workbooks for larger transaction volumes).

## Technical Details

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

The GitHub Pages trial (`https://hyvoid.github.io/assisted-living-cost-allocation-excel/`) provides a client-side interactive walkthrough of multi-facility shared-cost allocation and unit profitability. It does not replicate the six-worksheet Excel architecture, `tbl_Transactions` pre-allocation validation rules, dynamic `REDUCE`/`LAMBDA` expansion engine, `04_Consolidated_PL` three-way reconciliation, or local month-end `.xlsx` archiving.

### Illustrative Worked Example (3 Active Facilities)

*The following scenario uses illustrative figures (not actual facility results) to show how direct contribution and shared-cost absorption combine:*

| Unit | Resident Revenue | Direct Expense | Contribution Margin | Vehicle ($\$3{,}000$: $40\%/35\%/25\%$) | Corporate ($\$24{,}000$: $25\%/35\%/40\%$) | Total Shared Cost | Net Income | Net Margin | 
| ----- | -----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: | 
| **Unit A** | $\$180{,}000$ | $\$126{,}000$ | $\$54{,}000$ | $\$1{,}200$ | $\$6{,}000$ | $\$7{,}200$ | $\$46{,}800$ | $26.0\%$ | 
| **Unit B** | $\$150{,}000$ | $\$112{,}500$ | $\$37{,}500$ | $\$1{,}050$ | $\$8{,}400$ | $\$9{,}450$ | $\$28{,}050$ | $18.7\%$ | 
| **Unit C** | $\$120{,}000$ | $\$96{,}000$ | $\$24{,}000$ | $\$750$ | $\$9{,}600$ | $\$10{,}350$ | $\$13{,}650$ | $11.4\%$ | 
| **Total** | **$\$450{,}000$** | **$\$334{,}500$** | **$\$115{,}500$** | **$\$3{,}000$** | **$\$24{,}000$** | **$\$27{,}000$** | **$\$88{,}500$** | **$19.7\%$** | 

**Diagnostic Takeaway:** Unit C reports the lowest net margin ($11.4\%$) both because its local direct contribution is weakest ($\$24{,}000$, or $20.0\%$) *and* because it absorbs the largest share ($40\%$) of the $\$24{,}000$ corporate overhead—making Unit C the clear priority for both local operational review and allocation-driver verification, while consolidated company net income reconciles cleanly to $\$88{,}500$.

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

* **Allocation Amount (`02_Allocation_Engine`):** `=ROUND(row_amt * target_pcts, 2)` — filters `tbl_Transactions` for valid rows, passes `Direct` rows at $100\%$, expands `Shared` rows against `tbl_Allocation_Rules` using `REDUCE`, `LAMBDA`, `HSTACK`, `VSTACK`, and `EXPAND`, and assigns sequential allocation IDs.

* **Dynamic Active Unit Columns & Margin Health (`03_Unit_PL`):**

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

* **Three-Way Reconciliation (`04_Consolidated_PL`):** Compares Source Expense Total (`I5`), Allocation Engine Expense Total (`I6`), and Unit P&L Roll-Up (`I7`) via `=ABS(I5 - I6) + ABS(I6 - I7)` against `cfg_Tolerance`.

* **Unit Performance Ladder & Burden Ratio (`05_Dashboard`):** Uses `HSTACK` and `SORT(..., 7, -1)` to rank active facilities by profit margin and computes shared-cost burden as $\text{Shared Cost} \div \text{Total Cost}$.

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

4. **Confirm Three-Way Reconciliation (`04_Consolidated_PL`):** Verify the green balanced state prior to management reporting.

5. **Review Unit Profitability (`03_Unit_PL`):** Switch between `All-Year` and individual months to compare direct contribution vs. shared-cost burden.

6. **Present Executive Dashboard (`05_Dashboard`):** Share consolidated KPIs, unit rankings, and burden ratios.

* **Multi-User Editing Guidance:** Suitable for shared storage on OneDrive or SharePoint for routine transaction entry, but restrict `00_Setup` rule edits and month-end reconciliation sign-off to a single controlled owner during close.

* **Troubleshooting:** Clear any values, spaces, or merged cells blocking `#SPILL!` ranges; verify `Dim_Unit_Status = "Active"` if a new facility column does not appear in `03_Unit_PL`; trace red reconciliation alerts back through `01_Transactions` $\rightarrow$ `00_Setup` $\rightarrow$ `02_Allocation_Engine` $\rightarrow$ `03_Unit_PL` rather than manually overriding summary cells.

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

* **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)

* **Ideas & improvements:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)

* **Report a bug or issue:** [Open the Assisted Living Cost Allocation bug report form](https://github.com/HyVoid/assisted-living-cost-allocation-excel/issues/new?template=bug-report.yml) *(include your workbook version, Excel version, affected worksheet or workflow step, expected vs. actual result, and reproducible steps)*

* **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, resident identities or health/care records, facility addresses, actual facility P&Ls, staff payroll or nursing schedules, vendor contracts, or accounting credentials in public GitHub issues or discussions. Use fictional unit codes, account numbers, and transaction figures. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—test with synthetic data whenever uncertain.*

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

* **Get this tool:** [Assisted Living Cost Allocation Excel Workbook](https://theseusworkshop.com/l/jphpc?utm_source=github&utm_medium=GitHub%20README)

* **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If your multi-facility management accounting workflow connects to cross-entity expense distribution, rolling cash-flow forecasting, integrated three-statement modeling, or workforce payroll capacity, these adjacent tools cover related financial decisions:

* [**multi-entity-expense-allocation**](https://github.com/HyVoid/multi-entity-expense-allocation) — Distributes shared corporate and vendor invoices across multiple legal entities and operating assets using configurable, auditable methodologies.

* [**rolling-cashflow-forecast**](https://github.com/HyVoid/rolling-cashflow-forecast) — Forecasts short- and medium-term cash liquidity under changing facility operating, staffing, and financing assumptions.

* [**3-statement-financial-model-excel**](https://github.com/HyVoid/3-statement-financial-model-excel) — Links income statement, balance sheet, and cash flow forecasts with working capital and debt schedules for portfolio-level planning.

* [**workforce-planning-payroll-excel-dashboard**](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard) — Consolidates payroll spending, contracted hours, overtime ratios, and staffing utilization across departments and facilities.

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
