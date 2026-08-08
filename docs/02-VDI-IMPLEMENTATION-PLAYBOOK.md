# VDI Implementation Playbook: Cost Attribution Architecture with Model Governance

**Target:** Deploy the Phase-2 Cost Attribution Architecture in your secure VDI with multi-model Copilot support

**Estimated timeline:** 
- Setup: 1 day (inject governance rules into VDI Copilot)
- Phase-1 execution: 2-3 days (tag-based attribution, foundation)
- Phase-2 execution: 1-2 weeks (correlation-based attribution, logging strategy)
- Phase-3 validation: 3-5 days (Board presentation, finalization)

---

# SECTION 1: PRE-DEPLOYMENT CHECKLIST

## 1.1 Files to Carry Into VDI

✓ **Phase-2 Handoff Kit** → `Phase2HandoffKit_2.md`
  - The original VDI prompt (Section 1)
  - Phase-1 scaffold with entities/taxonomies (Section 2)
  - Finance merge points (Section 3)
  - Board acceptance criteria (Section 4)

✓ **Model-Resilient Architecture** → `01-MODEL-RESILIENT-ARCHITECTURE.md`
  - Model capability matrix
  - Validation checkpoints
  - Hallucination detectors
  - Attestation ledger

✓ **VDI Copilot Configuration** → Create in VDI:
  - Model selector config (which model for which task)
  - Governance pre-prompt (to inject before every contribution)
  - Validation checkpoint runner (script or checklist)

✓ **Real VDI Inputs:**
  - Cost-center / cost-center-pool / FCO model (Finance)
  - Apptio-generated CUR report (Finance)
  - Application registry / CMDB (Engineering)
  - RDS instance list with current tags (Engineering)

## 1.2 Model Assignment Strategy

```yaml
PHASE 1 (Tag-Based Foundation):
  Task: Tag all infrastructure resources with application/cost_center
  Lead Model: Opus
  Models: Opus + Sonnet (validate)
  Duration: 1-2 days
  Deliverables: 
    - Tagging schema (governance doc)
    - SCP policy (enforce mandatory tags)
    - Tag audit report (current vs. required)

PHASE 2A (Application Context Logging):
  Task: Design PostgreSQL logging + application_name strategy
  Lead Model: Opus
  Models: Opus + Sonnet (documentation)
  Duration: 2-3 days
  Deliverables:
    - PostgreSQL configuration (.conf)
    - API code examples (Python/Node/Java)
    - RDS setup guide
    - Cost comparison: audit logs vs. application context

PHASE 2B (Correlation Tables):
  Task: Design allocation correlation mappings
  Lead Model: Sonnet (qualified contributor)
  Models: Sonnet (design) + GPT-5.5 (examples) + Opus (validate)
  Duration: 2-3 days
  Deliverables:
    - Mapping table schema
    - Query examples (Athena SQL)
    - Population strategy

PHASE 3 (Board-Ready Package):
  Task: Assemble final architecture document + presentation
  Lead Model: Opus
  Models: Opus (structure) + Sonnet (content) + GPT-5.6 (polish)
  Duration: 2-3 days
  Deliverables:
    - Complete data model (Conceptual/Logical/Physical)
    - Taxonomy + ontology
    - Canonical facts + reconciliation
    - Board scorecard (PASS/PARTIAL/FAIL)
    - Remediation plan
```

---

# SECTION 2: VDI COPILOT CONFIGURATION

## 2.1 Model Selector Configuration

Put this in your VDI environment (e.g., as `copilot-model-routing.yaml`):

```yaml
model_routing_config:
  version: "1.0"
  default_fallback_order: [opus, sonnet, gpt-5.5, gpt-5.6]
  
  task_routing:
    # Phase 1: Tagging & Governance
    - task_pattern: "tagging_schema|scp_policy|governance"
      model_preference: [opus, sonnet]
      reason: "Structural decisions require strongest reasoning"
      
    # Phase 2A: Database Logging Strategy
    - task_pattern: "postgresql_config|application_context|logging_strategy"
      model_preference: [opus, sonnet]
      reason: "System design requires careful thinking about tradeoffs"
      
    # Phase 2B: Data Model Design
    - task_pattern: "entity_design|relationship_mapping|ontology"
      model_preference: [opus, sonnet]
      reason: "Load-bearing architecture decisions"
      
    - task_pattern: "sql_implementation|ddl|create_table"
      model_preference: [sonnet, opus, gpt-5.5]
      reason: "SQL can be validated; fallback to GPT-5.5 for examples"
      
    # Phase 2C: Taxonomy Extension
    - task_pattern: "add_taxonomy_node|extend_capabilities"
      model_preference: [sonnet, gpt-5.5, opus]
      reason: "Safe bounded task; GPT-5.5 acceptable if Sonnet unavailable"
      
    - task_pattern: "documentation|examples|polish"
      model_preference: [gpt-5.6, sonnet, opus]
      reason: "Examples and docs are lowest-risk contributions"
      
    # Forbidden patterns
    - task_pattern: "modify_finance|change_canonical_facts|restructure_entities"
      model_preference: [opus_only]
      reason: "Load-bearing changes. Opus only."
  
  validation_mode: "all_contributions"  # Every output validates before committing
  attestation_required: true
  rollback_enabled: true
```

## 2.2 Governance Pre-Prompt Setup

**In your VDI Copilot, configure this as a system instruction that injects before every user message:**

```
[SYSTEM INSTRUCTION - Injected on every request]

You are working on: Enterprise Cost & Consumption Architecture
Document version: [CURRENT_VERSION_NUMBER]
Detected model: [AUTOMATICALLY_DETECTED]

Before responding:
1. Load your authorization level from the Model Capability Matrix
   (Check the document "01-MODEL-RESILIENT-ARCHITECTURE.md", Section 1.1)

2. Verify your task is in your authorized scope
   (Check Contribution Boundary Matrix, Section 1.5)

3. If your task is FORBIDDEN for your model:
   → Reject it politely
   → Explain which authorization level is required
   → Suggest an alternative

4. Before committing any contribution:
   → Run 7 validation checkpoints (Section 1.3)
   → Produce an attestation ledger entry (Section 1.6)
   → Report which checkpoints passed/failed

5. If you detect a hallucination pattern (Section 1.4):
   → STOP immediately
   → DO NOT commit the hallucinated content
   → Report what you detected and why
   → Suggest rollback to prior version
   → Recommend a follow-up task for Opus/Sonnet

[END SYSTEM INSTRUCTION]
```

---

# SECTION 3: EXECUTION PHASES

## PHASE 1: Foundation (Tag-Based Cost Attribution)

**Goal:** Get Finance a baseline cost report mapped to applications using only CUR + tags
**Duration:** 1-2 days
**Output:** $0 investment, 70% accuracy

### Phase 1a: Design Tagging Schema

**Prompt for Opus:**
```
You are designing a mandatory tagging schema for AWS resources.

Context:
- Finance team will use these tags to attribute costs
- Tags will be activated as cost allocation tags in AWS Billing
- Tags will appear in CUR as resourceTags/* columns
- We have ~15 applications and ~50 RDS instances
- Current state: Tags are inconsistent, sometimes duplicated

Design:
1. Create a required tags specification (key, value format, validation)
2. Design tag-value vocabulary for each key (YAML or CSV)
3. Create enforcement mechanism (SCP policy that denies non-compliant resources)
4. Estimate current tag coverage (% of resources correctly tagged)

Inputs available in this environment:
- CUR report (check what tags are actually present)
- Application registry (check which apps exist)
- Finance cost center model (map tag values to cost centers)

Deliverable format:
- Section 1: Tag schema (YAML)
- Section 2: SCP policy (JSON)
- Section 3: Tag audit script (SQL against CUR)
```

**Expected output:** 
- Tagging policy document
- SCP to enforce it
- Query to audit current coverage

**Validation by Sonnet:**
```
Review the Opus output:
1. Are all required tags covered? (application, cost_center, environment, team, etc.)
2. Does the SCP correctly enforce required tags on resource creation?
3. Will the tag keys match Finance's chart of accounts?

Provide feedback and suggest refinements.
```

### Phase 1b: Activate Tags in AWS Billing

**Manual step (not for Copilot):**
1. In AWS Billing console → Cost Allocation Tags
2. Activate each tag key: `application`, `cost_center`, `environment`, etc.
3. Wait 24 hours for tags to appear in CUR

**Copilot generates the runbook:**
```
Prompt for Sonnet:
"Create a step-by-step runbook for Finance to activate cost allocation tags in AWS Billing.
Include screenshots, timing expectations, and validation (how to verify tags appeared in CUR)."
```

### Phase 1c: Cost Report from CUR

**Prompt for GPT-5.5:**
```
Write SQL to query the Apptio CUR report and produce this cost report:

Input: Raw CUR in S3 (or Athena table)
Output: Cost report with columns:
  - application_name (from resourceTags/application)
  - cost_center (from resourceTags/cost_center)
  - service (from line_item_product_code)
  - region (from product_location)
  - total_cost (sum of line_item_unblended_cost)
  - resource_count (distinct resources)

Group by: application, cost_center, service, region
Order by: total_cost DESC

Conditions:
- Exclude untagged resources (resourceTags/application IS NULL)
- Include only production (resourceTags/environment = 'prod')
- Period: last month

Provide the SQL query and an example output.
```

**Expected output:** SQL query + sample results

### Phase 1d: Validation & Board Readiness

**Checklist for Opus:**
- [ ] All applications are tagged (confirm against registry)
- [ ] All cost centers are valid (cross-ref Finance chart of accounts)
- [ ] Untagged resource % is < 5% (or identified as acceptable exceptions)
- [ ] Finance can run the CUR query themselves
- [ ] Cost totals reconcile with invoices

**Recommendation:** Ready for Finance team to run queries against live CUR

---

## PHASE 2A: Application Context Logging (Low-Cost Insights)

**Goal:** Enable per-API cost visibility without expensive audit logs
**Duration:** 2-3 days
**Cost:** ~$7.6k/month vs. $375k/month for full RDS audit logging
**Output:** 85% accuracy cost attribution

### Phase 2A1: PostgreSQL Logging Configuration

**Prompt for Opus:**
```
Design a PostgreSQL CSV logging configuration for RDS that captures:
- Which API made the query
- How long the query took
- What user ran it (if multi-tenant)

Requirements:
- Low overhead (< 5% performance impact)
- Logs to RDS native log system (not CloudWatch)
- Can be exported to S3 automatically
- Can be queried with Athena

Configure:
1. postgresql.conf settings (log_statement, log_duration, log_line_prefix)
2. Log format that's machine-readable
3. Archival strategy (how long to keep, when to ship to S3)
4. Cost estimate (S3 storage vs. RDS audit logs)

Assume:
- 50 billion SQL queries/day
- 15 APIs querying the database
- RDS-prod-01 instance (db.t3.large)

Deliverable:
- postgresql.conf excerpt (ready to apply)
- RDS modification command
- S3 archival policy
- Cost comparison table
```

**Expected output:**
- Complete postgresql.conf settings
- Step-by-step RDS modification guide
- Cost model

### Phase 2A2: API Code Examples

**Prompt for Sonnet:**
```
Provide code examples in three languages showing how to set PostgreSQL 
application_name and session variables when connecting to the database.

This tags every query with:
- application_name (which API)
- app_user_id (which user, if applicable)
- request_id (for request correlation)

Languages: Python (psycopg2), Node.js (pg), Java (JDBC)

For each example:
1. Connection pool setup
2. Per-request context setting
3. Show in a realistic API handler (Flask/Express/Spring)
4. Include error handling

Goal: Show that 3 lines of code enable full cost attribution.
```

**Expected output:**
- 3 working code examples
- Deployment guide for each

### Phase 2A3: Cost Correlation

**Prompt for Opus:**
```
Design a daily/hourly cost allocation process that correlates:
1. RDS cost from CUR (hourly granularity)
2. Query activity logs from RDS (application_name per query)
3. Allocation result: Cost per API per hour

Process:
- Input A: CUR data for RDS-prod-01 (1 line per hour = $0.288/hour)
- Input B: RDS CSV logs exported to S3 (app_name, query_count, total_duration_ms)
- Output: Per-API cost allocation

Allocation logic:
  For each hour:
    Total query duration = SUM(duration_ms across all queries)
    For each API:
      API_cost = Hourly_RDS_cost × (API_duration_ms / Total_duration_ms)

Constraints:
- Handle APIs with zero queries (no division by zero)
- Handle spikes (when one API dominates, others still get fair share)
- Preserve precision (use DECIMAL, not float)

Deliverable:
- SQL pseudocode for the allocation
- Example with real numbers
- Performance considerations (querying 300TB of logs)
```

**Expected output:**
- SQL allocation algorithm
- Cost model confirmation

---

## PHASE 2B: Data Model Design (Structured Attribution)

**Goal:** Design the canonical cost/allocation tables
**Duration:** 2-3 days
**Deliverable:** Logical + Physical Data Model ready for implementation

### Phase 2B1: Conceptual Model

**Prompt for Opus:**
```
Using Section 2 of the Phase-2 Handoff Kit (Phase-1 scaffold),
extend the entities and relationships to support:

1. Application-level cost attribution
2. PostgreSQL query-level observability
3. Cost allocation to cost centers via applications
4. Support for multi-tenant and multi-app RDS instances

Add to the Phase-1 scaffold:
- Any new entities needed (e.g., API_NAME, QUERY_EXECUTION, ALLOCATION_ENGINE_RUN)
- Any new relationships
- Updated canonical facts (ensure Cost, Usage, Allocation, Reconciliation)

Do NOT restructure existing entities from Phase-1.
Extend only.

Deliverable:
- Updated entities list (from Section 2 scaffold)
- Mermaid ER diagram
- Updated canonical facts
```

**Expected output:**
- Extended entity model
- ER diagram (Mermaid)

### Phase 2B2: Logical Model (3NF)

**Prompt for Sonnet:**
```
Take the conceptual model from Phase 2B1 and design the logical layer.

For each entity, produce:
- Entity name
- Attributes with datatype intent (BIGINT, VARCHAR, TIMESTAMP, DECIMAL)
- Primary key (surrogate + business key)
- Foreign keys with verb phrases
- Nullability constraints
- Effective dating (if entity changes over time)

Ensure:
- 3NF (no transitive dependencies)
- Every FK points to a real entity
- Bridge entities for M:N relationships
- Reserved members (-1 NOT_APPLICABLE, -2 UNRESOLVED, etc.)

Focus on:
- COST_SOURCE (line items from CUR)
- ALLOCATION_RULE (how to split shared resources)
- ALLOCATION_RESULT (the atomic allocation fact)
- DIM_APPLICATION (rolled-up view for Finance)
- DIM_COST_CENTER (Finance dimension)
- FCT_COST (cost fact table)
- FCT_ALLOCATION (allocation fact table)

Deliverable:
- Entity attribute tables (Markdown format)
- 3NF compliance statement
```

**Expected output:**
- Full logical model specification

### Phase 2B3: Physical Model

**Prompt for Opus:**
```
Transform the logical model into a physical data model for [PLATFORM].

Platform options: PostgreSQL 14+, Snowflake, Redshift

Assumptions:
- CUR data: 300TB annually (25TB/month)
- Query patterns: Mostly aggregations by app, cost_center, time
- Concurrency: 10-20 concurrent dashboard queries
- Retention: 3 years (rolling)

For each table:
1. DDL (CREATE TABLE with exact data types)
2. Distribution/Sort keys (for Snowflake/Redshift)
3. Indexes (for PostgreSQL)
4. Partitioning strategy (if applicable)
5. Compression (if applicable)

Constraints:
- Cost control (partition by date to avoid full scans)
- Query performance (sort keys for common groupings)
- Accuracy (DECIMAL for currency, not FLOAT)

Special attention to:
- COST_SOURCE: 25TB/month = 1B line items. How to partition?
- ALLOCATION_RESULT: Dense fact table. How many rows after allocation?
- DIM_APPLICATION: Slowly changing dimension. SCD Type 2?

Deliverable:
- Complete DDL (ready to run)
- Partitioning/distribution strategy
- Index recommendations
- Estimated table sizes
```

**Expected output:**
- Production-ready DDL
- Physical design document

---

## PHASE 3: Board-Ready Architecture

**Goal:** Assemble everything into the Phase-2 deliverable
**Duration:** 2-3 days
**Output:** Board approval + implementation roadmap

### Phase 3a: Consolidate Deliverables

**Prompt for Opus:**
```
Consolidate all Phase 1 and Phase 2 outputs into a single Board-Ready package.

Structure:
1. Executive Summary (1 page)
   - Problem statement
   - Solution approach
   - Timeline + cost
   - Risk/mitigation

2. Taxonomy Model
   - Governed vocabularies (resource_type, application, cost_center, etc.)
   - MECE validation per level

3. Ontology
   - Entity definitions
   - Relationship statements
   - Business rules

4. Conceptual Data Model
   - Subject areas
   - Mermaid ER diagram

5. Logical Data Model
   - Entity specs (3NF)

6. Physical Data Model
   - Target platform DDL
   - Sizing + performance

7. Canonical Facts Catalog
   - Cost, Usage, Budget, Forecast, Allocation, Telemetry, Reconciliation
   - Each: grain, measures, source, presentation table

8. Implementation Roadmap
   - Phase 1 (Tagging): 1-2 weeks
   - Phase 2A (Logging): 2-3 weeks
   - Phase 2B (Data Model): 3-4 weeks
   - Phase 3 (Deployment): 2-3 weeks

9. Board Scorecard
   - Acceptance criteria from Phase-2 Handoff Kit (Section 4)
   - PASS/PARTIAL/FAIL for each
   - Remediation plan for PARTIAL/FAIL items

10. Assumptions + Open Decisions
```

**Expected output:**
- Comprehensive architecture document (50-80 pages)

### Phase 3b: Finance Integration

**Prompt for Sonnet:**
```
Document how the new architecture integrates with:
1. Finance cost center model (map our DIM_COST_CENTER to their chart of accounts)
2. Apptio (how cost data flows from our system to Apptio)
3. Budget/Forecast process (how our allocation feeds planning)
4. Chargeback logic (which team pays for which cost)

Deliverable:
- Integration diagram (data flows)
- Chargeback policy document
- Finance user guide (how to query costs)
```

**Expected output:**
- Finance integration docs

---

# SECTION 4: TESTING & VALIDATION

## 4.1 Mini Test Cycle (Before Board)

**For each phase, run a small validation:**

```
PHASE 1 TEST:
├─ Pick 5 random RDS instances
├─ Check: Are they tagged correctly?
├─ Query CUR: Do those tags appear in cost data?
├─ Reconcile: Sum of instance costs = Finance invoice for that instance? 
└─ Result: PASS = proceed to Phase 2

PHASE 2A TEST:
├─ Enable PostgreSQL logging on one test RDS instance
├─ Run 1 hour of production traffic
├─ Export logs to S3
├─ Query with Athena: Do all API names appear correctly?
├─ Cost check: What did logging actually cost?
└─ Result: PASS if logging cost < $100/month per instance

PHASE 2B TEST:
├─ Load one month of real CUR data into the data model
├─ Run allocation for one day
├─ Reconciliation check: Sum(allocated costs) = Sum(CUR costs)?
├─ Accuracy check: Do individual app costs align with expectations?
└─ Result: PASS if reconciliation delta < 0.1%

PHASE 3 TEST:
├─ Board scorecard: How many criteria PASS?
├─ Remediation plan: What needs fixing before full deployment?
└─ Result: PASS if Board comfort level > 80%
```

## 4.2 Rollback Procedure

If a validation fails:

1. **Identify the version that failed** (check Attestation Ledger)
2. **Understand why** (review failed checkpoint)
3. **Roll back** to prior passing version
4. **Create a follow-up task** for the appropriate model to fix it
5. **Document in Rollback Manifest** (Section 3 of governance document)

---

# SECTION 5: DEPLOYMENT CHECKLIST

Before going live:

- [ ] Finance has validated cost center mapping
- [ ] SCP policies are in place and tested
- [ ] All RDS instances are tagged (> 95% coverage)
- [ ] PostgreSQL logging enabled on all databases
- [ ] RDS logs are exporting to S3 automatically
- [ ] Cost allocation SQL queries are documented + tested
- [ ] Athena queries run successfully on real data
- [ ] Data model is populated and reconciliation delta < 0.1%
- [ ] Dashboard/reports are built (connect to Apptio)
- [ ] Runbooks for maintenance/troubleshooting are written
- [ ] Finance team trained on query/reporting
- [ ] On-call rotation defined (who fixes cost reconciliation issues?)
- [ ] Monthly reconciliation process documented
- [ ] Board presentation complete + approved

---

**Ready to start Phase 1?**

Carry these three files into your VDI:
1. Phase2HandoffKit_2.md (original)
2. 01-MODEL-RESILIENT-ARCHITECTURE.md (governance)
3. 02-VDI-IMPLEMENTATION-PLAYBOOK.md (this file, your execution plan)

Give Opus the first task: **"Design the tagging schema" (Phase 1a)**

The governance layer will automatically activate, validate, and attest to the work. Track everything in the Attestation Ledger, and you'll have a Board-ready package in 3-4 weeks.
