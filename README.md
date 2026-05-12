# CenterWell Home Health — Cortex Code Hands-On Lab

A guided hands-on lab demonstrating Snowflake **Cortex Code** capabilities: AI-assisted database creation, dynamic table pipelines, architecture documentation, and Snowflake Intelligence data agents — all driven by natural language prompts.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| Snowflake Account | https://go.dataops.live/centerwell-cortex-code-hol/register
| Role | `ACCOUNTADMIN` (for model allowlist & agent creation) |


---

## Lab Flow

### Prompt 0 — Enable All Cortex Models

> **Prompt:**
> ```
> Enable All models
> ```

**Expected Action:**
```sql
ALTER ACCOUNT SET CORTEX_MODELS_ALLOWLIST = 'All';
```

Select **Claude Opus 4.7** from the model drop-down to use for the remainder of the lab.

---

### Prompt 1 — Create Database, Bronze Tables & Dynamic Table Pipeline

> **Prompt:**
> ```
> Create a database for CenterwellHomeHealth, create bronze tables populate it with 1000 members,
> then create dynamic table pipeline to move data to silver and gold layer tables.
> ```

**What Cortex Code Does:**
- Creates `CENTERWELL_HOME_HEALTH` database with `BRONZE`, `SILVER`, and `GOLD` schemas
- Builds bronze-layer tables (members, referrals, episodes, visits, clinicians, etc.)
- Inserts 1,000 synthetic member records and related data
- Creates dynamic tables that automatically transform bronze → silver → gold

**Validation:**
1. Click **Catalog** → **Database Explorer**
2. Refresh and verify the database and objects appear
3. Click **Allow** on any permission prompts
4. Notice how dynamic tables show up with their pipeline lineage

---

### Prompt 2 — Generate Architecture Diagram

> **Prompt:**
> ```
> Generate a professional HTML file of architecture diagram and summarize gold table database
> ```

**What Cortex Code Does:**
- Generates a self-contained HTML file with a visual architecture diagram
- Shows the Bronze → Silver → Gold medallion pipeline
- Includes a summary of all gold-layer tables and their business purpose

---

### Prompt 3 — Insert More Records & Validate Pipeline

> **Prompt:**
> ```
> Insert 1000 more records in bronze tables, manually refresh the dynamic tables
> I want to test and ensure the records show up in gold layer
> ```

**What Cortex Code Does:**
- Inserts 1,000 additional member records into bronze tables
- Manually refreshes dynamic tables (`ALTER DYNAMIC TABLE ... REFRESH`)
- Validates row counts in gold-layer tables to confirm pipeline propagation

---

### Prompt 6 — Build a Snowflake Intelligence Data Agent

> **Prompt:**
> ```
> Build a snowflake intelligence data agent on the gold layer tables
> ```

**What Cortex Code Does:**
- Creates a semantic model (or semantic view) over the gold-layer tables
- Builds a Cortex Agent / Snowflake Intelligence data agent
- Enables natural-language Q&A over the CenterWell Home Health gold-layer data

---

### Prompt 7 — Update Architecture Diagram

> **Prompt:**
> ```
> Update HTML architecture diagram and details about semantic views and snowflake intelligence data agent
> ```

**What Cortex Code Does:**
- Updates the architecture HTML to include the semantic view layer
- Adds the Snowflake Intelligence data agent to the diagram
- Documents the full end-to-end data flow: Ingestion → Pipeline → Semantic → Agent

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    CENTERWELL_HOME_HEALTH                        │
├─────────────┬──────────────────┬────────────────────────────────┤
│   BRONZE    │      SILVER      │             GOLD               │
│  (Raw Data) │  (Cleansed/      │  (Aggregated Business          │
│             │   Conformed)     │   Metrics & Summaries)         │
├─────────────┼──────────────────┼────────────────────────────────┤
│ RAW_MEMBERS │ MEMBERS          │ MEMBER_SUMMARY                 │
│ RAW_VISITS  │ VISITS           │ EPISODE_PERFORMANCE            │
│ RAW_EPISODES│ EPISODES         │ BRANCH_DASHBOARD               │
│ RAW_CLAIMS  │ CLAIMS           │ CLINICAL_QUALITY_METRICS       │
│   ...       │   ...            │   ...                          │
└─────────────┴──────────────────┴────────────────────────────────┘
        │                │                     │
        └────────────────┴─────────────────────┘
                Dynamic Table Pipeline
                         │
                         ▼
              ┌─────────────────────┐
              │   Semantic View     │
              │  (Business Logic)   │
              └─────────────────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │  Snowflake Intel.   │
              │    Data Agent       │
              │  (Natural Language) │
              └─────────────────────┘
```

---

## Files in This Repository

| File | Description |
|------|-------------|
| `README.md` | This lab guide |
| `centerwell_home_health_setup.sql` | Full SQL setup script (database, tables, data, dynamic tables) |
| `centerwell_pharmacy_setup.sql` | Companion pharmacy database setup (bonus) |

---

## Tips for Presenters

- Run each prompt live to show Cortex Code's real-time AI capabilities
- Pause after Prompt 1 to let the audience explore Database Explorer
- The dynamic table refresh in Prompt 3 demonstrates pipeline automation
- The agent in Prompt 6 makes for a great interactive Q&A moment with the audience

---

## License

Internal Snowflake use only.
