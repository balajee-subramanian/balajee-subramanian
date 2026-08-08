# Quick Reference Card: Model Governance & Validation
**Print this and keep it in your VDI. Use for rapid decision-making.**

---

## MODEL CAPABILITY MATRIX (One-Liner Cheat Sheet)

| Model | Level | Can Do | Cannot Do |
|-------|-------|--------|-----------|
| **Opus** | Full Authority | Everything. Structural decisions. | *(none)* |
| **Sonnet** | Qualified | Extend taxonomies, add attributes, implement SQL | Restructure entities, remove relationships, modify finance |
| **GPT-5.5** | Bounded | Add leaf taxonomy nodes, code examples, documentation | Anything with entities, relationships, or finance |
| **GPT-5.6** | Bounded | Add examples, polish docs, formatting | Any structural change |

---

## VALIDATION CHECKPOINTS SUMMARY (7 Quick Checks)

Before any model commits output, run these in order:

1. **Ontology Integrity** ✓
   - All relationships = 1:1, 1:M, or M:N only?
   - No invented cardinalities like 0.5:∞?

2. **Taxonomy MECE** ✓
   - At each level: mutually exclusive? (No overlap)
   - At each level: collectively exhaustive? (Everything fits somewhere)

3. **SQL Syntax** ✓
   - All DDL parses in PostgreSQL/Snowflake?
   - All data types valid? (BIGINT, VARCHAR, DECIMAL, not MONEY)
   - All PKs/FKs defined?

4. **Cross-Reference Auditor** ✓
   - All FKs point to real entities in Section 2?
   - No circular dependencies?
   - Every entity has an `_id` or `_code` column?

5. **Finance Guardrail** ✓
   - Did NOT touch Section 3 (finance merge points)?
   - Did NOT add/remove COST_CENTER, FCO_DIMENSION, GL_ACCOUNT?

6. **No Hallucinated Entities** ✓
   - Every entity in Section 2 or approved open decision?
   - No invented tables?

7. **Version Continuity** ✓
   - All prior version blocks preserved?
   - New version block added with metadata?
   - No rewrites to prior versions?

---

## HALLUCINATION RED FLAGS (Stop & Report)

| Pattern | What It Means | Action |
|---------|--------------|--------|
| **Invented Entity** | "QUERY_COST_DRIVER: per unique query" | ⛔ STOP. Not in Section 2. Reject. Roll back. |
| **Bad Cardinality** | "relationship cardinality 2:3" | ⛔ STOP. Only 1:1, 1:M, M:N allowed. Reject. |
| **Circular Ref** | APP → COST → APP | ⛔ STOP. Infinite loop. Reject. |
| **Modified Finance** | Changed COST_CENTER columns | ⛔ STOP. Finance is immutable. Rollback. |
| **Overlapping Taxonomy** | Nodes with unclear boundaries | ⛔ STOP. Breaks MECE. Reject. |
| **Finance Outside FIN-1..6** | Cost center names in entity docs | ⛔ STOP. Leaked finance data. Rollback. |

**If ANY red flag appears → DO NOT COMMIT → Report to Opus/Sonnet**

---

## CONTRIBUTION BOUNDARY QUICK LOOKUP

**Find your model. Is your task allowed?**

### Opus (Full Authority)
- ✓ Create/remove entities
- ✓ Define relationships
- ✓ Restructure any section
- ✓ Approve/merge versions
- ✓ Resolve open decisions
- ✓ Integrate finance data
- ✗ *(nothing forbidden)*

### Sonnet (Qualified)
- ✓ Add entity attributes
- ✓ Extend taxonomies (add nodes under existing parents)
- ✓ Implement SQL
- ✓ Write business rules
- ✓ Document decisions
- ✗ Remove relationships
- ✗ Restructure entities
- ✗ Invent new entity types
- ✗ Modify finance sections

### GPT-5.5 (Bounded)
- ✓ Add leaf taxonomy nodes (lowest level only)
- ✓ Provide code examples
- ✓ Write explanatory text
- ✓ Populate lookup tables
- ✗ Modify entity structure
- ✗ Add relationships
- ✗ Touch finance
- ✗ Create new entity types

### GPT-5.6 (Bounded)
- ✓ Add examples to taxonomies
- ✓ Expand definitions
- ✓ Improve formatting
- ✓ Add diagrams
- ✗ Any structural change
- ✗ Add new rows to tables
- ✗ Modify existing content

---

## ATTESTATION LEDGER (What to Record)

Every version must record:

```
version_id: [model-version]
model: [Opus / Sonnet / GPT-5.5 / GPT-5.6]
task: [Specific bounded task]
checkpoints_passed: [7/7 or list failures]
confidence: [HIGH / MEDIUM / LOW]
attestation: "I attest that this contribution..."
```

**Red flag:** If checkpoints_passed ≠ 7/7, DO NOT MERGE. Rollback required.

---

## COST ATTRIBUTION AT A GLANCE

**What you're building:**

```
CUR (Hourly Cost Data)
  ├─ By RDS instance
  ├─ Tagged with: application, cost_center, team, env
  └─ Hourly granularity
  
  ↓
  
PostgreSQL Query Logs
  ├─ application_name (which API?)
  ├─ app_user_id (which user?)
  ├─ request_id (for tracing)
  ├─ duration_ms (how long?)
  └─ Query logs (local disk, cheap)
  
  ↓
  
Allocation Engine
  ├─ Input: RDS hourly cost + per-API query duration
  ├─ Algorithm: Cost × (API_duration / Total_duration)
  ├─ Output: Cost per API per hour
  └─ Validate: Sum(allocated) = Sum(CUR) ✓
  
  ↓
  
Finance Reports
  ├─ Cost per Application
  ├─ Cost per Cost Center
  ├─ Cost per API
  └─ Apptio integration
```

**Cost comparison:**
- Full RDS audit logs: $375k/month ❌
- PostgreSQL CSV + application context: $7.6k/month ✓ (98% savings)

---

## WORKFLOW: WHEN YOU GET A TASK

1. **Model: Identify yourself**
   ```
   Am I Opus? Sonnet? GPT-5.5? GPT-5.6?
   ```

2. **Check Authorization**
   ```
   My task is: [TASK_NAME]
   My level allows: [YES / NO]
   If NO → Reject task, suggest correct model
   If YES → Proceed
   ```

3. **Read Boundaries**
   ```
   I am authorized to: [LIST]
   I am forbidden from: [LIST]
   My task = [AUTHORIZED or FORBIDDEN]
   ```

4. **Execute**
   ```
   Run the task per instructions
   ```

5. **Self-Validate (7 Checkpoints)**
   ```
   ✓ Checkpoint 1: Ontology Integrity
   ✓ Checkpoint 2: Taxonomy MECE
   ✓ Checkpoint 3: SQL Syntax
   ✓ Checkpoint 4: Cross-Reference
   ✓ Checkpoint 5: Finance Guardrail
   ✓ Checkpoint 6: No Hallucinations
   ✓ Checkpoint 7: Version Continuity
   
   If any fail → STOP. Do not commit. Report.
   If all pass → Proceed to attestation.
   ```

6. **Attest**
   ```
   Record: version_id, model, task, checkpoints, confidence
   Sign off: "I attest that..."
   ```

7. **Commit**
   ```
   Append to document (never rewrite prior versions)
   Submit for next phase approval
   ```

---

## PHASE TIMELINE CHEAT SHEET

| Phase | Duration | Key Deliverable | Lead Model |
|-------|----------|-----------------|------------|
| **Phase 1** | 1-2 days | Tagging schema + SCP policy | Opus |
| **Phase 2A** | 2-3 days | PostgreSQL logging config + API examples | Opus + Sonnet |
| **Phase 2B** | 2-3 days | Data model (Conceptual/Logical/Physical) | Opus + Sonnet |
| **Phase 3** | 2-3 days | Board-ready package + scorecard | Opus + Sonnet |
| **Total** | **3-4 weeks** | **Complete architecture** | **Multi-model team** |

---

## IF SOMETHING GOES WRONG

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| Model exceeds scope (e.g., GPT-5.5 tries to restructure entities) | Boundary violation | Reject. Route to Sonnet/Opus. Mark task as REQUIRES_HIGHER_LEVEL. |
| Model hallucinates new entity | Hallucination detected | Stop. Report hallucination pattern (Section 1.4). Rollback to prior version. |
| Validation checkpoint fails | Failed validation | Stop. Do not commit. List failed checkpoints. Recommend follow-up task. |
| Document structure broken (circular refs, etc.) | Logical error in output | Rollback. Mark version as INVALID in Rollback Manifest. Opus to fix. |
| Reconciliation delta > 1% | Cost allocation inaccuracy | Investigate cost source. Rerun allocation. Check allocation rules. Document variance. |
| Finance rejects cost allocation | Data quality issue | Audit raw CUR data. Check tagging coverage. Validate source numbers. |

---

## QUICK DECISION TREE: CAN I DO THIS?

```
START: You have a task

1. What's your model?
   → Opus → All tasks allowed (go to 5)
   → Sonnet → Go to 2
   → GPT-5.5 → Go to 3
   → GPT-5.6 → Go to 4

2. SONNET: Is your task in this list?
   [Add attributes | Extend taxonomies | Implement SQL | Write business rules | Document]
   → YES → Go to 5
   → NO → REJECT (ask Opus)

3. GPT-5.5: Is your task in this list?
   [Add leaf taxonomy nodes | Code examples | Documentation]
   → YES → Go to 5
   → NO → REJECT (ask Sonnet)

4. GPT-5.6: Is your task in this list?
   [Add examples | Improve formatting | Add diagrams]
   → YES → Go to 5
   → NO → REJECT (ask Sonnet)

5. EXECUTE: Do the task

6. VALIDATE: Run 7 checkpoints
   → All pass? → Go to 7
   → Any fail? → STOP & REPORT

7. ATTEST: Record version metadata

8. COMMIT: Append to document (never rewrite)

9. DONE: Wait for next task or approval

END
```

---

## KEY DOCUMENTS REFERENCE

| File | Purpose | Use When |
|------|---------|----------|
| **Phase2HandoffKit_2.md** | Original architecture scaffold | You need structure/reference/canonical facts |
| **01-MODEL-RESILIENT-ARCHITECTURE.md** | Governance rules + validation | You're running a contribution or validating output |
| **02-VDI-IMPLEMENTATION-PLAYBOOK.md** | Phase-by-phase execution | You need to plan work or assign tasks |
| **03-QUICK-REFERENCE-CARD.md** | This file — quick lookups | You need instant answers (use this!) |

---

**PRINT THIS CARD. Laminate it. Keep it on your monitor in the VDI.**

When a model contributes → Point to this card → Follow the checklist → Validate → Approve.

No hallucinations. No scope creep. No broken documents. Clean architecture.
