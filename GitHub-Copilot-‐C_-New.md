# GitHub Copilot for Snowflake Data Engineers
## Every Feature, Mode & Trick — Anchored to a PMI Medical Claims Dataset

> **Coverage:** Every GitHub Copilot feature available in 2026 — Inline Completions · Chat · Agent Mode ·
> Copilot Edits · Slash Commands · @Agents · #Context Variables · Terminal · Custom Instructions · NES
> **Stack:** 100% Snowflake-native — SQL · Snowpark Python · Stored Procedures · Task DAGs · Dynamic Tables
> **IDE:** VS Code primary · DataGrip · Azure DevOps integration throughout

---

## Copilot Architecture — How It Actually Works

Understanding the architecture stops you from fighting it. Copilot has three distinct working modes:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    GITHUB COPILOT MODES (2026)                         │
├──────────────────┬──────────────────────────────────────────────────────┤
│ INLINE           │ Ghost text as you type. Single-turn. Context =       │
│ COMPLETIONS      │ open tabs + cursor position. Fastest.               │
├──────────────────┼──────────────────────────────────────────────────────┤
│ CHAT / EDITS     │ Conversation in sidebar or inline (Ctrl+I).          │
│                  │ Multi-turn. Context = everything you explicitly       │
│                  │ attach via #variables or @agents.                    │
├──────────────────┼──────────────────────────────────────────────────────┤
│ AGENT MODE       │ Fully autonomous. Reads files, runs terminal         │
│                  │ commands, iterates on errors, edits multiple files.  │
│                  │ You supervise; Copilot executes.                     │
└──────────────────┴──────────────────────────────────────────────────────┘
```

The single most important mental model: **Copilot has no live database connection.** Everything it knows about your Snowflake schema comes from what is visible in your editor — open files, comments, or files you explicitly reference. The entire craft of using Copilot well is making your schema and patterns maximally visible before you start prompting.

---

## Reference Schema

Every example in this guide targets this table:

```sql
-- INSURANCE.PMI.CLAIMS — full schema header
-- Always paste this block at the top of every working .sql or .py file.
-- It is Copilot's only window into your database structure.

CREATE OR REPLACE TABLE INSURANCE.PMI.CLAIMS (
    claim_id          VARCHAR(20)    NOT NULL,   -- PK. Format: CLM-2024-001234
    member_id         VARCHAR(15)    NOT NULL,   -- Policyholder. Format: MBR-XXXXX
    provider_id       VARCHAR(15)    NOT NULL,   -- Hospital/clinician. Format: PRV-XXXX
    plan_id           VARCHAR(10)    NOT NULL,   -- GOLD-01 / SILVER-02 / BRONZE-03
    admission_date    DATE,                      -- NULL for OUTPATIENT claims
    discharge_date    DATE,                      -- NULL for OUTPATIENT claims
    claim_date        DATE           NOT NULL,   -- Date claim was submitted
    diagnosis_code    VARCHAR(10)    NOT NULL,   -- ICD-10 primary code e.g. I21.9
    procedure_code    VARCHAR(10),               -- CPT code e.g. 99233 (nullable)
    claimed_amount    NUMBER(12,2)   NOT NULL,   -- Amount provider billed
    paid_amount       NUMBER(12,2),              -- Insurer payout. NULL = PENDING
    claim_status      VARCHAR(20),               -- APPROVED / DENIED / PENDING / APPEALED
    claim_type        VARCHAR(30),               -- INPATIENT / OUTPATIENT / DAY_CASE / EMERGENCY
    icd10_category    VARCHAR(100),              -- Derived clinical grouping
    metadata          VARIANT,                   -- JSON: {auth_code, flags[], notes}
    created_at        TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);

-- Supporting silver table
CREATE OR REPLACE TABLE INSURANCE.PMI.CLAIMS_SILVER (
    claim_id                VARCHAR(20)   NOT NULL,
    member_id               VARCHAR(15)   NOT NULL,
    provider_id             VARCHAR(15)   NOT NULL,
    plan_id                 VARCHAR(10)   NOT NULL,
    admission_date          DATE,
    discharge_date          DATE,
    claim_date              DATE          NOT NULL,
    diagnosis_code          VARCHAR(10)   NOT NULL,
    procedure_code          VARCHAR(12),
    claimed_amount          NUMBER(12,2)  NOT NULL,
    paid_amount             NUMBER(12,2)  NOT NULL,  -- COALESCED; never NULL
    claim_status            VARCHAR(20)   NOT NULL,
    claim_type              VARCHAR(30)   NOT NULL,
    icd10_category_derived  VARCHAR(100)  NOT NULL,
    auth_code               VARCHAR(50),
    claim_notes             VARCHAR(2000),
    length_of_stay_days     INT,
    unrecovered_amount      NUMBER(12,2),
    silver_loaded_at        TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

---

## SECTION 1 — Setup & IDE Integration

### 1.1 Installation

| IDE | What to Install |
|---|---|
| VS Code | GitHub Copilot + GitHub Copilot Chat (Marketplace) |
| DataGrip | GitHub Copilot plugin (Settings → Plugins → Marketplace) |
| JetBrains Rider / PyCharm | GitHub Copilot plugin |
| Neovim | `github/copilot.vim` |
| Azure DevOps | GitHub Copilot for Azure (preview) |

Sign in with your GitHub account → ensure your licence is active (Individual, Business, or Enterprise). Business/Enterprise unlocks Custom Instructions, Policy Controls, and Audit Logs.

### 1.2 Connecting VS Code to Snowflake

Copilot generates better suggestions when your IDE has an active connection to Snowflake — it can auto-complete object names and validate queries in context.

**Option A — SQLTools + Snowflake Driver (recommended)**

```json
// .vscode/settings.json
{
  "sqltools.connections": [
    {
      "name": "Snowflake PMI DEV",
      "driver": "Snowflake",
      "account": "xy12345.eu-west-1",
      "database": "INSURANCE",
      "schema": "PMI",
      "warehouse": "COMPUTE_WH",
      "role": "DATA_ENGINEER",
      "username": "${env:SNOWFLAKE_USER}",
      "password": "${env:SNOWFLAKE_PASSWORD}"
    }
  ],
  "sqltools.autoConnectTo": "Snowflake PMI DEV"
}
```

**Option B — Snowflake VS Code Extension (official)**

Install "Snowflake" from the VS Code Marketplace. Provides a full object browser, schema explorer, and query runner. When this extension is active, Copilot can see Snowflake object names in its context window.

**Option C — DataGrip (best schema introspection)**

DataGrip's native Snowflake driver gives the richest autocomplete. After connecting: right-click any table → *SQL Scripts* → *Generate DDL* → save as `schema/claims_ddl.sql`. Copilot reads this file as context.

### 1.3 The Context Hierarchy — What Copilot Can See

This is the most important thing to understand. Copilot reads context in this priority order:

```
Priority 1 — .github/copilot-instructions.md
             Persistent. Loaded every session. Your best investment.

Priority 2 — Open editor tabs
             Every file open in VS Code. Keep your DDL file open always.

Priority 3 — #file references in Chat
             Files you explicitly pin: #file:schema/claims_ddl.sql

Priority 4 — #selection / #codebase in Chat
             Selected code block or full workspace index.

Priority 5 — Cursor surroundings
             ~500 lines above/below the cursor (inline completions only).
```

Copilot **cannot**:
- Query your live Snowflake account
- Read files you have not opened or referenced
- Retain context between separate Chat sessions (unless using Memory — see Section 9)

### 1.4 The `copilot-instructions.md` File — Do This First

Create `.github/copilot-instructions.md` in your repo root. Copilot Chat loads this automatically on every session. This single file is worth more than any other tip in this guide.

```markdown
# Copilot Instructions — PMI Claims Data Platform

## Database & Stack
- Snowflake. Database: INSURANCE. Schema: PMI. Warehouse: COMPUTE_WH.
- 100% Snowflake-native: Stored Procedures, Snowpark Python, Task DAGs,
  Dynamic Tables. No dbt. No Airflow.
- CI/CD: Azure DevOps pipelines running SnowSQL for deployments.

## Primary Tables
### INSURANCE.PMI.CLAIMS (raw source)
claim_id VARCHAR(20) PK | member_id VARCHAR(15) | provider_id VARCHAR(15)
plan_id VARCHAR(10) | admission_date DATE | discharge_date DATE
claim_date DATE | diagnosis_code VARCHAR(10) ICD-10 | procedure_code VARCHAR(10) CPT
claimed_amount NUMBER(12,2) | paid_amount NUMBER(12,2) NULL=PENDING
claim_status VARCHAR(20): APPROVED|DENIED|PENDING|APPEALED
claim_type VARCHAR(30): INPATIENT|OUTPATIENT|DAY_CASE|EMERGENCY
icd10_category VARCHAR(100) | metadata VARIANT JSON | created_at TIMESTAMP_NTZ

### INSURANCE.PMI.CLAIMS_SILVER (cleaned transformation layer)
Same as CLAIMS plus: icd10_category_derived, auth_code, claim_notes,
length_of_stay_days, unrecovered_amount, silver_loaded_at
paid_amount is COALESCED here — never NULL in silver layer.

## Business Rules
- loss_ratio = SUM(paid_amount) / SUM(claimed_amount)
- paid_amount is NULL for PENDING claims — always COALESCE(paid_amount, 0)
- DENIED claims excluded from all silver transformations
- high_value_claim threshold: paid_amount > 5000
- Fiscal year: April 1 to March 31 (UK)

## Coding Standards
1. CTEs always — never subqueries
2. COALESCE(paid_amount, 0) in every aggregation — never assume NOT NULL
3. Filter claim_date BEFORE any JOIN (micro-partition pruning)
4. ICD-10 ranges: LEFT(diagnosis_code, 3) with STRING literals only
5. QUALIFY over ROW_NUMBER() subquery wrappers
6. NULLIF(denominator, 0) on all division
7. VARIANT access: metadata:auth_code::STRING (colon notation) or GET_PATH()
8. Never SELECT * — enumerate columns explicitly
9. Snowflake dialect only: TO_CHAR not DATE_FORMAT, LISTAGG not GROUP_CONCAT
10. Task DAGs: always resume children before root task

## ICD-10 Clinical Categories
Cardiovascular:       LEFT(diagnosis_code,1) = 'I'
Oncology:             LEFT(diagnosis_code,3) BETWEEN 'C00' AND 'D49'
Musculoskeletal:      LEFT(diagnosis_code,1) = 'M'
Mental Health:        LEFT(diagnosis_code,1) = 'F'
Respiratory:          LEFT(diagnosis_code,1) = 'J'
Digestive:            LEFT(diagnosis_code,1) = 'K'
Neurological:         LEFT(diagnosis_code,1) = 'G'
Diabetes:             LEFT(diagnosis_code,3) BETWEEN 'E10' AND 'E14'
Orthopaedic/Trauma:   LEFT(diagnosis_code,1) IN ('S','T')

## Standard Templates
Loss ratio:  ROUND(SUM(COALESCE(paid_amount,0))/NULLIF(SUM(claimed_amount),0)*100,2)
Fiscal year: claim_date BETWEEN '2024-04-01' AND '2025-03-31'
```

---

## SECTION 2 — Inline Completions

Inline completions are the ghost-text suggestions that appear as you type. Press `Tab` to accept. They are Copilot's fastest mode and the one most data engineers underuse.

### 2.1 Keyboard Shortcuts

| Action | Windows/Linux | macOS |
|---|---|---|
| Accept full suggestion | `Tab` | `Tab` |
| Reject suggestion | `Escape` | `Escape` |
| Accept next word only | `Ctrl + →` | `Cmd + →` |
| Next suggestion | `Alt + ]` | `Option + ]` |
| Previous suggestion | `Alt + [` | `Option + [` |
| Open all suggestions panel | `Ctrl + Enter` | `Ctrl + Enter` |
| Trigger suggestion manually | `Alt + \` | `Option + \` |

### 2.2 The Comment Formula for SQL

The quality of inline completions scales directly with the precision of your comment. Use this formula:

```
-- [ACTION verb] [OBJECT] [FILTERS/CONDITIONS] [OUTPUT SHAPE] [STYLE CONSTRAINT]
```

---

#### Example 1 — Loss Ratio by Plan

**You type:**
```sql
-- Calculate loss ratio per plan_id for 2024 APPROVED claims only.
-- Include: plan_id, total_claims, total_claimed, total_paid, loss_ratio_pct.
-- Handle NULL paid_amount. Use NULLIF. Order by loss_ratio_pct DESC.
```

**Copilot generates:**
```sql
SELECT
    plan_id,
    COUNT(claim_id)                                                      AS total_claims,
    SUM(claimed_amount)                                                  AS total_claimed,
    SUM(COALESCE(paid_amount, 0))                                        AS total_paid,
    ROUND(
        SUM(COALESCE(paid_amount, 0)) / NULLIF(SUM(claimed_amount), 0) * 100,
        2
    )                                                                    AS loss_ratio_pct
FROM INSURANCE.PMI.CLAIMS
WHERE claim_status     = 'APPROVED'
  AND YEAR(claim_date) = 2024
GROUP BY plan_id
ORDER BY loss_ratio_pct DESC;
```

---

#### Example 2 — Window Functions with QUALIFY

**You type:**
```sql
-- For each member, get their most recent APPROVED claim only.
-- Include: member_id, claim_id, claim_date, diagnosis_code, paid_amount.
-- Use QUALIFY with ROW_NUMBER partitioned by member_id, ordered by claim_date DESC.
```

**Copilot generates:**
```sql
SELECT
    member_id,
    claim_id,
    claim_date,
    diagnosis_code,
    paid_amount
FROM INSURANCE.PMI.CLAIMS
WHERE claim_status = 'APPROVED'
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY member_id
    ORDER BY claim_date DESC
) = 1;
```

---

#### Example 3 — ICD-10 CASE WHEN Block (Pattern Seeding)

Write the first two branches manually. Copilot fills the rest:

```sql
-- Map diagnosis_code to clinical_category using validated ICD-10 ranges.
-- STRING comparisons only — never cast ICD-10 codes to integer.
SELECT
    claim_id,
    diagnosis_code,
    CASE
        WHEN LEFT(diagnosis_code, 1) = 'I'
            THEN 'Cardiovascular'
        WHEN LEFT(diagnosis_code, 3) BETWEEN 'C00' AND 'D49'
            THEN 'Oncology'
        -- [cursor here — Copilot continues]
```

**Copilot auto-completes:**
```sql
        WHEN LEFT(diagnosis_code, 1) = 'M'
            THEN 'Musculoskeletal'
        WHEN LEFT(diagnosis_code, 1) = 'F'
            THEN 'Mental Health'
        WHEN LEFT(diagnosis_code, 1) = 'J'
            THEN 'Respiratory'
        WHEN LEFT(diagnosis_code, 1) = 'K'
            THEN 'Digestive'
        WHEN LEFT(diagnosis_code, 1) = 'G'
            THEN 'Neurological'
        WHEN LEFT(diagnosis_code, 3) BETWEEN 'E10' AND 'E14'
            THEN 'Diabetes'
        WHEN LEFT(diagnosis_code, 1) IN ('S', 'T')
            THEN 'Orthopaedic / Trauma'
        ELSE 'Other'
    END AS clinical_category
FROM INSURANCE.PMI.CLAIMS;
```

---

#### Example 4 — Snowpark Python Stored Procedure Skeleton

**You type:**
```python
# Snowflake Stored Procedure: TRANSFORM_PMI_CLAIMS_SILVER
# Handler: run(session: Session) -> str
# Reads INSURANCE.PMI.CLAIMS, excludes DENIED, casts types,
# derives icd10_category_derived, coalesces paid_amount,
# extracts metadata:auth_code using GET_PATH,
# writes to INSURANCE.PMI.CLAIMS_SILVER, returns row count.
```

**Copilot generates the full function body:**
```python
from snowflake.snowpark import Session
from snowflake.snowpark import functions as F
from snowflake.snowpark.types import StringType, DecimalType

def run(session: Session) -> str:
    source = session.table('INSURANCE.PMI.CLAIMS').filter(
        F.upper(F.col('CLAIM_STATUS')) != 'DENIED'
    )

    silver = source.select(
        F.col('CLAIM_ID').cast(StringType())                       .alias('CLAIM_ID'),
        F.col('MEMBER_ID').cast(StringType())                      .alias('MEMBER_ID'),
        F.col('PROVIDER_ID').cast(StringType())                    .alias('PROVIDER_ID'),
        F.col('PLAN_ID').cast(StringType())                        .alias('PLAN_ID'),
        F.col('ADMISSION_DATE').cast('DATE')                       .alias('ADMISSION_DATE'),
        F.col('DISCHARGE_DATE').cast('DATE')                       .alias('DISCHARGE_DATE'),
        F.col('CLAIM_DATE').cast('DATE')                           .alias('CLAIM_DATE'),
        F.upper(F.col('DIAGNOSIS_CODE'))                           .alias('DIAGNOSIS_CODE'),
        F.upper(F.col('PROCEDURE_CODE'))                           .alias('PROCEDURE_CODE'),
        F.col('CLAIMED_AMOUNT').cast(DecimalType(12, 2))           .alias('CLAIMED_AMOUNT'),
        F.coalesce(F.col('PAID_AMOUNT'), F.lit(0))
         .cast(DecimalType(12, 2))                                 .alias('PAID_AMOUNT'),
        F.upper(F.col('CLAIM_STATUS'))                             .alias('CLAIM_STATUS'),
        F.upper(F.col('CLAIM_TYPE'))                               .alias('CLAIM_TYPE'),
        F.when(F.substring('DIAGNOSIS_CODE',1,1) == 'I',          'Cardiovascular')
         .when(F.substring('DIAGNOSIS_CODE',1,3).between('C00','D49'), 'Oncology')
         .when(F.substring('DIAGNOSIS_CODE',1,1) == 'M',          'Musculoskeletal')
         .when(F.substring('DIAGNOSIS_CODE',1,1) == 'F',          'Mental Health')
         .when(F.substring('DIAGNOSIS_CODE',1,1) == 'J',          'Respiratory')
         .when(F.substring('DIAGNOSIS_CODE',1,1) == 'K',          'Digestive')
         .when(F.substring('DIAGNOSIS_CODE',1,1) == 'G',          'Neurological')
         .when(F.substring('DIAGNOSIS_CODE',1,3).between('E10','E14'), 'Diabetes')
         .when(F.substring('DIAGNOSIS_CODE',1,1).isin(['S','T']), 'Orthopaedic / Trauma')
         .otherwise('Other')                                       .alias('ICD10_CATEGORY_DERIVED'),
        F.get_path(F.col('METADATA'), F.lit('auth_code'))
         .cast(StringType())                                       .alias('AUTH_CODE'),
        F.get_path(F.col('METADATA'), F.lit('notes'))
         .cast(StringType())                                       .alias('CLAIM_NOTES'),
        F.datediff('day', F.col('ADMISSION_DATE'), F.col('DISCHARGE_DATE'))
                                                                   .alias('LENGTH_OF_STAY_DAYS'),
        (F.col('CLAIMED_AMOUNT') - F.coalesce(F.col('PAID_AMOUNT'), F.lit(0)))
                                                                   .alias('UNRECOVERED_AMOUNT'),
        F.col('CREATED_AT'),
    )

    session.sql('TRUNCATE TABLE INSURANCE.PMI.CLAIMS_SILVER').collect()
    silver.write.mode('append').save_as_table('INSURANCE.PMI.CLAIMS_SILVER')
    rows = silver.count()
    return f'SUCCESS — {rows} rows loaded to CLAIMS_SILVER'
```

### 2.3 Next Edit Suggestions (NES)

NES predicts your *next* edit after accepting a completion — not just what comes after the cursor but what you are *likely to change next* elsewhere in the file.

**PMI scenario — you've just changed `claim_date` to `admission_date` in line 12:**

NES detects you're in a date-column refactor and highlights the next three occurrences of `claim_date` that should probably also change, with inline ghost-text showing the suggested replacement. Press `Tab` to accept each in sequence.

**Enable NES:**
```json
// .vscode/settings.json
{
  "github.copilot.nextEditSuggestions.enabled": true
}
```

---

## SECTION 3 — Copilot Chat (Sidebar & Inline)

### 3.1 Opening Chat

| Mode | Shortcut | Use When |
|---|---|---|
| Sidebar Chat | `Ctrl+Shift+I` / `Cmd+Shift+I` | Multi-turn conversations, complex tasks |
| Inline Chat | `Ctrl+I` / `Cmd+I` | Edit selected code in-place |
| Quick Chat | `Ctrl+Shift+/` | One-shot question without opening sidebar |

### 3.2 Sidebar Chat — The Pair Programmer Workflow

Sidebar Chat is a persistent multi-turn conversation. Copilot remembers context within the session. Use it for everything that takes more than one exchange.

---

#### Chat Use Case 1 — Explain Legacy SQL

Select the code block in your editor, then press `Ctrl+Shift+I` and ask:

```
Explain this SQL query line by line in plain English.
Assume it queries a PMI medical insurance claims system.
Suggest better column alias names and flag any Snowflake anti-patterns.
```

**Example legacy SQL passed to Chat:**
```sql
SELECT A.MBR, SUM(B.PD) PD_TOT, COUNT(*) CNT,
SUM(CASE WHEN B.STAT='A' AND B.PD>0 THEN 1 ELSE 0 END) APPR,
SUM(B.CL)-SUM(B.PD) UNRECOV
FROM MBR_DIM A JOIN CLM_FCT B ON A.MBR=B.MBR
WHERE B.DT BETWEEN '2023-01-01' AND '2023-12-31'
GROUP BY A.MBR HAVING SUM(B.PD)>1000
```

**Copilot Chat explains:**
> Joins a member dimension to a claims fact table on member ID. Aggregates per member: total paid (`PD_TOT`), total claim count (`CNT`), count of approved non-zero claims (`APPR`), and the unrecovered amount — what was claimed but not paid (`UNRECOV`). Filters to 2023, returns only members where total paid exceeds 1,000.
>
> **Better aliases:** `MBR` → `member_id`, `PD_TOT` → `total_paid`, `APPR` → `approved_claim_count`, `UNRECOV` → `unrecovered_amount`.
>
> **Anti-patterns:** Uses `BETWEEN` with string-cast dates — safer as `claim_date >= '2023-01-01' AND claim_date < '2024-01-01'`. Implicit join condition could benefit from explicit `INNER JOIN` notation.

---

#### Chat Use Case 2 — Query Optimisation

```
My query joining INSURANCE.PMI.CLAIMS to a MEMBERS table
runs for 4+ minutes on COMPUTE_WH XL. It scans 18 months of data.
Suggest Snowflake-specific optimisations focused on:
micro-partition pruning, clustering keys, and CTE pre-filtering.
Show before/after code.
```

**Copilot Chat response:**

```sql
-- ── BEFORE: filter after join (no pruning benefit) ───────────────────────────
SELECT m.member_name, c.diagnosis_code, c.paid_amount
FROM INSURANCE.PMI.CLAIMS c
JOIN INSURANCE.PMI.MEMBERS m ON c.member_id = m.member_id
WHERE c.claim_date >= '2023-01-01';   -- Snowflake scans full table first

-- ── AFTER: pre-filter in CTE (micro-partitions pruned before join) ───────────
WITH recent_claims AS (
    -- Filter claim_date FIRST — Snowflake prunes micro-partitions here
    -- before the join executes
    SELECT claim_id, member_id, diagnosis_code, paid_amount
    FROM INSURANCE.PMI.CLAIMS
    WHERE claim_date >= '2023-01-01'    -- ← pruning happens here
      AND claim_status != 'DENIED'
)
SELECT m.member_name, rc.diagnosis_code, rc.paid_amount
FROM recent_claims rc
JOIN INSURANCE.PMI.MEMBERS m ON rc.member_id = m.member_id;

-- ── Additional: add a clustering key on the high-cardinality filter column ────
ALTER TABLE INSURANCE.PMI.CLAIMS CLUSTER BY (claim_date);
```

---

#### Chat Use Case 3 — Build a Full Task DAG

```
Build a Snowflake Task DAG called PMI_CLAIMS_DAILY_REFRESH with three tasks:
1. Root: truncate and reload INSURANCE.PMI.CLAIMS from INSURANCE.RAW.CLAIMS_LANDING.
   Schedule: daily at 06:00 UTC. Return row count via RETURN statement.
2. Child 1: call TRANSFORM_PMI_CLAIMS_SILVER stored procedure.
   Use SYSTEM$GET_PREDECESSOR_RETURN_VALUE to skip if 0 rows loaded.
3. Child 2: read DQ_LOG for failures in last hour. Alert via NOTIFY_SLACK
   stored procedure if any failures found.
Include: resume order (children before root), monitoring query.
Snowflake dialect only. Use CTEs. Show the full code.
```

**Copilot Chat generates the complete Task DAG — three tasks, audit log table, resume statements, and monitoring query** (identical in structure to what CoCo produces, but generated through conversation rather than agentic execution).

---

### 3.3 Inline Chat (`Ctrl+I`)

Inline Chat opens directly inside the editor at your cursor or selection. It is ideal for quick refactors without leaving your file.

**Select a slow aggregation, press `Ctrl+I`, type:**
```
Refactor to improve Snowflake micro-partition pruning.
Move all claim_date filters into a CTE before any JOIN.
Keep the business logic identical.
```

**Select a CASE WHEN block, press `Ctrl+I`, type:**
```
Add a 'Orthopaedic / Trauma' category for ICD-10 codes starting with S or T.
Maintain the existing branch order.
```

**Select a stored procedure, press `Ctrl+I`, type:**
```
Add a TRY/CATCH block around the INSERT and write any exception
to INSURANCE.PMI.ERROR_LOG with the procedure name, error message,
and CURRENT_TIMESTAMP.
```

### 3.4 Quick Chat (`Ctrl+Shift+/`)

One-shot question that overlays on the editor without opening the sidebar. Best for lookups without breaking flow.

```
What is the Snowflake function equivalent of SQL Server's FORMAT() for dates?
```
> `TO_CHAR(date_col, 'YYYY-MM-DD')`

```
What does QUALIFY do in Snowflake?
```
> Filters window function results without a subquery wrapper — equivalent to WHERE but evaluated after window functions.

---

## SECTION 4 — Slash Commands

Slash commands are typed directly in Chat. They trigger specific Copilot behaviours.

### `/explain`

Select any code block → Chat → `/explain`

**Selected code:**
```sql
WHERE LEFT(diagnosis_code, 3) BETWEEN 'I20' AND 'I25'
   OR LEFT(diagnosis_code, 3) BETWEEN 'I60' AND 'I69'
```

**Copilot `/explain`:**
> The first range (I20–I25) covers ischaemic heart diseases including angina and acute myocardial infarction. The second range (I60–I69) covers cerebrovascular diseases including haemorrhagic stroke, ischaemic stroke, and TIA. Together this filters for major cardiovascular events. Note: this uses string-range comparison on the first three characters of the ICD-10 code, which is correct — casting to integer would break on alphanumeric codes like I21.9.

---

### `/fix`

Select broken code → Chat → `/fix` + description of the problem.

**Broken code:**
```sql
-- Trying to flatten the flags array from the metadata VARIANT column
SELECT claim_id, value AS flag
FROM INSURANCE.PMI.CLAIMS,
     JSON_EACH(metadata, 'flags');   -- JSON_EACH does not exist in Snowflake
```

**You type:** `/fix Use correct Snowflake VARIANT FLATTEN syntax`

**Copilot `/fix` output:**
```sql
-- Correct Snowflake syntax: LATERAL FLATTEN on the flags array
SELECT
    c.claim_id,
    f.value::STRING AS flag
FROM INSURANCE.PMI.CLAIMS c,
LATERAL FLATTEN(INPUT => c.metadata:flags) f
WHERE c.metadata:flags IS NOT NULL;
```

---

### `/tests`

Select a stored procedure or query → Chat → `/tests` + criteria.

**Your prompt:**
```
/tests Generate SQL data quality assertions for INSURANCE.PMI.CLAIMS_SILVER.
Cover:
1. No null claim_ids
2. No duplicate claim_ids
3. diagnosis_code matches ICD-10 format
4. procedure_code is 5 numeric digits where not null
5. paid_amount never exceeds claimed_amount
6. icd10_category_derived is one of the 10 valid values
7. claim_status not DENIED (excluded in silver layer)
Each test returns 0 rows if passing. Snowflake SQL.
```

**Copilot `/tests` output:**
```sql
-- ── Test 1: No null claim_ids ─────────────────────────────────────────────────
SELECT 'NULL_CLAIM_IDS' AS test_name, COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE claim_id IS NULL;

-- ── Test 2: No duplicate claim_ids ───────────────────────────────────────────
SELECT 'DUPLICATE_CLAIM_IDS' AS test_name, COUNT(*) AS failures
FROM (
    SELECT claim_id
    FROM INSURANCE.PMI.CLAIMS_SILVER
    GROUP BY claim_id
    HAVING COUNT(*) > 1
);

-- ── Test 3: ICD-10 format validation ─────────────────────────────────────────
SELECT 'INVALID_ICD10_FORMAT' AS test_name,
       COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE NOT REGEXP_LIKE(diagnosis_code, '^[A-Z][0-9]{2}(\.[0-9A-Z]{1,4})?$');

-- ── Test 4: CPT procedure code (5 digits, where not null) ────────────────────
SELECT 'INVALID_CPT_CODE' AS test_name, COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE procedure_code IS NOT NULL
  AND NOT REGEXP_LIKE(procedure_code, '^[0-9]{5}$');

-- ── Test 5: paid_amount must not exceed claimed_amount ────────────────────────
SELECT 'PAID_EXCEEDS_CLAIMED' AS test_name, COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE paid_amount > claimed_amount;

-- ── Test 6: valid icd10_category_derived values ───────────────────────────────
SELECT 'INVALID_ICD10_CATEGORY' AS test_name, COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE icd10_category_derived NOT IN (
    'Cardiovascular', 'Oncology', 'Musculoskeletal', 'Mental Health',
    'Respiratory', 'Digestive', 'Neurological', 'Diabetes',
    'Orthopaedic / Trauma', 'Other'
);

-- ── Test 7: no DENIED claims in silver layer ──────────────────────────────────
SELECT 'DENIED_IN_SILVER' AS test_name, COUNT(*) AS failures
FROM INSURANCE.PMI.CLAIMS_SILVER
WHERE claim_status = 'DENIED';

-- ── Combined runner ────────────────────────────────────────────────────────────
-- Run all tests and show only failures
WITH tests AS (
    SELECT 'NULL_CLAIM_IDS'       AS test_name,
           COUNT(*) AS failures
    FROM INSURANCE.PMI.CLAIMS_SILVER WHERE claim_id IS NULL
    UNION ALL
    SELECT 'DUPLICATE_CLAIM_IDS', COUNT(*)
    FROM (SELECT claim_id FROM INSURANCE.PMI.CLAIMS_SILVER
          GROUP BY claim_id HAVING COUNT(*) > 1)
    UNION ALL
    SELECT 'INVALID_ICD10_FORMAT', COUNT(*)
    FROM INSURANCE.PMI.CLAIMS_SILVER
    WHERE NOT REGEXP_LIKE(diagnosis_code, '^[A-Z][0-9]{2}(\.[0-9A-Z]{1,4})?$')
    UNION ALL
    SELECT 'PAID_EXCEEDS_CLAIMED', COUNT(*)
    FROM INSURANCE.PMI.CLAIMS_SILVER WHERE paid_amount > claimed_amount
    UNION ALL
    SELECT 'DENIED_IN_SILVER', COUNT(*)
    FROM INSURANCE.PMI.CLAIMS_SILVER WHERE claim_status = 'DENIED'
)
SELECT * FROM tests WHERE failures > 0
ORDER BY failures DESC;
```

---

### `/doc`

Select any function or procedure → `/doc` → generates inline documentation.

**Selected function:**
```python
def run(session: Session) -> str:
    source = session.table('INSURANCE.PMI.CLAIMS').filter(...)
    ...
```

**Copilot `/doc` output:**
```python
def run(session: Session) -> str:
    """
    Snowpark Python handler for the TRANSFORM_PMI_CLAIMS_SILVER stored procedure.

    Reads raw PMI claims from INSURANCE.PMI.CLAIMS, applies cleaning and enrichment
    transformations, and writes the result to INSURANCE.PMI.CLAIMS_SILVER.

    Transformations applied:
        - Excludes DENIED claims
        - Casts all columns to canonical types
        - Derives icd10_category_derived from ICD-10 code ranges
        - Coalesces NULL paid_amount values to 0 (PENDING claims)
        - Extracts auth_code and notes from the metadata VARIANT column via GET_PATH
        - Derives length_of_stay_days and unrecovered_amount

    Args:
        session (Session): Active Snowpark session injected by Snowflake runtime.

    Returns:
        str: Status message in the format 'SUCCESS — {n} rows loaded to CLAIMS_SILVER'
             or 'FAILED — {error message}' on exception.

    Raises:
        Does not raise — exceptions are caught and returned as a FAILED status string.
    """
```

---

### `/new`

Scaffolds a new file from scratch.

```
/new Create a new Snowflake SQL file for a stored procedure called
GENERATE_TEST_CLAIMS. Parameters: p_num_rows INT, p_start_date DATE,
p_end_date DATE. Generates realistic fake PMI claims with:
- claim_ids in CLM-YYYY-XXXXXX format using SEQ4()
- mix of ICD-10 codes: I21.9, J18.9, M54.5, F32.1, C34.1
- weighted claim_status: 60% APPROVED, 20% DENIED, 15% PENDING, 5% APPEALED
- valid PARSE_JSON metadata with auth_code and flags array
- paid_amount always <= claimed_amount, NULL for PENDING
Snowflake SQL. Show full CREATE OR REPLACE PROCEDURE.
```

---

## SECTION 5 — @Agents (Participants)

@Agents extend Chat with specialised capabilities. Type `@` in the Chat input to see available agents.

### `@workspace`

Gives Copilot access to every file in your VS Code workspace — not just open tabs.

```
@workspace Find all stored procedures in this project that query
INSURANCE.PMI.CLAIMS without filtering on claim_date first.
List the file names and line numbers.
```

```
@workspace Are there any SQL files that reference metadata:auth_code
using JSON_EXTRACT instead of Snowflake colon notation?
List them so I can fix the syntax.
```

```
@workspace What Snowflake objects does this project create?
Give me a summary by object type: tables, views, procedures, tasks.
```

### `@vscode`

Controls VS Code settings and explains IDE features.

```
@vscode How do I set up a launch configuration to run SnowSQL scripts
from VS Code with environment variable injection for credentials?
```

```
@vscode Create a VS Code tasks.json that runs my SnowSQL deployment
script deploy/claims_pipeline.sql against the DEV environment.
```

### `@terminal`

Reads your last terminal command and its output as context.

After a failed SnowSQL execution:
```
@terminal The last command failed. Explain the Snowflake error
and suggest the correct SQL fix. Apply it to the file I have open.
```

After a slow query plan:
```
@terminal I just ran EXPLAIN on a CLAIMS query and pasted the output above.
Identify the most expensive nodes and suggest targeted optimisations.
```

### `@github`

Searches GitHub Issues, PRs, and your codebase history.

```
@github Search for any open issues in this repo related to
the PMI claims Task DAG failing on zero-row loads.
Summarise the reported symptoms and any proposed fixes.
```

```
@github Show me the git history for procedures/transform_pmi_claims_silver.sql.
What changed in the last 3 commits?
```

---

## SECTION 6 — #Context Variables

Context variables are the most powerful way to feed Copilot exactly the right information in Chat. Type `#` in the Chat input.

### `#file`

Pins a specific file as context regardless of whether it's open.

```
Using #file:schema/claims_ddl.sql as the authoritative schema,
write a Snowflake stored procedure that calculates monthly cohort
retention: for each month, what % of members who made a claim
also made a claim the following month?
```

```
#file:procedures/transform_pmi_claims_silver.sql
#file:tests/dq_assertions.sql
Review these two files together. Do the DQ assertions cover
all the transformations in the stored procedure?
List any gaps.
```

### `#selection`

References the currently highlighted code block in your editor.

1. Select a complex CASE WHEN block
2. In Chat: `#selection Refactor this into a Snowflake UDF called CLASSIFY_ICD10 that takes diagnosis_code VARCHAR as input and returns the clinical category VARCHAR`

### `#codebase`

Indexes your entire workspace for semantic search. Slower but thorough.

```
#codebase Find every place in this project where paid_amount is used
in an aggregation WITHOUT a COALESCE wrapper. List file and line number.
```

```
#codebase What naming convention does this project use for
Snowflake Task names? Summarise the pattern from existing files.
```

### `#terminalLastCommand`

Feeds the last terminal command + output into Chat.

Run a query in SnowSQL that errors, then in Chat:
```
#terminalLastCommand Explain this Snowflake error and write
the corrected SQL.
```

### `#terminalSelection`

Select text in the VS Code terminal, then reference it in Chat.

---

## SECTION 7 — Copilot Edits (Multi-File Mode)

Copilot Edits is the mode for changes that span multiple files simultaneously. Open it with `Ctrl+Shift+I` then click "Open Copilot Edits", or use the Edits icon in the sidebar.

### How It Works

1. You add files to the "Working Set" (drag from explorer or use the + button)
2. You describe the change in natural language
3. Copilot proposes a diff across all files simultaneously
4. You review each diff with Accept/Discard per file

### PMI Use Case 1 — Add a New Column Across the Pipeline

**Working Set:**
```
schema/claims_ddl.sql
procedures/transform_pmi_claims_silver.sql
tests/dq_assertions.sql
sql/monitoring/task_run_log.sql
```

**Your Edits prompt:**
```
Add a new column risk_score NUMBER(5,2) to the PMI claims pipeline.
It should:
1. Be added to INSURANCE.PMI.CLAIMS_SILVER in the DDL file
2. Be derived in the stored procedure as:
   ROUND(claimed_amount / NULLIF(paid_amount, 0), 2)
   capped at 99.99 using LEAST()
3. Have a DQ test added: risk_score between 0 and 99.99 where not null
4. Be logged in the task run log schema as a new metric column
Make all changes consistent across all four files.
```

Copilot produces a unified diff across all four files in one go. You review and accept each.

### PMI Use Case 2 — Rename a Column Safely

**Working Set:** all `.sql` and `.py` files in the project

**Prompt:**
```
Rename icd10_category to icd10_category_raw throughout the entire project.
The derived silver-layer version should become icd10_category_derived.
Update all references consistently. Flag any place where the rename
is ambiguous — e.g. where both old and new column might coexist in a JOIN.
```

### PMI Use Case 3 — Add Error Handling to All Stored Procedures

**Working Set:** all files in `procedures/`

**Prompt:**
```
Every stored procedure in this folder should have a TRY/CATCH block.
On catch: write the procedure name, error message, SQLSTATE,
and CURRENT_TIMESTAMP to INSURANCE.PMI.ERROR_LOG.
The procedure should then RETURN 'FAILED — ' || SQLERRM.
Add this consistently to every procedure that doesn't already have it.
```

---

## SECTION 8 — Agent Mode

Agent Mode is Copilot's most powerful feature. It operates autonomously: it reads files, runs terminal commands, interprets output, iterates on errors, and edits multiple files — all in a loop until the task is complete or it needs your input.

**Enable:** In VS Code Chat, select model dropdown → choose a model that supports Agent Mode (Claude Sonnet, GPT-4o) → the Agent Mode toggle appears.

### What Agent Mode Can Do

- Execute terminal commands (with your approval)
- Read file contents without you opening them
- Run SQL validation via SnowSQL
- Iterate when a command fails — it reads the error and tries again
- Edit multiple files in one pass

### Agent Mode Use Case 1 — End-to-End Pipeline Build

**Prompt:**
```
Build the complete PMI claims daily refresh pipeline as Snowflake-native objects.

Deliverables:
1. schema/silver_tables.sql — DDL for CLAIMS_SILVER and DQ_LOG
2. procedures/transform_pmi_claims_silver.sql — Snowpark Python stored procedure
3. procedures/dq_checker.sql — stored procedure that reads DQ_LOG and calls NOTIFY_SLACK on failures
4. tasks/pmi_daily_refresh_dag.sql — Task DAG: root (reload) → child1 (silver) → child2 (DQ gate)
5. tests/dq_assertions.sql — standalone SQL assertions for CLAIMS_SILVER
6. deploy/deploy_claims_pipeline.sh — SnowSQL deployment script that runs all files in correct order

Use our copilot-instructions.md standards throughout.
After creating each file, validate the SQL syntax by running it
through SnowSQL in dry-run mode. Fix any errors automatically.
```

Agent Mode will:
1. Create all six files
2. Run `snowsql --dry-run` on each
3. Read any error output
4. Fix the file
5. Re-run until clean
6. Report completion

### Agent Mode Use Case 2 — Refactor and Test

```
The file procedures/transform_pmi_claims_silver.sql currently uses
a subquery wrapper instead of QUALIFY for deduplication.
Find all instances, refactor to use QUALIFY, run the DQ assertion
tests in tests/dq_assertions.sql against DEV to verify nothing broke,
and show me the before/after diff.
```

### Agent Mode Approval Settings

Agent Mode asks before running terminal commands. Configure how aggressively it asks:

```json
// .vscode/settings.json
{
  "github.copilot.chat.agent.runTasks": "ask",       // ask before running tasks
  "github.copilot.chat.agent.editFiles": "ask",       // ask before editing files
  "github.copilot.chat.agent.runCommands": "always"   // always ask for terminal commands
}
```

For a Snowflake pipeline, always keep `runCommands: "always"` — you do not want Copilot executing SnowSQL against production without confirmation.

---

## SECTION 9 — Custom Instructions

Custom Instructions let you define permanent behavioural preferences that apply to every Chat session, beyond the workspace `copilot-instructions.md`.

### User-Level Custom Instructions

Settings → GitHub Copilot → Custom Instructions (applies to all projects):

```
I am a Snowflake Data Engineer. My stack is 100% Snowflake-native:
Snowpark Python, SQL Stored Procedures, Task DAGs, Dynamic Tables.
Always default to Snowflake dialect. Never suggest dbt, Airflow,
or other external transformation tools. Prefer CTEs over subqueries.
Always COALESCE nullable numeric columns in aggregations.
```

### Workspace-Level Custom Instructions

In `.github/copilot-instructions.md` (already covered in Section 1.4). The workspace file supplements but does not replace user-level instructions.

### Per-Chat Model Selection

In the Chat input, click the model selector to choose per-session:

| Model | Best For |
|---|---|
| Claude Sonnet 4.6 | Complex multi-step reasoning, large stored procedures |
| GPT-4o | Fast iteration, inline suggestions |
| o3 | Mathematical/statistical tasks (e.g. actuarial loss ratio modelling) |
| Gemini 1.5 Pro | Very long context (paste entire pipeline codebases) |

---

## SECTION 10 — Copilot in the Terminal

GitHub Copilot integrates directly into the VS Code terminal. Press `Ctrl+I` inside the terminal panel to activate.

### Terminal Use Case 1 — SnowSQL Command Generation

```
# In terminal Copilot (Ctrl+I):
Generate a SnowSQL command to deploy deploy/claims_pipeline.sql
to my Snowflake DEV environment, reading credentials from
environment variables SNOWFLAKE_USER and SNOWFLAKE_PASSWORD,
using account xy12345.eu-west-1 and warehouse COMPUTE_WH.
```

**Copilot generates:**
```bash
snowsql \
  --accountname xy12345.eu-west-1 \
  --username "$SNOWFLAKE_USER" \
  --password "$SNOWFLAKE_PASSWORD" \
  --warehouse COMPUTE_WH \
  --dbname INSURANCE \
  --schemaname PMI \
  --rolename DATA_ENGINEER \
  --filename deploy/claims_pipeline.sql \
  --option exit_on_error=true
```

### Terminal Use Case 2 — Explain a Snowflake Error

After a failed SnowSQL run, press `Ctrl+I` in the terminal:
```
Explain this Snowflake error: SQL compilation error: error line 14
at position 8: invalid identifier 'METADATA:AUTH_CODE'. Suggest the fix.
```

**Copilot explains:**
> Snowflake's colon notation for VARIANT access is case-sensitive when the path key contains uppercase letters. Use `metadata:auth_code::STRING` (lowercase key) or `GET_PATH(metadata, 'auth_code')::STRING` instead of `METADATA:AUTH_CODE`.

### Terminal Use Case 3 — ADO Pipeline Trigger

```
# In terminal Copilot:
Write an az devops CLI command to trigger the ADO pipeline
named "PMI-Claims-Deploy" in project "data-platform",
passing variable DEPLOY_ENV=DEV and SNOWFLAKE_SCHEMA=PMI.
```

---

## SECTION 11 — Copilot for Azure DevOps & CI/CD

Your ADO + Snowflake CI/CD workflow is a natural fit for Copilot.

### ADO Pipeline YAML Generation

**Prompt in Chat:**
```
Write an Azure DevOps pipeline YAML called pmi-claims-deploy.yml that:
1. Triggers on push to branches matching 'release/*'
2. Uses a variable group 'snowflake-credentials' (contains SNOWFLAKE_USER,
   SNOWFLAKE_PASSWORD, SNOWFLAKE_ACCOUNT)
3. Stage 1 — Deploy to DEV:
   Runs all .sql files in deploy/ folder alphabetically via SnowSQL
   Uses INSURANCE database, PMI schema, COMPUTE_WH
4. Stage 2 — Run DQ Tests (depends on Stage 1):
   Executes tests/dq_assertions.sql via SnowSQL
   Fails the pipeline if any test returns rows
5. Stage 3 — Deploy to PROD (manual approval gate):
   Same as Stage 1 but using PROD variable group
Show the full YAML with proper job dependencies and error handling.
```

**Copilot generates:**
```yaml
# pmi-claims-deploy.yml
trigger:
  branches:
    include:
      - release/*

variables:
  - group: snowflake-credentials   # SNOWFLAKE_USER, SNOWFLAKE_PASSWORD, SNOWFLAKE_ACCOUNT

stages:

  # ── Stage 1: Deploy to DEV ────────────────────────────────────────────────
  - stage: DeployDev
    displayName: 'Deploy to Snowflake DEV'
    jobs:
      - job: DeploySQL
        displayName: 'Run SnowSQL deployment scripts'
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - task: UsePythonVersion@0
            inputs:
              versionSpec: '3.11'

          - script: pip install snowflake-connector-python
            displayName: 'Install Snowflake connector'

          - script: |
              pip install snowsql
              for sql_file in $(ls deploy/*.sql | sort); do
                echo "Deploying: $sql_file"
                snowsql \
                  --accountname $(SNOWFLAKE_ACCOUNT) \
                  --username $(SNOWFLAKE_USER) \
                  --password $(SNOWFLAKE_PASSWORD) \
                  --warehouse COMPUTE_WH \
                  --dbname INSURANCE \
                  --schemaname PMI \
                  --rolename DATA_ENGINEER \
                  --filename "$sql_file" \
                  --option exit_on_error=true
              done
            displayName: 'Deploy SQL files to DEV'

  # ── Stage 2: DQ Test Gate ─────────────────────────────────────────────────
  - stage: DQTests
    displayName: 'Run DQ Assertions'
    dependsOn: DeployDev
    condition: succeeded()
    jobs:
      - job: RunDQTests
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - script: |
              pip install snowsql
              OUTPUT=$(snowsql \
                --accountname $(SNOWFLAKE_ACCOUNT) \
                --username $(SNOWFLAKE_USER) \
                --password $(SNOWFLAKE_PASSWORD) \
                --warehouse COMPUTE_WH \
                --dbname INSURANCE \
                --schemaname PMI \
                --rolename DATA_ENGINEER \
                --filename tests/dq_assertions.sql \
                --output-format csv)

              FAILURES=$(echo "$OUTPUT" | awk -F',' 'NR>1 && $2+0 > 0' | wc -l)
              if [ "$FAILURES" -gt "0" ]; then
                echo "##vso[task.logissue type=error]DQ tests failed: $FAILURES checks have failures"
                echo "$OUTPUT"
                exit 1
              fi
              echo "All DQ tests passed."
            displayName: 'Execute DQ assertions'

  # ── Stage 3: Deploy to PROD (manual gate) ────────────────────────────────
  - stage: DeployProd
    displayName: 'Deploy to Snowflake PROD'
    dependsOn: DQTests
    condition: succeeded()
    jobs:
      - deployment: DeployProdSQL
        displayName: 'Deploy to PROD with approval gate'
        environment: 'pmi-production'    # Environment has approval check in ADO
        strategy:
          runOnce:
            deploy:
              steps:
                - script: |
                    pip install snowsql
                    for sql_file in $(ls deploy/*.sql | sort); do
                      snowsql \
                        --accountname $(SNOWFLAKE_ACCOUNT) \
                        --username $(SNOWFLAKE_USER) \
                        --password $(SNOWFLAKE_PASSWORD) \
                        --warehouse COMPUTE_WH_PROD \
                        --dbname INSURANCE \
                        --schemaname PMI \
                        --rolename DATA_ENGINEER_PROD \
                        --filename "$sql_file" \
                        --option exit_on_error=true
                    done
                  displayName: 'Deploy SQL files to PROD'
```

### PR Summary Generation

GitHub Copilot can auto-generate PR descriptions. In Chat when reviewing a PR branch:

```
@github Generate a pull request description for the current branch.
Summarise: what Snowflake objects were added or changed, which
stored procedures were modified and why, what DQ tests cover the changes,
and any breaking changes to existing queries or views.
Format as: Summary / Changes / Testing / Breaking Changes.
```

---

## SECTION 12 — Advanced Context Steering

### Technique 1 — The Schema Header Block

Paste this at the top of every `.sql` and `.py` file you work on. It is Copilot's most reliable schema source for inline completions:

```sql
-- ============================================================
-- SNOWFLAKE: INSURANCE.PMI | WAREHOUSE: COMPUTE_WH
-- TABLE: CLAIMS
-- COLUMNS: claim_id, member_id, provider_id, plan_id,
--   admission_date, discharge_date, claim_date,
--   diagnosis_code (ICD-10), procedure_code (CPT),
--   claimed_amount, paid_amount (NULL=PENDING),
--   claim_status (APPROVED|DENIED|PENDING|APPEALED),
--   claim_type (INPATIENT|OUTPATIENT|DAY_CASE|EMERGENCY),
--   icd10_category, metadata (VARIANT: auth_code,flags[],notes),
--   created_at
-- DIALECT: Snowflake only — TO_CHAR, LISTAGG, QUALIFY, GET_PATH
-- RULES: CTEs only | COALESCE(paid_amount,0) always | NULLIF denominators
-- ============================================================
```

### Technique 2 — Negative Constraints

Tell Copilot what not to do. This is particularly important for Snowflake:

```sql
-- Query claims by provider. DO NOT use SELECT *.
-- DO NOT use DATE_FORMAT (use TO_CHAR).
-- DO NOT use JSON_EXTRACT (use colon notation for VARIANT).
-- DO NOT use GROUP_CONCAT (use LISTAGG).
-- DO NOT use subqueries (use CTEs).
-- DO NOT use ROW_NUMBER() subquery wrappers (use QUALIFY).
```

### Technique 3 — Multi-File Context Strategy

Open these files simultaneously before any complex generation session:

| File | What It Teaches Copilot |
|---|---|
| `schema/claims_ddl.sql` | All column names and types |
| `procedures/transform_pmi_claims_silver.sql` | Your Snowpark coding style |
| `tests/dq_assertions.sql` | Your DQ test patterns |
| `tasks/pmi_daily_refresh_dag.sql` | Your Task DAG structure |
| `deploy/deploy_claims_pipeline.sh` | Your SnowSQL deployment pattern |

Five open files gives Copilot a comprehensive picture of your entire stack.

### Technique 4 — Persona Priming

Start every Chat session with a persona declaration:

```
You are a Senior Snowflake Data Engineer specialising in healthcare insurance data.
All code you write must:
- Use Snowflake SQL dialect exclusively (no PostgreSQL, MySQL, or ANSI functions)
- Use CTEs, never subqueries
- COALESCE(paid_amount, 0) in every aggregation
- Use QUALIFY, not ROW_NUMBER() subquery wrappers
- Access VARIANT columns with colon notation or GET_PATH()
- Never SELECT *

With that context: build me a...
```

### Technique 5 — Incremental Complexity Ladder

For very complex tasks, build up in layers rather than asking for everything at once:

```
Layer 1: "Write the CTE that filters CLAIMS to 2024 APPROVED claims
         and derives icd10_category_derived"

Layer 2: "Now extend that CTE to calculate rolling 3-month paid_amount
         per member_id using a window function"

Layer 3: "Now wrap that in a stored procedure with error handling
         that writes results to CLAIMS_COHORT_ANALYSIS"

Layer 4: "Now build the Task that calls this procedure daily
         and chains it after TASK_TRANSFORM_SILVER"
```

Each layer builds on the last. Copilot's context grows richer at each step.

---

## SECTION 13 — Test Data Generation

### Generate Realistic PMI Inserts

```sql
-- Generate 20 INSERT statements for INSURANCE.PMI.CLAIMS with realistic test data.
-- claim_ids: CLM-2024-XXXXXX (sequential using SEQ4 pattern)
-- member_ids: MBR-XXXXX (5-digit random)
-- provider_ids: PRV-XXXX (4-digit random)
-- diagnosis_codes: mix of I21.9, J18.9, M54.5, F32.1, C34.1, K57.30, G43.909, E11.9
-- procedure_codes: valid 5-digit CPT codes
-- claimed_amount: 200 to 15000
-- paid_amount: <= claimed_amount, NULL for PENDING
-- claim_status distribution: 60% APPROVED, 20% DENIED, 15% PENDING, 5% APPEALED
-- claim_type: mix of all four types
-- admission/discharge: realistic ranges, NULL for OUTPATIENT
-- metadata: valid PARSE_JSON with auth_code and flags array
-- Snowflake SQL syntax only. Use PARSE_JSON for metadata.
```

**Copilot generates (excerpt):**
```sql
INSERT INTO INSURANCE.PMI.CLAIMS
    (claim_id, member_id, provider_id, plan_id,
     admission_date, discharge_date, claim_date,
     diagnosis_code, procedure_code,
     claimed_amount, paid_amount,
     claim_status, claim_type, icd10_category, metadata)
VALUES
('CLM-2024-001823', 'MBR-10042', 'PRV-2201', 'GOLD-01',
 '2024-03-10', '2024-03-14', '2024-03-15',
 'I21.9', '99233', 8750.00, 7437.50,
 'APPROVED', 'INPATIENT', 'Cardiovascular',
 PARSE_JSON('{"auth_code":"AUTH-8821","flags":["HIGH_VALUE"],"notes":"Cardiac admission"}')),

('CLM-2024-004521', 'MBR-20187', 'PRV-1105', 'SILVER-02',
 NULL, NULL, '2024-05-22',
 'J18.9', '99213', 320.00, 272.00,
 'APPROVED', 'OUTPATIENT', 'Respiratory',
 PARSE_JSON('{"auth_code":"AUTH-4490","flags":[],"notes":"GP consultation"}')),

('CLM-2024-007734', 'MBR-30561', 'PRV-3302', 'BRONZE-03',
 '2024-06-01', '2024-06-01', '2024-06-03',
 'M54.5', '97110', 1200.00, NULL,
 'PENDING', 'DAY_CASE', 'Musculoskeletal',
 PARSE_JSON('{"auth_code":null,"flags":["AWAITING_REVIEW"],"notes":"Physio day case"}')),

('CLM-2024-009912', 'MBR-41023', 'PRV-4401', 'GOLD-01',
 '2024-07-15', '2024-07-20', '2024-07-21',
 'C34.1', '27447', 14200.00, 12069.99,
 'APPROVED', 'INPATIENT', 'Oncology',
 PARSE_JSON('{"auth_code":"AUTH-7741","flags":["HIGH_VALUE","ONCOLOGY"],"notes":"Lung resection"}'));
-- [Copilot continues for all 20 rows...]
```

### Parameterised Test Data Stored Procedure

```sql
-- Write a Snowflake stored procedure GENERATE_TEST_CLAIMS(p_num_rows INT,
-- p_start_date DATE, p_end_date DATE).
-- Use SEQ4(), RANDSTR, UNIFORM, and a VALUES table for ICD-10/CPT mapping.
-- Weighted claim_status: 60% APPROVED, 20% DENIED, 15% PENDING, 5% APPEALED.
-- PARSE_JSON for metadata. Return 'Inserted N rows'.
-- Snowflake SQL stored procedure (not Snowpark Python).
```

---

## SECTION 14 — Pitfalls & How to Avoid Them

### Pitfall 1 — Hallucinated Snowflake Functions

The single most common problem. Copilot's training data includes PostgreSQL, MySQL, and SQL Server patterns that look plausible but fail in Snowflake.

| Copilot Generates (Wrong) | Snowflake Correct |
|---|---|
| `JSON_EXTRACT(metadata, '$.auth_code')` | `metadata:auth_code::STRING` |
| `metadata->>'auth_code'` | `GET_PATH(metadata, 'auth_code')::STRING` |
| `JSON_VALUE(metadata, '$.flags[0]')` | `metadata:flags[0]::STRING` |
| `DATE_FORMAT(claim_date, '%Y-%m')` | `TO_CHAR(claim_date, 'YYYY-MM')` |
| `GROUP_CONCAT(member_id SEPARATOR ',')` | `LISTAGG(member_id, ',')` |
| `NOW()` | `CURRENT_TIMESTAMP()` |
| `REGEXP_MATCH(col, pattern)` | `REGEXP_LIKE(col, pattern)` |
| `EXTRACT(EPOCH FROM col)` | `DATE_PART('epoch_second', col)` |
| `ARRAY_AGG(col) FILTER (WHERE ...)` | `ARRAY_AGG(CASE WHEN ... THEN col END)` |
| `ISNULL(col)` | `col IS NULL` |

**Prevention:** Put this in your `copilot-instructions.md` and repeat it in the comment of any file involving VARIANT or date formatting:
```
Snowflake dialect only. VARIANT: colon notation or GET_PATH.
Dates: TO_CHAR. Aggregation: LISTAGG. No ANSI/PostgreSQL/MySQL functions.
```

### Pitfall 2 — VARIANT Access Syntax Errors

Copilot gets VARIANT access wrong more often than any other Snowflake-specific feature.

```sql
-- All these will fail or return wrong results:
SELECT JSON_EXTRACT(metadata, '$.auth_code')    -- MySQL syntax
SELECT metadata->>'auth_code'                   -- PostgreSQL syntax
SELECT metadata['auth_code']                    -- incorrect bracket notation
SELECT metadata.auth_code                       -- dot notation not valid

-- All these are correct Snowflake:
SELECT metadata:auth_code::STRING               -- colon notation (cleanest)
SELECT GET_PATH(metadata, 'auth_code')::STRING  -- GET_PATH function
SELECT metadata:flags[0]::STRING                -- array element
SELECT f.value::STRING                          -- after LATERAL FLATTEN
FROM INSURANCE.PMI.CLAIMS,
LATERAL FLATTEN(INPUT => metadata:flags) f
```

### Pitfall 3 — NULL paid_amount Silently Skewing Aggregations

Copilot consistently forgets that `paid_amount` is NULL for PENDING claims. Every SUM or AVG on `paid_amount` should COALESCE.

```sql
-- What Copilot generates (wrong):
SUM(paid_amount) / SUM(claimed_amount) AS loss_ratio

-- Correct:
SUM(COALESCE(paid_amount, 0)) / NULLIF(SUM(claimed_amount), 0) AS loss_ratio
```

Add this to every prompt that involves `paid_amount`:
```
paid_amount is NULL for PENDING claims. Use COALESCE(paid_amount, 0).
```

### Pitfall 4 — ICD-10 Integer Cast

Copilot sometimes generates integer comparisons on ICD-10 code segments. This silently produces wrong results on alphanumeric codes.

```sql
-- WRONG: implicit cast breaks on codes like M54.5
WHERE SUBSTRING(diagnosis_code, 2, 2) BETWEEN 20 AND 25

-- CORRECT: string literal comparison always
WHERE LEFT(diagnosis_code, 3) BETWEEN 'I20' AND 'I25'
```

### Pitfall 5 — SELECT * in Generated Queries

Copilot defaults to `SELECT *` especially for quick explorations. In PMI work this is expensive (the VARIANT metadata column is large) and opaque.

```sql
-- Add this to any prompt involving a SELECT:
-- DO NOT use SELECT *. Enumerate columns explicitly.
```

### Pitfall 6 — Task Resume Order

Copilot occasionally writes Task resume statements in the wrong order. In Snowflake, **children must be resumed before the root**.

```sql
-- WRONG (Copilot sometimes generates this):
ALTER TASK TASK_RELOAD_RAW_CLAIMS RESUME;  -- root first = children won't run
ALTER TASK TASK_TRANSFORM_SILVER  RESUME;

-- CORRECT:
ALTER TASK TASK_TRANSFORM_SILVER   RESUME; -- children first
ALTER TASK TASK_ALERT_GATE         RESUME; -- children first
ALTER TASK TASK_RELOAD_RAW_CLAIMS  RESUME; -- root last ✅
```

Add to your `copilot-instructions.md`: `"Task DAGs: always resume children before root task."`

### Pitfall 7 — Forgetting QUALIFY in Snowflake

Copilot trained on generic SQL defaults to ROW_NUMBER() subquery wrappers. In Snowflake, QUALIFY is cleaner and performs better.

```sql
-- Copilot default (unnecessarily verbose):
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY claim_date DESC) AS rn
    FROM INSURANCE.PMI.CLAIMS
) WHERE rn = 1;

-- What you want — add to your prompt:
-- "Use Snowflake QUALIFY clause instead of ROW_NUMBER() subquery wrapper"
SELECT *
FROM INSURANCE.PMI.CLAIMS
QUALIFY ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY claim_date DESC) = 1;
```

### Pitfall 8 — Agent Mode Running Against Wrong Environment

Agent Mode can execute terminal commands including SnowSQL. Without guardrails it could run against PROD.

**Mitigations:**
- Set `"github.copilot.chat.agent.runCommands": "always"` (always ask before executing)
- Store environment targets in `.env.dev` / `.env.prod` and never hardcode account names
- Add to `copilot-instructions.md`: `"Default environment for all SnowSQL commands is DEV. Never reference PROD unless I explicitly say 'deploy to PROD'."`

---

## Quick-Reference Cheat Sheet

```
┌─────────────────────────────────────────────────────────────────────────┐
│             GITHUB COPILOT — SNOWFLAKE ENGINEER QUICK REFERENCE        │
├───────────────────────┬─────────────────────────────────────────────────┤
│ SHORTCUTS             │                                                 │
│ Tab                   │ Accept inline suggestion                        │
│ Ctrl+I                │ Inline Chat / Terminal Copilot                  │
│ Ctrl+Shift+I          │ Open sidebar Chat / Copilot Edits               │
│ Ctrl+Shift+/          │ Quick Chat (one-shot)                           │
│ Alt+]  /  Alt+[       │ Next / previous suggestion                      │
│ Ctrl+Enter            │ Open all suggestions panel                      │
├───────────────────────┼─────────────────────────────────────────────────┤
│ SLASH COMMANDS        │                                                 │
│ /explain              │ Explain selected code                           │
│ /fix                  │ Fix selected broken code                        │
│ /tests                │ Generate DQ assertions for selected code        │
│ /doc                  │ Generate docstring / inline comments            │
│ /new                  │ Scaffold a new file from description            │
├───────────────────────┼─────────────────────────────────────────────────┤
│ @AGENTS               │                                                 │
│ @workspace            │ Search / analyse your entire project            │
│ @vscode               │ VS Code settings, launch configs                │
│ @terminal             │ Explain last command / error                    │
│ @github               │ Search issues, PRs, commit history              │
├───────────────────────┼─────────────────────────────────────────────────┤
│ #CONTEXT VARIABLES    │                                                 │
│ #file:path/file.sql   │ Pin a specific file as context                  │
│ #selection            │ Reference highlighted code in editor            │
│ #codebase             │ Index entire workspace (semantic search)        │
│ #terminalLastCommand  │ Feed last terminal output into Chat             │
├───────────────────────┼─────────────────────────────────────────────────┤
│ SNOWFLAKE PITFALL MAP │                                                 │
│ JSON_EXTRACT          │ → metadata:field::STRING                        │
│ DATE_FORMAT           │ → TO_CHAR(col, 'YYYY-MM')                       │
│ GROUP_CONCAT          │ → LISTAGG(col, ',')                             │
│ SELECT *              │ → enumerate columns explicitly                  │
│ NULL paid_amount      │ → COALESCE(paid_amount, 0)                      │
│ ROW_NUMBER subquery   │ → QUALIFY clause                                │
│ ICD-10 int cast       │ → LEFT(dx,3) with string literals               │
│ Task resume order     │ → children first, root last                     │
│ Agent Mode + PROD     │ → always ask confirmation, default to DEV       │
└───────────────────────┴─────────────────────────────────────────────────┘
```

---

## Copilot vs CoCo — The Honest Comparison for Your Stack

| Task | GitHub Copilot | Snowflake CoCo |
|---|---|---|
| Write SQL against your real schema | ⚠️ Needs manual context | ✅ Reads live catalog |
| Inline completions as you type | ✅ Seamless ghost text | ⚠️ Via extension only |
| Build Snowpark stored procedures | ✅ Excellent (with context) | ✅ Catalog-aware |
| Build Snowflake Task DAGs | ✅ With good prompting | ✅ Knows real object names |
| Execute code on your behalf | ⚠️ Agent Mode only | ✅ Core architecture |
| Build Cortex Agents / CoWork | ❌ No knowledge of Cortex | ✅ Only tool for this |
| Automations / scheduled agents | ❌ No execution engine | ✅ Native feature |
| Write ADO pipeline YAML | ✅ Excellent | ⚠️ Via MCP ADO connector |
| Refactor Python outside Snowflake | ✅ Full Python ecosystem | ⚠️ Snowpark-centric |
| Debug Terraform / infra code | ✅ General purpose | ❌ |
| Multi-file edits (Copilot Edits) | ✅ Native feature | ⚠️ Agent can do it |
| FinOps / credit analysis | ❌ No DB access | ✅ Reads ACCOUNT_USAGE |
| Governance / RBAC awareness | ❌ | ✅ Live policy enforcement |
| Works offline / air-gapped | ⚠️ Self-hosted option | ❌ Snowflake-connected |

**The practical split for your stack:**
Use GitHub Copilot for writing and refactoring code in your IDE — SQL files, Snowpark Python, ADO pipeline YAML, SnowSQL deployment scripts. Use CoCo for everything that benefits from live catalog access — building Task DAGs against real objects, FinOps analysis, Cortex Agent development, and governed production changes.

They are not substitutes for each other. Run both.