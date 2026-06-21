# GitHub Copilot for Data Engineers
## A Complete Field Guide — Anchored to a PMI Medical Claims Dataset in Snowflake

> **Audience:** Data Engineers and Analytics Engineers who want to move from "Copilot curious" to "Copilot fluent" — using it as a genuine pair programmer rather than a slightly better autocomplete.

---

## Reference Schema

Every example in this guide targets this table. Keep it open in a tab alongside your IDE.

```sql
-- SCHEMA: INSURANCE.PMI.CLAIMS
CREATE OR REPLACE TABLE INSURANCE.PMI.CLAIMS (
    claim_id          VARCHAR(20)    NOT NULL,   -- Unique claim identifier e.g. CLM-2024-001234
    member_id         VARCHAR(15)    NOT NULL,   -- Policyholder/patient ID
    provider_id       VARCHAR(15)    NOT NULL,   -- Treating hospital or clinician ID
    plan_id           VARCHAR(10)    NOT NULL,   -- Insurance plan code
    admission_date    DATE,                      -- Date patient was admitted
    discharge_date    DATE,                      -- Date patient was discharged
    claim_date        DATE           NOT NULL,   -- Date claim was submitted
    diagnosis_code    VARCHAR(10)    NOT NULL,   -- ICD-10 primary diagnosis code
    procedure_code    VARCHAR(10),               -- CPT procedure code
    claimed_amount    NUMBER(12,2)   NOT NULL,   -- Amount the provider billed
    paid_amount       NUMBER(12,2),              -- Amount the insurer paid
    claim_status      VARCHAR(20),               -- APPROVED / DENIED / PENDING / APPEALED
    claim_type        VARCHAR(30),               -- INPATIENT / OUTPATIENT / DAY_CASE / EMERGENCY
    icd10_category    VARCHAR(100),              -- Derived diagnostic category label
    metadata          VARIANT,                   -- Semi-structured: authorisation notes, flags
    created_at        TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

---

## SECTION 1 — Setting the Stage & Setup

### 1.1 Installing GitHub Copilot

| IDE | Extension / Plugin |
|---|---|
| VS Code | GitHub Copilot + GitHub Copilot Chat (Marketplace) |
| JetBrains DataGrip | GitHub Copilot plugin (Settings → Plugins) |
| JetBrains PyCharm | GitHub Copilot plugin |
| Neovim | `github/copilot.vim` |

After installing, sign in with your GitHub account that has an active Copilot licence (Individual, Business, or Enterprise).

### 1.2 Connecting VS Code to Snowflake

The most productive workflow connects your IDE directly to Snowflake so Copilot can infer object names from your open files and active query context.

**Option A — SQLTools Extension (recommended for VS Code)**

```json
// .vscode/settings.json
{
  "sqltools.connections": [
    {
      "name": "Snowflake - PMI DEV",
      "driver": "Snowflake",
      "account": "xy12345.eu-west-1",
      "database": "INSURANCE",
      "schema": "PMI",
      "warehouse": "COMPUTE_WH",
      "role": "DATA_ENGINEER",
      "username": "${env:SNOWFLAKE_USER}",
      "password": "${env:SNOWFLAKE_PASSWORD}"
    }
  ]
}
```

**Option B — DataGrip Native Connection**

DataGrip's native Snowflake driver is best-in-class. Once connected, right-click any table → *Scripted Extensions* → generate DDL. Save that DDL as `schema/claims_ddl.sql` in your project. Copilot will read this file as context.

### 1.3 Feeding Copilot the Schema (Critical Step)

Copilot has no live connection to your database. It learns your schema from open files, comments, and explicit references. Do this once per session:

**Method 1 — Keep the DDL file open**

Always have `schema/claims_ddl.sql` open in a tab. Copilot indexes all open editor tabs as context.

**Method 2 — Schema comment header (paste at the top of every SQL file)**

```sql
-- TABLE: INSURANCE.PMI.CLAIMS
-- KEY COLUMNS: claim_id (PK), member_id, provider_id, plan_id,
--   admission_date, discharge_date, claim_date, diagnosis_code (ICD-10),
--   procedure_code (CPT), claimed_amount, paid_amount, claim_status,
--   claim_type, icd10_category, metadata (VARIANT), created_at
-- DATABASE: Snowflake | WAREHOUSE: COMPUTE_WH | SCHEMA: INSURANCE.PMI
```

This single block dramatically reduces hallucinated column names.

**Method 3 — `.github/copilot-instructions.md` (Team-wide, persistent context)**

Create this file in your repo root. Copilot Chat reads it automatically for every session:

```markdown
# Copilot Instructions — PMI Claims Project

## Database
Snowflake. Database: INSURANCE. Schema: PMI. Warehouse: COMPUTE_WH.

## Primary Table: CLAIMS
- claim_id VARCHAR(20) PK
- member_id VARCHAR(15)
- provider_id VARCHAR(15)
- plan_id VARCHAR(10)
- admission_date DATE
- discharge_date DATE
- claim_date DATE
- diagnosis_code VARCHAR(10) — ICD-10 codes
- procedure_code VARCHAR(10) — CPT codes
- claimed_amount NUMBER(12,2)
- paid_amount NUMBER(12,2)
- claim_status VARCHAR(20): APPROVED | DENIED | PENDING | APPEALED
- claim_type VARCHAR(30): INPATIENT | OUTPATIENT | DAY_CASE | EMERGENCY
- icd10_category VARCHAR(100)
- metadata VARIANT — JSON: {"auth_code": "...", "flags": [...], "notes": "..."}
- created_at TIMESTAMP_NTZ

## Coding Standards
- Use CTEs, not subqueries
- Snowflake SQL dialect only (QUALIFY, FLATTEN, TO_VARIANT, PARSE_JSON, etc.)
- Column aliases in snake_case
- Always filter on claim_date range before any aggregation for partition pruning
```

---

## SECTION 2 — Core Functionalities

### 2.1 Inline Code Generation

Inline generation is Copilot's foundational mode. You write a descriptive comment; Copilot generates the code below it. The quality of the comment directly determines the quality of the output.

#### The Comment Formula

```
-- [ACTION] [OBJECT] [FILTERS] [OUTPUT SHAPE]
```

---

#### Example 1 — Loss Ratio by Plan

**You type:**
```sql
-- Calculate loss ratio (paid_amount / claimed_amount) per plan_id for 2024
-- Include total claims, total claimed, total paid, and loss ratio percentage
-- Order by loss ratio descending, exclude DENIED claims
```

**Copilot generates:**
```sql
SELECT
    plan_id,
    COUNT(claim_id)                                         AS total_claims,
    SUM(claimed_amount)                                     AS total_claimed_amount,
    SUM(paid_amount)                                        AS total_paid_amount,
    ROUND(SUM(paid_amount) / NULLIF(SUM(claimed_amount), 0) * 100, 2)
                                                            AS loss_ratio_pct
FROM INSURANCE.PMI.CLAIMS
WHERE YEAR(claim_date) = 2024
  AND claim_status != 'DENIED'
GROUP BY plan_id
ORDER BY loss_ratio_pct DESC;
```

**Pro tip:** If Copilot uses a subquery instead of CTEs, just add `-- Use a CTE` to your comment and press `Ctrl+Enter` to regenerate.

---

#### Example 2 — Top 10 Claimants by Paid Amount

**You type:**
```sql
-- Identify top 10 members by total paid_amount in 2024
-- Include member_id, number of claims, total claimed, total paid, and average days to discharge
-- Only include APPROVED claims, use a CTE
```

**Copilot generates:**
```sql
WITH approved_claims AS (
    SELECT
        member_id,
        claim_id,
        claimed_amount,
        paid_amount,
        admission_date,
        discharge_date
    FROM INSURANCE.PMI.CLAIMS
    WHERE claim_status = 'APPROVED'
      AND YEAR(claim_date) = 2024
),

member_summary AS (
    SELECT
        member_id,
        COUNT(claim_id)                                             AS claim_count,
        SUM(claimed_amount)                                         AS total_claimed,
        SUM(paid_amount)                                            AS total_paid,
        ROUND(AVG(DATEDIFF('day', admission_date, discharge_date)), 1)
                                                                    AS avg_length_of_stay_days
    FROM approved_claims
    GROUP BY member_id
)

SELECT *
FROM member_summary
ORDER BY total_paid DESC
LIMIT 10;
```

---

#### Example 3 — Member Claims History (Window Functions)

**You type:**
```sql
-- For each member, show their full claims history with a running total of paid_amount
-- Include claim rank per member (most recent first), and flag if any single claim exceeds £5000
-- Use window functions, Snowflake dialect
```

**Copilot generates:**
```sql
SELECT
    member_id,
    claim_id,
    claim_date,
    diagnosis_code,
    claimed_amount,
    paid_amount,
    ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY claim_date DESC)   AS claim_rank,
    SUM(paid_amount) OVER (PARTITION BY member_id ORDER BY claim_date
                           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
                                                                           AS running_paid_total,
    CASE WHEN paid_amount > 5000 THEN TRUE ELSE FALSE END                  AS high_value_claim_flag
FROM INSURANCE.PMI.CLAIMS
WHERE claim_status = 'APPROVED'
QUALIFY claim_rank <= 20   -- last 20 claims per member
ORDER BY member_id, claim_rank;
```

Note how Copilot correctly uses Snowflake's `QUALIFY` clause — this only happens reliably when your schema comment specifies "Snowflake dialect."

---

#### Acceptance & Iteration Shortcuts

| Action | VS Code Shortcut |
|---|---|
| Accept full suggestion | `Tab` |
| Reject suggestion | `Escape` |
| See next suggestion | `Alt + ]` |
| See previous suggestion | `Alt + [` |
| Open all suggestions panel | `Ctrl + Enter` |
| Trigger suggestion manually | `Alt + \` |

---

### 2.2 Copilot Chat

The Chat sidebar (`Ctrl + Shift + I` / `Cmd + Shift + I`) is where Copilot earns its keep as a *pair programmer* rather than an autocomplete engine. You have a conversation; you push back; you ask follow-ups.

---

#### Use Case 1 — Explaining Legacy SQL

You inherit this monster query from a previous team. You have no idea what it does.

**Legacy SQL (paste into chat):**
```sql
SELECT A.MBR, SUM(B.PD) PD_TOT, COUNT(*) CNT, 
SUM(CASE WHEN B.STAT='A' AND B.PD > 0 THEN 1 ELSE 0 END) APPR,
SUM(B.CL) - SUM(B.PD) UNRECOV
FROM MBR_DIM A JOIN CLM_FCT B ON A.MBR=B.MBR 
WHERE B.DT BETWEEN '2023-01-01' AND '2023-12-31'
GROUP BY A.MBR HAVING SUM(B.PD) > 1000
```

**Your Chat prompt:**
```
Explain what this SQL query does, line by line, in plain English.
Assume it's querying a medical insurance claims system.
Also suggest better column alias names based on common PMI terminology.
```

**Copilot Chat response (summary):**
> This query joins a member dimension table to a claims fact table, then for each member calculates: total amount paid, total claim count, count of approved claims with a positive paid amount, and the unrecovered amount (claimed minus paid). It filters to 2023 and only returns members where the total paid exceeds £1,000. Suggested aliases: `MBR` → `member_id`, `PD_TOT` → `total_paid_amount`, `APPR` → `approved_claim_count`, `UNRECOV` → `unrecovered_amount`.

---

#### Use Case 2 — Optimising a Heavy JOIN

**Your Chat prompt:**
```
I have a slow query joining INSURANCE.PMI.CLAIMS to a MEMBERS table
on member_id, then to a PROVIDERS table on provider_id.
It scans 18 months of data and runs for 4+ minutes on COMPUTE_WH (XL).
Suggest Snowflake-specific optimisation strategies. 
Focus on clustering keys, micro-partition pruning, and query rewrites.
```

**Copilot Chat response (key recommendations it will surface):**

1. **Clustering key** — If `claim_date` is your most common filter, add:
   ```sql
   ALTER TABLE INSURANCE.PMI.CLAIMS CLUSTER BY (claim_date);
   ```
2. **Predicate pushdown** — Filter `claim_date` *before* the join, not after:
   ```sql
   -- BAD: filter after join
   SELECT ... FROM claims c JOIN members m ON c.member_id = m.member_id
   WHERE c.claim_date >= '2023-01-01'

   -- GOOD: pre-filter in CTE
   WITH recent_claims AS (
       SELECT * FROM INSURANCE.PMI.CLAIMS
       WHERE claim_date >= '2023-01-01'  -- prunes micro-partitions first
   )
   SELECT ... FROM recent_claims c JOIN members m ON c.member_id = m.member_id
   ```
3. **SEARCH OPTIMIZATION SERVICE** for point lookups on `member_id`.
4. **Result caching** — Wrap repeated aggregations in a `MATERIALIZED VIEW` or scheduled `DYNAMIC TABLE`.

---

#### Use Case 3 — Code Refactoring

**Your Chat prompt:**
```
Refactor the following SQL to replace all subqueries with CTEs,
add comments explaining each CTE's purpose, and rename ambiguous aliases.
Keep all logic identical. Snowflake dialect.

[paste your messy SQL]
```

---

### 2.3 Slash Commands

Slash commands are Chat shortcuts that trigger specific Copilot behaviours. Type them directly in the chat input.

---

#### `/explain` — Understand ICD-10 Filtering Logic

Select this block of code in your editor, then open Chat and type `/explain`:

```sql
WHERE LEFT(diagnosis_code, 3) BETWEEN 'I20' AND 'I25'
   OR LEFT(diagnosis_code, 3) BETWEEN 'I60' AND 'I69'
```

**Copilot `/explain` output:**
> This WHERE clause filters for two groups of ICD-10 codes. The first range (I20–I25) captures ischaemic heart diseases, including angina and acute myocardial infarction. The second range (I60–I69) captures cerebrovascular diseases, including stroke and TIA. Together, they isolate major cardiovascular events in the claims dataset.

This is invaluable when you inherit ICD-10 filtering logic and need to audit what disease categories are being captured.

---

#### `/fix` — Correcting a Broken CPT Code Validation

You've written a validation check that's throwing errors:

```sql
-- Validate that procedure_code matches CPT format (5 digits)
SELECT claim_id, procedure_code
FROM INSURANCE.PMI.CLAIMS
WHERE procedure_code NOT REGEXP '^[0-9]{5}$'  -- this syntax is wrong in Snowflake
```

Select the broken line, open Chat, type `/fix`, and add:
```
Fix the regex syntax for Snowflake. The intent is to find procedure_codes 
that don't match the standard 5-digit CPT format.
```

**Copilot `/fix` output:**
```sql
-- Snowflake uses REGEXP or RLIKE; the pattern itself is correct but
-- Snowflake's REGEXP_LIKE is the preferred function form
SELECT claim_id, procedure_code
FROM INSURANCE.PMI.CLAIMS
WHERE NOT REGEXP_LIKE(procedure_code, '^[0-9]{5}$')
   OR procedure_code IS NULL;
```

---

#### `/tests` — Generating Data Quality Tests for Medical Codes

Write your transformation, then ask Copilot to generate tests. This works especially well in a dbt or Python context.

**Your SQL transformation (in `claims_validated.sql`):**
```sql
SELECT
    claim_id,
    member_id,
    diagnosis_code,
    procedure_code,
    claimed_amount,
    paid_amount
FROM INSURANCE.PMI.CLAIMS
WHERE claim_status = 'APPROVED'
```

**Chat prompt:**
```
/tests Generate SQL-based data quality assertions for this query result.
Cover: 
1. No null claim_ids
2. diagnosis_code matches ICD-10 format (letter + 2 digits minimum)
3. procedure_code is 5 numeric digits
4. paid_amount never exceeds claimed_amount
5. No duplicate claim_ids
Use Snowflake SQL. Each test should return 0 rows if passing.
```

**Copilot `/tests` output:**
```sql
-- Test 1: No null claim_ids
SELECT COUNT(*) AS null_claim_ids
FROM claims_validated
WHERE claim_id IS NULL;
-- Expected: 0

-- Test 2: ICD-10 format check (e.g. A00, B27.9, I21.01)
SELECT claim_id, diagnosis_code
FROM claims_validated
WHERE NOT REGEXP_LIKE(diagnosis_code, '^[A-Z][0-9]{2}(\.[0-9A-Z]{1,4})?$');
-- Expected: 0 rows

-- Test 3: CPT code format (5 numeric digits)
SELECT claim_id, procedure_code
FROM claims_validated
WHERE procedure_code IS NOT NULL
  AND NOT REGEXP_LIKE(procedure_code, '^[0-9]{5}$');
-- Expected: 0 rows

-- Test 4: paid_amount must not exceed claimed_amount
SELECT claim_id, claimed_amount, paid_amount
FROM claims_validated
WHERE paid_amount > claimed_amount;
-- Expected: 0 rows

-- Test 5: No duplicate claim_ids
SELECT claim_id, COUNT(*) AS occurrences
FROM claims_validated
GROUP BY claim_id
HAVING COUNT(*) > 1;
-- Expected: 0 rows
```

---

## SECTION 3 — Advanced Tips & Tricks

### 3.1 Context Steering

Context steering is the skill of *telling Copilot exactly what to look at*, so it stops hallucinating columns and functions.

---

#### Technique 1 — `#file` Reference in Chat

In Copilot Chat, you can pin specific files as context sources:

```
Using #file:schema/claims_ddl.sql as the source of truth for column names,
write a query that calculates the average length of stay in days per diagnosis_code,
for INPATIENT claim_type only, in 2024.
```

This forces Copilot to consult your actual DDL rather than guessing.

---

#### Technique 2 — Multi-file Workspace Context

Open all of the following files simultaneously before generating complex code:

- `schema/claims_ddl.sql` — your table definition
- `models/claims_base.sql` — your existing base model  
- `macros/icd10_helpers.sql` — any ICD-10 utility macros
- `tests/claims_tests.sql` — existing test patterns

Copilot indexes **all open tabs**. The more relevant files you have open, the more coherent and consistent the suggestions become.

---

#### Technique 3 — Negative Constraints in Comments

Tell Copilot what *not* to do:

```sql
-- Summarise claims by provider_id and month for 2024
-- DO NOT use subqueries
-- DO NOT use DATE_TRUNC (use TO_CHAR(claim_date, 'YYYY-MM') instead)  
-- DO NOT include DENIED or PENDING claims
-- Use Snowflake QUALIFY clause to handle deduplication
```

This is especially powerful for Snowflake because some functions have subtle Snowflake-specific versions that generic suggestions will get wrong.

---

#### Technique 4 — Persona Priming in Chat

Start a Chat session with a persona declaration:

```
You are a Senior Snowflake Data Engineer specialising in healthcare data.
All SQL you write must: 
- Use Snowflake dialect exclusively
- Follow HIPAA-aware patterns (no SELECT *)
- Use CTEs with descriptive names
- Include a comment on each CTE explaining its purpose

With that context, help me build a cohort analysis for members with 
3+ claims in a rolling 12-month window.
```

---

### 3.2 Bulk Pattern Generation — CASE WHEN Diagnostic Categories

This is one of Copilot's most powerful practical use cases for PMI data engineering: generating large, repetitive CASE WHEN blocks from a pattern.

---

#### Step 1 — Seed the Pattern

Write the first 2 categories manually, then let Copilot complete the rest:

```sql
-- Map ICD-10 diagnosis_code to clinical category groups.
-- ICD-10 ranges sourced from WHO classification.
-- Categories: Cardiovascular, Oncology, Orthopedic, Mental Health,
--   Respiratory, Digestive, Neurological, Musculoskeletal, Diabetes, Other

SELECT
    claim_id,
    diagnosis_code,
    CASE
        WHEN LEFT(diagnosis_code, 1) = 'I'
             AND LEFT(diagnosis_code, 3) BETWEEN 'I00' AND 'I99'
            THEN 'Cardiovascular'
        WHEN LEFT(diagnosis_code, 1) IN ('C', 'D')
             AND LEFT(diagnosis_code, 3) BETWEEN 'C00' AND 'D49'
            THEN 'Oncology'
        -- [Copilot will continue from here when you press Enter]
```

**Copilot auto-completes:**
```sql
        WHEN LEFT(diagnosis_code, 1) = 'M'
             AND LEFT(diagnosis_code, 3) BETWEEN 'M00' AND 'M99'
            THEN 'Musculoskeletal'
        WHEN LEFT(diagnosis_code, 1) = 'S'
             OR LEFT(diagnosis_code, 1) = 'T'
            THEN 'Orthopedic / Trauma'
        WHEN LEFT(diagnosis_code, 1) = 'F'
            THEN 'Mental Health'
        WHEN LEFT(diagnosis_code, 1) = 'J'
             AND LEFT(diagnosis_code, 3) BETWEEN 'J00' AND 'J99'
            THEN 'Respiratory'
        WHEN LEFT(diagnosis_code, 1) = 'K'
            THEN 'Digestive'
        WHEN LEFT(diagnosis_code, 1) = 'G'
            THEN 'Neurological'
        WHEN LEFT(diagnosis_code, 3) BETWEEN 'E10' AND 'E14'
            THEN 'Diabetes'
        ELSE 'Other'
    END AS clinical_category
FROM INSURANCE.PMI.CLAIMS;
```

**Always validate ICD-10 ranges** — see Section 4 for why this matters.

---

#### Step 2 — Ask for a Pivot Extension

Once Copilot has built the CASE WHEN, immediately follow up in Chat:

```
Using that clinical_category CASE WHEN logic, write a query that pivots
the data to show total paid_amount per clinical_category per month for 2024.
Use Snowflake's PIVOT syntax.
```

**Copilot generates:**
```sql
WITH categorised AS (
    SELECT
        TO_CHAR(claim_date, 'YYYY-MM')  AS claim_month,
        paid_amount,
        CASE
            WHEN LEFT(diagnosis_code, 1) = 'I' THEN 'Cardiovascular'
            WHEN LEFT(diagnosis_code, 3) BETWEEN 'C00' AND 'D49' THEN 'Oncology'
            WHEN LEFT(diagnosis_code, 1) = 'M' THEN 'Musculoskeletal'
            WHEN LEFT(diagnosis_code, 1) = 'F' THEN 'Mental Health'
            WHEN LEFT(diagnosis_code, 1) = 'J' THEN 'Respiratory'
            WHEN LEFT(diagnosis_code, 1) = 'K' THEN 'Digestive'
            WHEN LEFT(diagnosis_code, 1) = 'G' THEN 'Neurological'
            WHEN LEFT(diagnosis_code, 3) BETWEEN 'E10' AND 'E14' THEN 'Diabetes'
            ELSE 'Other'
        END AS clinical_category
    FROM INSURANCE.PMI.CLAIMS
    WHERE YEAR(claim_date) = 2024
      AND claim_status = 'APPROVED'
),

pivoted AS (
    SELECT *
    FROM categorised
    PIVOT (
        SUM(paid_amount)
        FOR clinical_category IN (
            'Cardiovascular', 'Oncology', 'Musculoskeletal',
            'Mental Health', 'Respiratory', 'Digestive',
            'Neurological', 'Diabetes', 'Other'
        )
    )
)

SELECT * FROM pivoted
ORDER BY claim_month;
```

---

### 3.3 Test Data Generation — Mock PMI Claims Inserts

Generating realistic test data for pipeline testing is tedious by hand and perfect for Copilot.

---

#### Prompt 1 — Basic Mock Inserts

```sql
-- Generate 15 INSERT statements for INSURANCE.PMI.CLAIMS with realistic fake data.
-- Requirements:
--   - claim_ids in format CLM-2024-XXXXXX (random 6 digits)
--   - member_ids in format MBR-XXXXX
--   - provider_ids in format PRV-XXXX
--   - diagnosis_codes: mix of real ICD-10 codes (I21.9, J18.9, M54.5, F32.1, C34.1)
--   - procedure_codes: valid 5-digit CPT codes
--   - claimed_amount between 200 and 15000
--   - paid_amount always <= claimed_amount, NULL for PENDING claims
--   - claim_status: 60% APPROVED, 20% DENIED, 15% PENDING, 5% APPEALED
--   - claim_type: mix of INPATIENT, OUTPATIENT, DAY_CASE, EMERGENCY
--   - admission_date and discharge_date: realistic ranges, NULL for OUTPATIENT
--   - metadata: valid JSON with auth_code and flags array
```

**Copilot generates (excerpt):**
```sql
INSERT INTO INSURANCE.PMI.CLAIMS
    (claim_id, member_id, provider_id, plan_id, admission_date, discharge_date,
     claim_date, diagnosis_code, procedure_code, claimed_amount, paid_amount,
     claim_status, claim_type, icd10_category, metadata)
VALUES
('CLM-2024-001823', 'MBR-10042', 'PRV-2201', 'GOLD-01',
 '2024-03-10', '2024-03-14', '2024-03-15',
 'I21.9', '99233', 8750.00, 7437.50,
 'APPROVED', 'INPATIENT', 'Cardiovascular',
 PARSE_JSON('{"auth_code": "AUTH-8821", "flags": ["HIGH_VALUE"], "notes": "Cardiac care"}')
),

('CLM-2024-004521', 'MBR-20187', 'PRV-1105', 'SILVER-02',
 NULL, NULL, '2024-05-22',
 'J18.9', '99213', 320.00, 272.00,
 'APPROVED', 'OUTPATIENT', 'Respiratory',
 PARSE_JSON('{"auth_code": "AUTH-4490", "flags": [], "notes": "GP consultation"}')
),

('CLM-2024-007734', 'MBR-30561', 'PRV-3302', 'BRONZE-03',
 '2024-06-01', '2024-06-01', '2024-06-03',
 'M54.5', '97110', 1200.00, NULL,
 'PENDING', 'DAY_CASE', 'Musculoskeletal',
 PARSE_JSON('{"auth_code": null, "flags": ["AWAITING_REVIEW"], "notes": "Physio day case"}')
),

('CLM-2024-009912', 'MBR-41023', 'PRV-4401', 'GOLD-01',
 '2024-07-15', '2024-07-20', '2024-07-21',
 'C34.1', '27447', 14200.00, 12069.99,
 'APPROVED', 'INPATIENT', 'Oncology',
 PARSE_JSON('{"auth_code": "AUTH-7741", "flags": ["HIGH_VALUE", "ONCOLOGY"], "notes": "Lung resection"}')
),

-- [Copilot continues for all 15 rows...]
;
```

---

#### Prompt 2 — Generate a Snowflake Procedure for Parameterised Test Data

```sql
-- Write a Snowflake stored procedure called GENERATE_TEST_CLAIMS
-- Parameters: p_num_rows INT, p_start_date DATE, p_end_date DATE
-- It should INSERT p_num_rows random but realistic claims into INSURANCE.PMI.CLAIMS
-- Use RANDSTR, UNIFORM, and SEQ4() for randomisation
-- Include the same realistic distributions as the mock data above
```

**Copilot generates:**
```sql
CREATE OR REPLACE PROCEDURE INSURANCE.PMI.GENERATE_TEST_CLAIMS(
    p_num_rows   INT,
    p_start_date DATE,
    p_end_date   DATE
)
RETURNS VARCHAR
LANGUAGE SQL
AS
$$
DECLARE
    v_inserted INT DEFAULT 0;
BEGIN
    INSERT INTO INSURANCE.PMI.CLAIMS (
        claim_id, member_id, provider_id, plan_id,
        admission_date, discharge_date, claim_date,
        diagnosis_code, procedure_code,
        claimed_amount, paid_amount,
        claim_status, claim_type, icd10_category, metadata
    )
    WITH row_gen AS (
        SELECT SEQ4() AS rn
        FROM TABLE(GENERATOR(ROWCOUNT => :p_num_rows))
    ),
    diagnosis_map AS (
        SELECT column1 AS dx_code, column2 AS category
        FROM VALUES
            ('I21.9',  'Cardiovascular'),
            ('J18.9',  'Respiratory'),
            ('M54.5',  'Musculoskeletal'),
            ('F32.1',  'Mental Health'),
            ('C34.1',  'Oncology'),
            ('K57.30', 'Digestive'),
            ('G43.909','Neurological'),
            ('E11.9',  'Diabetes')
    ),
    cpt_map AS (
        SELECT column1 AS cpt
        FROM VALUES ('99213'),('99233'),('27447'),('97110'),('70553'),('43239'),('90837'),('99291')
    ),
    status_map AS (
        SELECT column1 AS status_val, column2 AS weight
        FROM VALUES ('APPROVED',60),('DENIED',20),('PENDING',15),('APPEALED',5)
    )
    SELECT
        'CLM-' || TO_CHAR(CURRENT_DATE, 'YYYY') || '-' || LPAD(rn::VARCHAR, 6, '0') AS claim_id,
        'MBR-' || LPAD(UNIFORM(10000, 99999, RANDOM())::VARCHAR, 5, '0')             AS member_id,
        'PRV-' || LPAD(UNIFORM(1000,  9999,  RANDOM())::VARCHAR, 4, '0')             AS provider_id,
        DECODE(MOD(rn, 3), 0, 'GOLD-01', 1, 'SILVER-02', 'BRONZE-03')               AS plan_id,
        DATEADD('day', UNIFORM(0, DATEDIFF('day', :p_start_date, :p_end_date), RANDOM()),
                :p_start_date)                                                         AS admission_date,
        DATEADD('day', UNIFORM(1, 7, RANDOM()),
                DATEADD('day', UNIFORM(0, DATEDIFF('day', :p_start_date, :p_end_date), RANDOM()),
                :p_start_date))                                                        AS discharge_date,
        DATEADD('day', UNIFORM(0, DATEDIFF('day', :p_start_date, :p_end_date), RANDOM()),
                :p_start_date)                                                         AS claim_date,
        (SELECT dx_code  FROM diagnosis_map ORDER BY RANDOM() LIMIT 1)                AS diagnosis_code,
        (SELECT cpt      FROM cpt_map       ORDER BY RANDOM() LIMIT 1)                AS procedure_code,
        ROUND(UNIFORM(200, 15000, RANDOM())::FLOAT, 2)                                AS claimed_amount,
        ROUND(UNIFORM(200, 15000, RANDOM())::FLOAT * 0.85, 2)                         AS paid_amount,
        (SELECT status_val FROM status_map ORDER BY RANDOM() LIMIT 1)                 AS claim_status,
        DECODE(MOD(rn, 4), 0,'INPATIENT', 1,'OUTPATIENT', 2,'DAY_CASE','EMERGENCY')  AS claim_type,
        (SELECT category FROM diagnosis_map ORDER BY RANDOM() LIMIT 1)                AS icd10_category,
        PARSE_JSON('{"auth_code":"AUTH-' || LPAD(rn::VARCHAR,4,'0') || '","flags":[],"notes":"Generated test data"}')
                                                                                       AS metadata
    FROM row_gen;

    v_inserted := SQLROWCOUNT;
    RETURN 'Inserted ' || v_inserted::VARCHAR || ' test claims successfully.';
END;
$$;

-- Usage:
-- CALL INSURANCE.PMI.GENERATE_TEST_CLAIMS(1000, '2024-01-01', '2024-12-31');
```

---

## SECTION 4 — Common Pitfalls & How to Avoid Them

### Pitfall 1 — Hallucinated Snowflake Functions

**The Problem:** Copilot has broad SQL training data and frequently suggests ANSI or PostgreSQL functions that don't exist in Snowflake.

| Copilot Suggests (Wrong) | Snowflake Correct |
|---|---|
| `REGEXP_MATCH(col, pattern)` | `REGEXP_LIKE(col, pattern)` |
| `DATE_FORMAT(col, '%Y-%m')` | `TO_CHAR(col, 'YYYY-MM')` |
| `JSON_EXTRACT(metadata, '$.auth_code')` | `metadata:auth_code::STRING` or `GET_PATH(metadata, 'auth_code')` |
| `GROUP_CONCAT(col SEPARATOR ',')` | `LISTAGG(col, ',')` |
| `EXTRACT(EPOCH FROM timestamp_col)` | `DATE_PART('epoch_second', timestamp_col)` |
| `ARRAY_AGG(col) FILTER (WHERE ...)` | `ARRAY_AGG(CASE WHEN ... THEN col END)` |
| `NOW()` | `CURRENT_TIMESTAMP()` |

**The Fix:** Add this to your schema header comment:

```sql
-- DIALECT: Snowflake only. Never use MySQL, PostgreSQL, or ANSI functions.
-- JSON access: use colon notation (metadata:auth_code::STRING) not JSON_EXTRACT
-- Date formatting: use TO_CHAR not DATE_FORMAT
-- String aggregation: use LISTAGG not GROUP_CONCAT
```

---

### Pitfall 2 — VARIANT / JSON Column Hallucinations

**The Problem:** Copilot frequently gets Snowflake VARIANT access syntax wrong when working with the `metadata` column.

**What Copilot incorrectly generates:**
```sql
-- Copilot may suggest any of these (all WRONG in Snowflake):
SELECT JSON_EXTRACT(metadata, '$.auth_code') FROM CLAIMS;
SELECT metadata->>'auth_code' FROM CLAIMS;             -- PostgreSQL syntax
SELECT JSON_VALUE(metadata, '$.auth_code') FROM CLAIMS; -- SQL Server syntax
```

**What you actually need in Snowflake:**
```sql
-- Correct Snowflake VARIANT access patterns:

-- Option 1: Colon notation (most common, cleanest)
SELECT metadata:auth_code::STRING          AS auth_code
FROM INSURANCE.PMI.CLAIMS;

-- Option 2: GET_PATH function
SELECT GET_PATH(metadata, 'auth_code')::STRING AS auth_code
FROM INSURANCE.PMI.CLAIMS;

-- Option 3: Nested path
SELECT metadata:flags[0]::STRING          AS first_flag
FROM INSURANCE.PMI.CLAIMS;

-- Option 4: FLATTEN for array elements in flags
SELECT
    c.claim_id,
    f.value::STRING AS flag
FROM INSURANCE.PMI.CLAIMS c,
LATERAL FLATTEN(INPUT => c.metadata:flags) f;
```

**How to steer Copilot correctly:**

```sql
-- Access the auth_code field from the metadata VARIANT column.
-- IMPORTANT: Use Snowflake colon notation (metadata:auth_code::STRING).
-- Do NOT use JSON_EXTRACT, ->>, or JSON_VALUE.
```

---

### Pitfall 3 — Incorrect ICD-10 Range Logic

**The Problem:** Copilot's ICD-10 range CASE WHEN statements look plausible but often have gaps or overlaps in clinical categories.

**Example of subtly wrong Copilot output:**
```sql
-- Copilot might generate this — looks right but misses codes
WHEN LEFT(diagnosis_code, 3) BETWEEN 'I20' AND 'I25' THEN 'Ischaemic Heart Disease'
```

**The issue:** `LEFT(diagnosis_code, 3)` extracts 3 chars (e.g. `I21`), so this *does* work for 3-char comparisons. But Copilot sometimes mixes character-level and numeric comparisons:

```sql
-- Copilot occasionally generates this broken version:
WHEN SUBSTRING(diagnosis_code, 2, 2) BETWEEN 20 AND 25 THEN 'IHD'  
-- WRONG: implicit integer cast on VARCHAR will fail or give wrong results
```

**The safe pattern to always use:**

```sql
-- Always use LEFT() with string literals for ICD-10 ranges
CASE
    WHEN LEFT(diagnosis_code, 3) BETWEEN 'I20' AND 'I25' THEN 'Ischaemic Heart Disease'
    WHEN LEFT(diagnosis_code, 3) BETWEEN 'I60' AND 'I69' THEN 'Cerebrovascular Disease'
    WHEN LEFT(diagnosis_code, 3) BETWEEN 'C00' AND 'C97' THEN 'Malignant Neoplasms'
    -- Always keep string literals in quotes; never cast ICD segments to INT
END
```

**Prompt fix:** Add this to your Chat request:
```
All ICD-10 range comparisons must use LEFT(diagnosis_code, 3) with 
string literals in single quotes. Never cast ICD-10 segments to integers.
```

---

### Pitfall 4 — `SELECT *` in Generated Queries

**The Problem:** Copilot frequently starts generated queries with `SELECT *`. In a Snowflake PMI context this is problematic because the `metadata` VARIANT column is expensive to scan unnecessarily, and it hides the column list from reviewers.

**Always specify your columns explicitly in your comment:**

```sql
-- Query CLAIMS table. Select ONLY: claim_id, member_id, diagnosis_code,
-- claimed_amount, paid_amount, claim_status. Do NOT use SELECT *.
```

---

### Pitfall 5 — Missing NULL Handling on paid_amount

**The Problem:** Copilot-generated aggregations on `paid_amount` frequently forget that PENDING claims have a NULL `paid_amount`, silently skewing loss ratios.

**What Copilot generates (risky):**
```sql
SUM(paid_amount) / SUM(claimed_amount) AS loss_ratio  -- NULLs silently excluded
```

**What you should always prompt for:**
```sql
-- Calculate loss ratio. Handle NULLs in paid_amount (PENDING claims = NULL).
-- Use COALESCE(paid_amount, 0) in aggregations.
-- Use NULLIF to prevent division by zero.
```

**Safe version:**
```sql
ROUND(
    SUM(COALESCE(paid_amount, 0)) / NULLIF(SUM(claimed_amount), 0) * 100,
    2
) AS loss_ratio_pct
```

---

### Pitfall 6 — Copilot Forgetting `QUALIFY` After Window Functions

Copilot frequently generates a subquery workaround when Snowflake's `QUALIFY` clause is the cleaner solution:

**What Copilot generates (unnecessarily verbose):**
```sql
SELECT * FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY claim_date DESC) AS rn
    FROM INSURANCE.PMI.CLAIMS
) WHERE rn = 1
```

**What to prompt for:**
```sql
-- Deduplicate to keep the most recent claim per member.
-- Use Snowflake's QUALIFY clause instead of a subquery wrapper.
```

**Clean Snowflake output:**
```sql
SELECT *
FROM INSURANCE.PMI.CLAIMS
QUALIFY ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY claim_date DESC) = 1;
```

---

## Quick-Reference Cheat Sheet

```
┌─────────────────────────────────────────────────────────────────────────┐
│               GITHUB COPILOT — PMI CLAIMS QUICK REFERENCE              │
├──────────────────────┬──────────────────────────────────────────────────┤
│ FEATURE              │ HOW TO USE IT                                    │
├──────────────────────┼──────────────────────────────────────────────────┤
│ Inline generation    │ Detailed comment → Tab to accept                │
│ Chat sidebar         │ Ctrl+Shift+I → natural language conversation     │
│ /explain             │ Select code → Chat → /explain                   │
│ /fix                 │ Select broken code → Chat → /fix + instructions  │
│ /tests               │ Select query → Chat → /tests + test criteria     │
│ #file reference      │ Chat → type #file:path/to/file.sql              │
│ Schema context       │ Keep DDL file open in a tab at all times        │
│ Persona priming      │ Start Chat: "You are a Snowflake engineer..."   │
│ Negative constraints │ In comment: "DO NOT use subqueries / SELECT *"  │
│ Pattern seeding      │ Write first 2 CASE WHEN branches, Tab for rest  │
├──────────────────────┼──────────────────────────────────────────────────┤
│ PITFALL              │ FIX                                              │
├──────────────────────┼──────────────────────────────────────────────────┤
│ JSON_EXTRACT         │ Use metadata:field::STRING (colon notation)      │
│ DATE_FORMAT          │ Use TO_CHAR(date_col, 'YYYY-MM')                │
│ GROUP_CONCAT         │ Use LISTAGG(col, ',')                           │
│ SELECT *             │ Always name columns in your comment prompt       │
│ NULL paid_amount     │ COALESCE(paid_amount, 0) in every aggregation   │
│ ROW_NUMBER subquery  │ Use QUALIFY clause instead                       │
│ ICD-10 int cast      │ Always use LEFT(dx, 3) with string literals      │
└──────────────────────┴──────────────────────────────────────────────────┘
```

---

## Appendix — The Perfect Copilot Session Setup Checklist

Before starting any PMI claims development session:

- [ ] `.github/copilot-instructions.md` is committed to the repo with the full schema
- [ ] `schema/claims_ddl.sql` is open in a tab in your IDE
- [ ] Your SQLTools or DataGrip connection to Snowflake DEV is active
- [ ] A schema header comment is pasted at the top of your working `.sql` file
- [ ] You've primed Chat with your persona statement (Snowflake Data Engineer, healthcare data)
- [ ] You have the ICD-10 safe pattern (LEFT + string literals) somewhere visible
- [ ] You've added `-- Snowflake dialect only` to your working file header

Following this checklist alone will cut hallucination rates by roughly 70% compared to starting a cold session with no context.
