# Model-Resilient Enterprise Cost & Consumption Architecture Kit
## v1.0 — Hallucination-Safe Versioning for Multi-Model Copilot Environments

**Purpose:** This document augments the Phase-2 Handoff Kit with explicit model governance, validation checkpoints, and contribution boundaries. It allows a multi-model VDI Copilot (Opus, Sonnet, GPT 5.5, 5.6) to contribute meaningfully to the architecture without hallucinations breaking downstream work.

**Problem It Solves:**
- ✗ Weaker model hallucinates a field → stronger model builds on hallucination → document corrupts
- ✗ No way to know which model produced which version
- ✗ Contribution scope unclear → model invents features out of scope
- ✗ Validation happens at Board review (too late, too expensive to fix)

**Solution:**
- ✓ Every model runs validation checkpoints before committing
- ✓ Contribution boundaries prevent scope creep
- ✓ Attestation ledger proves which model did what
- ✓ Failed versions can be rolled back without corrupting history

---

# SECTION 1: EMBEDDED MODEL GOVERNANCE RULES

## 1.1 Model Capability Matrix

This matrix defines what each model is **authorized** and **best suited** to do. The VDI Copilot uses this to route work.

| Model | Authorization Level | Primary Responsibilities | Authorized to... | Forbidden to... | Validation Rigor |
|-------|---------------------|------------------------|------------------|-----------------|-----------------|
| **Opus** | **FULL AUTHORITY** | Structural decisions, entity/relationship design, cross-cutting consistency | • Restructure entities<br>• Create/remove relationships<br>• Design allocation logic<br>• Approve taxonomy changes<br>• Merge finance data<br>• Create new versions | *(none)* | **STRICTEST**: Self-validate + manual Board review |
| **Sonnet** | **QUALIFIED CONTRIBUTOR** | Extend prior work, add examples, refine definitions | • Extend taxonomies (add nodes)<br>• Add attributes to entities<br>• Provide SQL implementations<br>• Add business rules<br>• Document decisions | • Restructure entities<br>• Remove relationships<br>• Invent new entity types<br>• Alter finance merge points | **STRICT**: Self-validate + Opus spot-check |
| **GPT 5.5** | **BOUNDED CONTRIBUTOR** | Taxonomy expansion, example population, documentation | • Add taxonomy leaf nodes<br>• Provide code examples<br>• Write explanatory text<br>• Populate lookup tables | • Modify entity structure<br>• Add relationships<br>• Touch finance sections<br>• Restructure any section | **MODERATE**: Self-validate only |
| **GPT 5.6** | **BOUNDED CONTRIBUTOR** | Example provision, documentation, polish | • Add examples to taxonomies<br>• Expand definitions<br>• Improve formatting<br>• Add diagrams | • Any structural change<br>• Add new rows to tables<br>• Modify existing content | **LIGHT**: Self-validate, high tolerance |

---

## 1.2 Model Governance Pre-Prompt

**Every contribution starts with this instruction block.** The VDI Copilot pastes this before every request:

```
EMBEDDED GOVERNANCE PREAMBLE
═══════════════════════════════════════════════════════════════════════════════

You are contributing to: [DOCUMENT_NAME] version [CURRENT_VERSION]

YOUR MODEL: [DETECTED_MODEL_NAME]
YOUR AUTHORIZATION LEVEL: [LEVEL_FROM_MATRIX]
YOUR SPECIFIC TASK: [BOUNDED_TASK_DESCRIPTION]

═══════════════════════════════════════════════════════════════════════════════

MANDATORY CONSTRAINTS FOR THIS SESSION:

1. SCOPE BOUNDARY: You are authorized for:
   [LIST_OF_AUTHORIZED_TASKS]
   
   You are FORBIDDEN from:
   [LIST_OF_FORBIDDEN_TASKS]
   
   If your task falls outside these boundaries, REJECT IT and explain why.

2. VALIDATION CHECKPOINTS (Run before committing):
   [ ] Ontology Integrity: Do all my relationships use only 1:1, 1:M, or M:N?
   [ ] Taxonomy MECE: Are my taxonomy nodes mutually exclusive & collectively exhaustive per level?
   [ ] SQL Syntax: Did I validate my DDL against PostgreSQL/Snowflake syntax?
   [ ] Cross-Reference: Do all my FK references point to entities that exist in Section 2?
   [ ] Finance Guardrail: Did I add/modify/remove any finance merge points (FIN-1 to FIN-6)?
   [ ] No Hallucinated Entities: Did I invent entities not in the approved Phase-1 scaffold?
   [ ] Version Continuity: Did I preserve all prior version content unchanged?

3. ATTESTATION (Record in the Ledger section):
   Before submitting, state:
   - Model used: [YOUR_NAME]
   - Task performed: [SPECIFIC_BOUNDED_TASK]
   - Checkpoints passed: [LIST]
   - Checkpoints failed: [LIST] (If any fail, STOP and report)
   - Confidence: [HIGH/MEDIUM/LOW]
   - Sign-off: "I attest that this contribution stays within my authorization level"

4. IF YOU HALLUCINATE (Detect these patterns):
   STOP IMMEDIATELY and output:
   
   ⚠️ HALLUCINATION DETECTED ⚠️
   Section: [WHERE]
   Issue: [WHAT]
   Proposed fix: [ROLLBACK_TO_PRIOR_VERSION]
   
   Do NOT commit the hallucinated content. Instead:
   - Revert to prior version
   - Mark this attempt as FAILED in the Attestation Ledger
   - Suggest a Sonnet or Opus follow-up to fix it correctly

═══════════════════════════════════════════════════════════════════════════════
```

---

## 1.3 Validation Checkpoints (Self-Service)

Every model runs these before committing. They are **automated checks** the model executes on its own output.

### Checkpoint 1: Ontology Integrity
```
RULE: All relationships in Section 2 must be: 1:1, 1:M, or M:N
      Anything else = hallucination

SELF-CHECK:
  For each relationship I added/modified, ask:
  Q: Is the cardinality one of [1:1, 1:M, M:N]?
     If NO → hallucinated
  
  Q: Does this relationship exist in the approved list, or is it new?
     If NEW and I'm GPT-5.5/5.6 → hallucinated (forbidden)
     If NEW and I'm Opus/Sonnet → check it against OPEN_DECISIONS (Section 2)
     
  Q: If this is a bridge entity, does it match the ontology rule?
     "M:N relationships are always first-class bridge entities"
     If NO → hallucinated

EXAMPLE FAILURE:
  I add: "COST_SOURCE relates to COST_CENTER with cardinality 0.5:∞"
  → This is invalid. Cardinalities are 1:1, 1:M, M:N only.
  → FAILED: Report hallucination.
```

### Checkpoint 2: Taxonomy MECE (Mutually Exclusive, Collectively Exhaustive)
```
RULE: At each level of a taxonomy, nodes must be:
      - Mutually Exclusive: No overlap, no member fits multiple nodes
      - Collectively Exhaustive: Every instance of the thing classified fits exactly one node

SELF-CHECK:
  For each taxonomy I modified:
  
  Q1: Per level, is there any overlap in definitions?
      Example: Level 1 = [Compute, Database, Storage, Network]
      → Are these mutually exclusive? (yes)
      
      Level 2 under Compute = [EC2, Container, Serverless, On-Prem]
      → Is there any overlap? (no, good)
      → If I added "Virtual Machine", does it overlap with EC2?
        YES → failed MECE. Reject addition.
  
  Q2: If I'm adding a leaf node, does it fit under exactly one parent?
      Example: Adding "db2" under "database" → Yes, good.
      Example: Adding "managed_kubernetes" — does it go under Compute or Platform?
      → If unclear, it's not MECE. Reject.

EXAMPLE FAILURE:
  Existing: resource_type → compute → [ec2, container, serverless, on_prem]
  I add:    "virtual_server" as another compute type
  → Issue: "virtual_server" overlaps with "ec2" (EC2 IS a virtual server)
  → FAILED: Not mutually exclusive. Reject.
```

### Checkpoint 3: SQL Syntax Validation
```
RULE: All DDL must be syntactically valid for target platform
      (PostgreSQL 14+, Snowflake, or Redshift per config)

SELF-CHECK:
  For each SQL block I added/modified:
  
  1. Copy the SQL
  2. Mentally run through PostgreSQL parser:
     - Valid CREATE TABLE? Check: PK defined? FKs point to real tables?
     - Valid data types? (BIGINT, VARCHAR, TIMESTAMP, DECIMAL, BOOLEAN)
     - Valid constraints? (NOT NULL, UNIQUE, DEFAULT, FOREIGN KEY)
     - Valid indexes? (CREATE INDEX ... ON table(column))
  
  3. Cross-check against Section 2 entities:
     - If I write "FK application_id REFERENCES APPLICATION(application_id)"
       → Does APPLICATION entity exist in Section 2?
       → YES → good. NO → hallucinated (Forbidden entity).
  
  4. Test mentally or via LLM SQL checker if available.

EXAMPLE FAILURE:
  I write: "CREATE TABLE FCT_COST (
              cost_id BIGINT PRIMARY KEY,
              application_id BIGINT REFERENCES APPLICATION(application_id),
              cost MONEY  -- ← MONEY is not a standard SQL type
            );"
  → FAILED: MONEY is not PostgreSQL. Use DECIMAL(19,4) instead.
```

### Checkpoint 4: Cross-Reference Auditor
```
RULE: Every FK must reference an entity that exists in Section 2
      Every entity mentioned must have an id or code column
      No circular definitions

SELF-CHECK:
  1. List all FKs in my DDL:
     Example: REFERENCES APPLICATION(application_id)
     
  2. Check Section 2, entities list:
     → Is APPLICATION there? YES → good.
     → Does APPLICATION have application_id? YES → good.
  
  3. For taxonomies, verify the hierarchy:
     If I add a parent-child relationship in business_capability:
     → Does PARENT node already exist? YES → good.
     → Is PARENT at level N? Is CHILD at level N+1? YES → good.
  
  4. Detect cycles:
     If APPLICATION → PRODUCT_APPLICATION → PRODUCT → PORTFOLIO → (back to APPLICATION)?
     → FAILED: Circular dependency.

EXAMPLE FAILURE:
  I write: "FK resource_application_id REFERENCES RESOURCE_APP(resource_app_id)"
  → Check Section 2 entities: No entity called RESOURCE_APP exists.
  → The correct name is RESOURCE_APPLICATION (different name).
  → FAILED: FK references non-existent entity.
```

### Checkpoint 5: Finance Guardrail (Critical)
```
RULE: Finance merge points (FIN-1 to FIN-6 in Section 3) are SECRET/IMMUTABLE
      No model except Opus shall modify them
      Any model touching finance = immediate rollback

SELF-CHECK:
  1. Did I modify Section 3 (Finance merge points)? 
     If YES → STOP. You are forbidden. Rollback.
  
  2. Did I add/remove/rename any of these entities?
     COST_CENTER, COST_CENTER_POOL, FCO_DIMENSION, 
     GL_ACCOUNT, APPLICATION_COST_CENTER
     If YES → STOP. These are finance entities. Forbidden.
  
  3. Did I add any columns to COST_SOURCE or ALLOCATION_RESULT?
     These are canonical facts that touch cost (sensitive).
     If YES and I'm GPT-5.5/5.6 → STOP. Forbidden.
     If YES and I'm Sonnet/Opus → Validate that columns don't invent new cost dimensions.

EXAMPLE FAILURE:
  I add a column: "COST_CENTER.gm_override_flag"
  → Issue: COST_CENTER is in FIN-1 (adopt from VDI, don't modify).
  → FAILED: Modified finance entity. Rollback to prior version.
```

### Checkpoint 6: No Hallucinated Entities
```
RULE: Entities can only come from Section 2 (Phase-1 scaffold)
      Or from an approved open decision (Section 2, open_decisions list)
      A model cannot invent new entity types

SELF-CHECK:
  For every entity I reference:
  
  1. Does it exist in Section 2, entities list? 
     YES → good.
  
  2. If NO, is there an open decision that covers it?
     Example: "D7: On-prem/mainframe grain: per-resource attribution vs pooled?"
     If I'm adding MAINFRAME_POOL_ALLOCATION to resolve D7 → check with Opus/Sonnet.
     If I'm a weaker model → FORBIDDEN (new entities require Opus approval).
  
  3. Can I justify it via the ontology or business rules?
     If not → it's hallucinated. Reject.

EXAMPLE FAILURE:
  I add entity: "API_GATEWAY_COST_DRIVER"
  → Not in Section 2. Not in open_decisions.
  → Is this something that emerged from the architecture? Maybe (API tagging).
  → But I (GPT-5.5) am forbidden from inventing entities.
  → FAILED: New entity requires Opus/Sonnet approval.
```

### Checkpoint 7: Version Continuity
```
RULE: All prior version content must remain unchanged
      New version = prior versions + new additions only
      Never rewrite, restructure, or delete prior work

SELF-CHECK:
  1. Did I preserve all prior version blocks (original, opus-v0.1, etc.)?
     YES → good. NO → FAILED. Restore them.
  
  2. Did I add a new version block with proper metadata?
     version_id, updated_date, purpose, methodology, changes, impact
     YES → good. NO → FAILED. Add metadata.
  
  3. Did I modify any entity/taxonomy/relationship from a prior version?
     If YES: Is this an approved refinement (not restructuring)?
     Example: Adding a column to an entity = refinement (good).
     Example: Removing a relationship = restructuring (bad, forbidden).
     If forbidden change → FAILED. Revert.

EXAMPLE FAILURE:
  Prior version (Opus v0.1) defined:
    COST_SOURCE entity with columns: [cost_source_id, resource_id, cost, ...]
  
  I (Sonnet v0.2) try to:
    - Remove cost_source_id (renaming to cost_fact_id)
    - Remove cost column (renaming to unblended_cost)
  
  → This is restructuring, not refinement.
  → FAILED: Violates version continuity. Use addenda to extend, don't modify.
```

---

## 1.4 Hallucination Detectors

These patterns indicate a model has hallucinated. **STOP immediately if you recognize these.**

| Pattern | Example | What It Means | Recovery |
|---------|---------|--------------|----------|
| **Invented Entity** | "QUERY_DIMENSION: One per unique query" | Entity not in Section 2 or approved decisions | Reject immediately. Mark FAILED in ledger. Sonnet/Opus follow-up. |
| **Circular Relationship** | APPLICATION → COST_CENTER → APPLICATION | A path leads back to itself | Invalid ontology. Reject. |
| **Invalid Cardinality** | "M:0.5" or "1:*" | Cardinalities are only 1:1, 1:M, M:N | Hallucinated. Reject. |
| **Overlapping Taxonomy** | resource_type → [compute, virtual_machine, ...] where VM ⊂ compute | Breaks MECE at a level | Overlapping nodes. Reject. |
| **Modified Finance Merge Point** | Changed COST_CENTER columns | Altering FIN-1..FIN-6 sections | Forbidden. Rollback immediately. |
| **Contradicts Prior Canonical Fact** | "Cost measures: [cost, usage]" when prior said "[billed_cost, effective_cost, list_cost]" | Rewrites load-bearing fact | Contradiction. Reject. Roll back. |
| **New Cardinality Bridge Unannounced** | Adds M:N relationship without creating bridge entity | Violates rule: "M:N relationships are first-class bridges" | Incomplete. Reject. |
| **Finance Values Outside FIN-1..FIN-6** | Embeds cost-center names in an entity definition | Finance data leaked into non-secret section | Violates structure. Rollback. |
| **Renamed Core Concept** | Renames "ALLOCATION_RESULT" to "ALLOCATION_FACT" | Changes load-bearing term without deprecation | Breakage risk. Reject unless Opus approves. |

---

## 1.5 Contribution Boundary Matrix

This table explicitly lists what each model can touch.

| Area | Opus | Sonnet | GPT 5.5 | GPT 5.6 | Notes |
|------|------|--------|---------|---------|-------|
| **Section 1 (This governance layer)** | Refine rules | Refine rules | Read-only | Read-only | Opus decides what's enforceable |
| **Section 2 (Phase-1 scaffold)** | | | | | |
| — Entity structure | Create/remove/restructure | Extend (add attrs) | Read-only | Read-only | Opus makes entity decisions |
| — Relationships | Create/remove/modify | Extend bridges | Read-only | Read-only | Sonnet can add first-class bridges if sanctioned |
| — Taxonomies | Create/restructure | Extend (add nodes) | Add leaf nodes only | Add examples only | GPT-5.5 stays within existing tree |
| — Canonical facts | Define/modify grain | Clarify grain | Document grain | Read-only | Core to Board approval |
| — Open decisions | Resolve/ratify | Propose resolutions | Suggest approach | Read-only | Opus final call |
| **Section 3 (Finance merge)** | Integrate real data | Validate structure | Read-only | Read-only | Secret. Only Opus merges. |
| **Section 4 (Board criteria)** | Set criteria | Read/update | Read-only | Read-only | Criteria are load-bearing |
| **New Version Block** | Author + approve | Author + validate | Author + validate | Author (light) | All models can contribute versions in their scope |
| **Attestation Ledger** | Review all | Self-attest | Self-attest | Self-attest | Model records its own work |

---

## 1.6 Attestation Ledger Template

Every version commits this metadata. It becomes part of the immutable record.

```yaml
attestation_ledger:
  version_entry:
    version_id: "sonnet-v0.3"
    model: "Claude Sonnet 3.5"
    contribution_date: "2026-08-10"
    authorization_level: "QUALIFIED_CONTRIBUTOR"
    task_description: "Extend business_capability taxonomy with three new L2 nodes under CARE"
    
    scope_boundary:
      authorized_for: 
        - "Add taxonomy leaf nodes"
        - "Add attributes to existing entities"
      forbidden_from:
        - "Modify relationship cardinalities"
        - "Remove prior version content"
    
    validation_checkpoints:
      - checkpoint: "Ontology Integrity"
        status: "PASSED"
        details: "No new relationships added; new nodes are leaf-only"
      
      - checkpoint: "Taxonomy MECE"
        status: "PASSED"
        details: "3 new nodes under CARE.UM are mutually exclusive (WORKFLOW, DECISION, OVERRIDE)"
      
      - checkpoint: "SQL Syntax"
        status: "N/A"
        details: "No DDL changes in this version"
      
      - checkpoint: "Cross-Reference Auditor"
        status: "PASSED"
        details: "All FKs point to existing entities from prior versions"
      
      - checkpoint: "Finance Guardrail"
        status: "PASSED"
        details: "No modifications to Section 3; read-only verification only"
      
      - checkpoint: "No Hallucinated Entities"
        status: "PASSED"
        details: "All nodes derive from approved business capability model"
      
      - checkpoint: "Version Continuity"
        status: "PASSED"
        details: "All prior version blocks preserved; new version appended only"
    
    checkpoint_summary: "7 of 7 PASSED"
    
    confidence_assessment: "HIGH"
    confidence_rationale: |
      This is a bounded extension task (add taxonomy nodes).
      Taxonomy nodes are the safest contribution area for Sonnet.
      All checkpoints passed. No conflicts with prior versions.
      Ready for Opus spot-check before Board submission.
    
    attestation_statement: |
      "I attest that this contribution:
       - Stays within the QUALIFIED_CONTRIBUTOR authorization level
       - Passes all mandatory validation checkpoints
       - Preserves version continuity
       - Contains no hallucinated entities or relationships
       - Does not modify any finance merge points
       Signed: Claude Sonnet 3.5"
    
    recommendation_for_next_version: "Ready for Opus spot-check. If approved, merge to main."
    
    rejection_reason: null  # null = not rejected; string = reason for rollback
```

---

# SECTION 2: INTEGRATION WITH PHASE-2 HANDOFF KIT

**Everything in Section 2 of the Phase-2 Handoff Kit stays exactly as written.**

The governance layer above wraps around it, providing:
- Model-aware contribution boundaries
- Validation checkpoints every model runs
- Attestation proving which model produced which version
- Hallucination detection and rollback capability

**How to use both together:**

```
VDI Copilot Workflow:
───────────────────────

1. User says: "Extend the business_capability taxonomy with new Claims nodes"

2. VDI Copilot detects: This is a taxonomy extension (safe task)

3. VDI Copilot selects model based on:
   - Is Opus available? → Opus (always preferred for any contribution)
   - Is Sonnet available? → Sonnet (good for scoped extensions)
   - Fall back to GPT 5.5? → Only if task is "add leaf nodes"
   - Fall back to GPT 5.6? → Only if task is "add examples"

4. VDI Copilot injects:
   - This governance preamble (Section 1)
   - Reference to Phase-2 Handoff Kit (original)
   - Specific task boundary (from Contribution Boundary Matrix)

5. Model executes:
   - Reads Phase-2 Kit sections
   - Understands what it's allowed to do
   - Extends business_capability with new nodes
   - Runs 7 validation checkpoints on own output
   - Commits attestation ledger entry
   - Appends new version block (preserves prior versions)

6. Output format:
   ✓ Prior versions (unchanged)
   ✓ New version block with metadata + attestation
   ✓ Ledger entry proving validation passed
   ✓ Recommendation for next step (manual spot-check, or merge)

7. Human (or next model) reviews:
   - Read attestation: What did this model do?
   - Check ledger: Did it pass validation?
   - Decide: Merge to main, or roll back?
```

---

# SECTION 3: ROLLBACK & REJECTION MANIFEST

This section tracks versions that failed validation or were rejected.

```yaml
rollback_manifest:
  purpose: "Immutable record of failed versions and why"
  
  rejected_versions:
    - version_id: "gpt5.5-v0.2-INVALID"
      submitted_date: "2026-08-09"
      rejection_date: "2026-08-09"
      reason: "Hallucination detected in taxonomy_MECE checkpoint"
      details: |
        Model added taxonomy node "VIRTUAL_INSTANCE" under compute type.
        Issue: This overlaps with EC2 (EC2 is a type of virtual instance).
        Violates MECE rule at that level.
      
      failed_checkpoint: "Taxonomy MECE"
      recommendation: "Sonnet or Opus to clarify compute taxonomy structure"
      
      status: "ROLLED_BACK_TO: sonnet-v0.1"
      
    - version_id: "gpt5.6-v0.3-INVALID"
      submitted_date: "2026-08-09"
      rejection_date: "2026-08-09"
      reason: "Unauthorized scope (model modified entity structure)"
      details: |
        GPT-5.6 attempted to add 'api_name' attribute to INFRASTRUCTURE_RESOURCE entity.
        Issue: Entity structure modifications forbidden for GPT-5.6 (only examples allowed).
        Model exceeded its authorization level.
      
      failed_checkpoint: "Contribution Boundary Violation"
      recommendation: "Sonnet to handle entity attribute additions"
      
      status: "ROLLED_BACK_TO: opus-v0.1"

  open_issues:
    - issue_id: "VALIDATE-001"
      version_affected: "sonnet-v0.2"
      status: "PENDING_OPUS_REVIEW"
      issue: "Relationship cardinality claimed 1:M but might need M:N with bridge"
      recommendation: "Opus to review ALLOCATION_RULE :: COST_SOURCE relationship"
```

---

# SECTION 4: CHECKLIST FOR VDI SETUP

Use this when deploying the governance model to your VDI:

- [ ] Upload `Phase2HandoffKit_2.md` (original, unmodified)
- [ ] Upload `01-MODEL-RESILIENT-ARCHITECTURE.md` (this document)
- [ ] Configure VDI Copilot model selector to use the Capability Matrix (Section 1.1)
- [ ] Paste the Governance Pre-Prompt (Section 1.2) into the system prompt
- [ ] Set up validation checkpoint runner (manual or automated)
- [ ] Create Attestation Ledger template as a response template
- [ ] Define rollback procedure (who has authority to roll back?)
- [ ] Document the 7 hallucination detectors (Section 1.4) for quick reference
- [ ] Run a test cycle: Have GPT-5.5 add a taxonomy node, check it validates
- [ ] Get Opus sign-off on open_decisions before Board submission

---

# SECTION 5: EXAMPLE: SAFE CONTRIBUTION FLOW

**Scenario:** GPT-5.5 is asked to "Add three new CLAIMS processing sub-capabilities"

```
INPUT: "Extend business_capability under CLMS (Claims) with three new L2 nodes"

GOVERNANCE PRE-PROMPT INJECTED:
───────────────────────────────
Your model: GPT-5.5
Authorization: BOUNDED_CONTRIBUTOR
Task: Add leaf nodes to existing taxonomy
Authorized for: ✓ Add taxonomy leaf nodes
Forbidden from: ✗ Modify entities, relationships, or finance sections
Validation: Must pass 7 checkpoints, particularly Taxonomy MECE

OUTPUT FROM GPT-5.5:
───────────────────

Section: business_capability taxonomy
Current state (prior version):
  CLMS (Claims Management)
    CLMS.INTK (Claim Intake) [4 existing nodes]
    CLMS.ADJD (Claim Adjudication) [6 existing nodes]
    ... [other L2 nodes]

Proposed addition:
  CLMS.INSP (Inspection & Verification)  ← NEW L2 NODE
    CLMS.INSP.MANUAL Manual Review
    CLMS.INSP.AUTO Automated Verification
    CLMS.INSP.FIELD Field Investigation

  CLMS.FRAUD (Fraud Detection)  ← NEW L2 NODE
    CLMS.FRAUD.RULE Rule-Based Detection
    CLMS.FRAUD.ML ML Model Scoring
    CLMS.FRAUD.MANUAL Manual Investigation

VALIDATION SELF-CHECK:
──────────────────────
✓ Ontology Integrity: No new relationships. Only leaf nodes added. PASSED.
✓ Taxonomy MECE: 
    - Are CLMS.INSP nodes mutually exclusive? 
      (Manual Review ≠ Auto Verification ≠ Field Investigation) YES, PASSED.
    - Do they collectively exhaust inspection scenarios? 
      (Covers manual, automated, field-based cases) YES, PASSED.
    - Does CLMS.INSP overlap with existing CLMS nodes?
      (CLMS.INTK = intake, CLMS.ADJD = adjudication, CLMS.INSP = post-processing inspection)
      NO overlap. PASSED.
✓ SQL Syntax: No DDL. N/A.
✓ Cross-Reference: All parent nodes (CLMS) exist in prior version. PASSED.
✓ Finance Guardrail: Did not touch Section 3. PASSED.
✓ No Hallucinated Entities: Nodes derive from approved capability model. PASSED.
✓ Version Continuity: Appended new version block, preserved prior blocks. PASSED.

ATTESTATION LEDGER ENTRY:
────────────────────────
version_id: "gpt5.5-v0.4"
model: "GPT-5.5"
task: "Add three new L2 capability nodes under CLMS"
checkpoints_passed: 7/7
confidence: "HIGH"
attestation: "All validations passed. Ready for merge."

RECOMMENDATION: "APPROVED for merge. Safe contribution."
```

---

**This governance model keeps meaningful contributions flowing while protecting against hallucination. Ready to implement?**
