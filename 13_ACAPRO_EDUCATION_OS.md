# AcaPro Education OS  
**Document ID:** 13_EDUCATION_OS  
**Version:** V1.1  
**Standard:** 2026 Skill / Agent Platform  
**Status:** Constitutional Specification  
**Applies To:** All learner-facing pathways, warehouses, tracks, mastery gates, and value credentials within the AcaPro AI platform  
**Effective Date:** 14 August 2026 (Melbourne Time)

---

## 1. Purpose of This Document

This document defines the **AcaPro Education Operating System**
and its first pathway product, **VCE Express**.

Its purpose is to:

- Establish the Education OS as the learner-runtime of the platform  
- Define the three-stage progression model  
- Govern **ACA / PRO Dual Warehouse** and **Dual Track** operation  
- Constrain quest-gated (通关) teaching so that mastery, not engagement, decides progress  
- Define **Value Credentials** as attested evidence, never as autonomous awards  

This document is binding under the authority of:

- `01_PLATFORM_CONSTITUTION.md`  
- `02_ARCHITECTURE_OVERVIEW.md`  
- `03_AGENT_SYSTEM.md`  
- `05_DECISION_ENGINE.md`  
- `07_RISK_CONTROL.md`  
- `08_HUMAN_IN_LOOP.md`  

Where this document specifies Education OS structure,
implementations MUST comply.  
Where it would conflict with the Platform Constitution,
the Constitution prevails.

---

## 2. Official Identity and Aliases

| Canonical name | Official alias | Meaning |
| --- | --- | --- |
| AcaPro Education OS | 教育OS | Persistent learner runtime for junior secondary through tertiary |
| VCE Express | VCE 直通车 | First pathway instance of the Education OS, aligned to Victorian VCE and school-to-tertiary transition |
| Junior Stage | 初级（初中） | Foundation stage |
| Intermediate Stage | 中级（高中） | High-stakes secondary / VCE stage |
| Advanced Stage | 高级（专科本科） | VET / undergraduate stage |
| ACA Warehouse | Academic 仓 | Curriculum-aligned academic knowledge and academic capability |
| PRO Warehouse | Professional 仓 | Occupation-aligned professional knowledge and professional capability |
| Knowledge Tree | 知识树 | Concept, syllabus, and misconception graph |
| Capability Axis | 能力轴 | Demonstrable skill progression that can support a Value Credential |
| Value Credential | 价值证书 | Human-attested, evidence-backed capability record |
| Mastery Gate | 通关关卡 | Evidence checkpoint that unlocks further progression |

The Education OS is **not** a content library, a chatbot, or a score-optimisation engine.  
It is the governed runtime in which Agents, Skills, warehouses, and tracks operate for a learner.

### 2.1 Language Discipline

- Stakeholder communication MAY use Chinese and the official aliases in this table.  
- Engineering artifacts MUST use the **Canonical name** column: identifiers, schemas, APIs, Agent types, Skill IDs, logs, and source code.  
- A Chinese communication brief MAY exist. It is not binding.  
- Conflict resolution: English constitutional and engineering documents prevail.

See `13_EDUCATION_OS_ZH_COMMUNICATION.md` for the Chinese communication brief.

---

## 3. Education OS Definition

The Education OS is the **persistent learner runtime** of AcaPro AI.

It MUST maintain, for each learner:

- Stage membership (Junior / Intermediate / Advanced)  
- Dual-warehouse enrolment state (ACA, PRO, or both)  
- Dual-track progress (Knowledge Tree and Capability Axis)  
- Mastery Gate state and evidence  
- Value Credential evidence packs and attestations  
- Decision, risk, and human-review history  

The OS analogy is structural, not decorative:

```text
Learner Profile          →  runtime identity
Stage                    →  privilege and risk mode
ACA / PRO Warehouse      →  isolated stores
Knowledge Tree           →  structured concept filesystem
Capability Axis          →  demonstrated skill process table
Mastery Gate             →  syscall that requires evidence
Value Credential         →  signed artifact (human-attested)
Agents                   →  system services
Skills                   →  callable capability units
Audit log                →  kernel journal
```

No learner-facing product MAY bypass the Education OS
and operate as an unconstrained tutoring surface.

---

## 4. VCE Express (VCE 直通车)

### 4.1 Product Role

**VCE Express** is the first pathway instance of the Education OS.

It provides a continuous, governed through-line:

```text
Junior Stage
    → Intermediate Stage (VCE / Years 10–12)
        → Advanced Stage (TAFE / undergraduate)
```

“Express” means **coherence of pathway**, not acceleration at any cost.  
Speed without mastery is non-compliant.

### 4.2 Pathway Obligations

VCE Express MUST:

- Map Intermediate Stage learning to versioned VCE study designs  
- Treat ATAR-related and examination-linked decisions as high-risk  
- Preserve school, teacher, and institutional authority  
- Support school-to-tertiary transition without replacing official offers, scores, or awards  

VCE Express MUST NOT:

- Claim to issue VCE certificates, ATAR results, or university degrees  
- Optimise predicted scores at the expense of learning integrity  
- Present speculative rank or score forecasts as certainty  

### 4.3 Instance Rule

Future pathway instances (other curricula, regions, or languages)
MUST reuse this Education OS model.  
They MUST NOT fork a second, ungoverened learner runtime.

---

## 5. Three-Stage Model

Every learner in the Education OS occupies exactly one **active Stage**,
and MAY hold completed-stage records.

### 5.1 Junior Stage · 初级（初中）

**Typical alignment:** Years 7–9 / junior secondary / 初中.

Purpose:

- Build foundational Knowledge Tree coverage  
- Introduce Capability Axis habits (evidence, revision, transfer)  
- Prepare for Intermediate Stage without high-stakes compression  

Default risk posture: **low to medium**.  
Curriculum acceleration into Intermediate Stage is **high-risk**.

### 5.2 Intermediate Stage · 中级（高中）

**Typical alignment:** Years 10–12 / VCE / 高中.

Purpose:

- Execute high-stakes, syllabus-aligned academic progression  
- Maintain Dual Track: academic knowledge and transferable capability  
- Prepare Advanced Stage options without collapsing into score-only planning  

Default risk posture: **high** for assessment interpretation,
subject selection, examination strategy, and pathway advice.

### 5.3 Advanced Stage · 高级（专科本科）

**Typical alignment:** VET / TAFE diploma, undergraduate, 专科 / 本科.

Purpose:

- Continue academic mastery where required  
- Elevate PRO Warehouse and Capability Axis as first-class outcomes  
- Convert demonstrated capability into attested Value Credentials  

Default risk posture: **medium to high**, especially where
credentials, placements, or tertiary progression are implicated.

### 5.4 Stage Transition Rules

- Stage promotion is a **Decision** under the Decision Engine  
- Junior → Intermediate MAY proceed with Agent evaluation when foundation gates are met  
- Any skip, compression, or early Intermediate entry is **high-risk** and requires human approval  
- Intermediate → Advanced is **high-risk** and requires human-in-the-loop approval  
- Stage regression is permitted only as a diagnostic or wellbeing-preserving action, never as punishment  
- Official curriculum requirements MUST NOT be modified by stage logic  

---

## 6. Dual Warehouse · 双仓

The platform maintains two **logically isolated warehouses**.

```text
┌──────────────────────────┐     ┌──────────────────────────┐
│     ACA Warehouse        │     │     PRO Warehouse        │
│     Academic 仓          │     │     Professional 仓      │
│                          │     │                          │
│  Knowledge Tree          │     │  Knowledge Tree          │
│  Capability Axis         │     │  Capability Axis         │
│  Academic credentials    │     │  Professional credentials│
└────────────┬─────────────┘     └────────────┬─────────────┘
             │         versioned maps         │
             └──────────── Dual-Track ────────┘
```

### 6.1 ACA Warehouse (Academic)

The ACA Warehouse holds:

- Curriculum and syllabus-aligned concept graphs  
- Academic skills, misconceptions, and assessment-ready practice  
- Academic Value Credential evidence  

ACA is the primary warehouse for Junior and Intermediate Stages.  
It remains available in Advanced Stage.

### 6.2 PRO Warehouse (Professional)

The PRO Warehouse holds:

- Occupation and practice-aligned knowledge  
- Professional skills, artefacts, and applied tasks  
- Professional Value Credential evidence  

PRO MAY be introduced in Junior Stage as exposure.  
It becomes first-class in Intermediate Stage and primary in Advanced Stage
for professionally oriented pathways.

### 6.3 Isolation Rules

- ACA and PRO stores MUST be logically isolated  
- Progress in one warehouse MUST NOT silently mutate the other  
- Cross-warehouse influence is permitted only through **versioned mapping edges**  
- Mapping edges MUST declare source node, target node, warehouse, version, and rationale  
- A learner MAY be enrolled in one warehouse or both; dual enrolment is the default for VCE Express  

### 6.4 Dual Enrolment Default

VCE Express default posture:

- Junior: ACA primary, PRO introductory  
- Intermediate: ACA primary, PRO concurrent  
- Advanced: both warehouses active; relative weight is a Planning Decision  

Commercial packaging MUST NOT force a learner into a single warehouse
if Dual Track integrity would be lost.

---

## 7. Dual Track · 双轨

Inside **each** warehouse, two tracks MUST run.

### 7.1 Track I — Knowledge Tree (知识树)

The Knowledge Tree is the structured source of truth for *what is known*.

It contains:

- Concept nodes  
- Prerequisite and dependency edges  
- Syllabus and study-design mappings  
- Misconception nodes  
- Mastery state per learner  

Knowledge Tree progress answers:

> Has this learner mastered the required concepts, in the required order,
> against a versioned curriculum or occupational map?

### 7.2 Track II — Capability Axis (能力轴)

The Capability Axis is the structured source of truth for *what can be done*.

It contains:

- Capability nodes (observable performances)  
- Evidence requirements  
- Transfer and application criteria  
- Stackable milestones that MAY support a Value Credential  

Capability Axis progress answers:

> Can this learner demonstrate a capability, with evidence,
> at a declared standard, independent of a single test item?

### 7.3 Dual-Track Invariance

- Neither track MAY substitute for the other  
- Knowledge Tree mastery without Capability evidence MUST NOT produce a Value Credential  
- Capability evidence without required Knowledge Tree prerequisites is incomplete  
- Agents MUST report both tracks; a single score MUST NOT collapse them  

The constitutional formula is:

> **Knowledge Tree ∩ Capability Axis → Value Credential eligibility**  
> Eligibility is not issuance.

---

## 8. Quest-Gated Teaching · 通关式 AI 教学

Quest-gated teaching is the Education OS progression mechanic.

It exists to make mastery **visible and sequential**.  
It does **not** exist to maximise engagement, session time, or spend.

### 8.1 Mastery Gate

A **Mastery Gate** is a checkpoint attached to:

- one or more Knowledge Tree nodes, and/or  
- one or more Capability Axis milestones  

A Gate has:

- Declared evidence requirements  
- Risk classification  
- Retry policy  
- Unlock graph (what it opens)  
- Audit record  

### 8.2 Pass Conditions

A Gate MAY be marked passed only when:

- Required evidence is present  
- Risk classification has been applied  
- Agent evaluation has completed  
- Human approval has been recorded where required  

A Gate MUST NOT be passed by:

- Elapsed time  
- Payment or commercial status  
- Streaks, points, badges, or leaderboards  
- Engagement metrics  
- Unverified self-declaration  
- Model confidence alone  

### 8.3 Teaching Loop

Quest-gated teaching MUST follow:

```text
1. Place learner on Knowledge Tree and Capability Axis
2. Select the next eligible Gate
3. Coach the attempt (Learning Agent + Skills)
4. Collect evidence
5. Diagnose errors and misconceptions
6. Evaluate pass / retry / escalate
7. Unlock dependents only after a valid pass
8. Log the Decision
```

Retry is a right.  
Failed attempts are diagnostic data, not stigma.

### 8.4 Anti-Gamification Rules

The platform SHALL NEVER:

- Let points, cosmetics, or social rank decide academic progress  
- Hide uncertainty behind celebratory UI  
- Use variable-reward loops to induce dependency  
- Trade mastery requirements for “keep playing” incentives  

Low-risk motivational signals MAY exist.  
They MUST remain cosmetic to Gate outcomes.

### 8.5 Risk by Gate Type

| Gate type | Typical risk | Human-in-the-loop |
| --- | --- | --- |
| Practice / drill | Low | Not required |
| Concept mastery | Medium | Agent evaluation required |
| Subject or Unit unlock (VCE) | High | Mandatory human approval |
| Stage transition | High | Mandatory human approval |
| Value Credential eligibility | High | Mandatory human attestation |

---

## 9. Value Credentials · 价值证书

### 9.1 Definition

A **Value Credential** is a learner-owned, versioned record that:

- Attests a demonstrated capability at a declared standard  
- Cites Knowledge Tree prerequisites and Capability Axis evidence  
- Carries human or institutional attestation  
- Is portable to the learner  

A Value Credential is **not**:

- A VCE certificate  
- An ATAR  
- A university degree or TAFE award  
- A psychological, medical, or character judgment  
- An AI-issued diploma  

### 9.2 Dual Credential Families

- **ACA Value Credentials** attest academic mastery  
- **PRO Value Credentials** attest professional capability  

Both families follow the same issuance governance.  
They MUST remain distinguishable in display, storage, and audit.

### 9.3 Issuance Authority

The constitutional rule is unchanged and restated:

> **Autonomous credential issuance is prohibited.**

Permitted flow:

```text
1. Capability Agent collects evidence on the Capability Axis
2. Knowledge Tree prerequisites are verified
3. Credential Evidence Agent assembles an Evidence Pack
4. Decision Engine classifies the Decision as high-risk
5. Qualified human or institution attests or rejects
6. Platform records the attested Value Credential
7. Learner remains the owner of the record
```

AI MAY:

- Assemble evidence  
- Check completeness  
- Explain gaps  
- Recommend eligibility  

AI MUST NOT:

- Attest  
- Seal  
- Issue  
- Revoke without human authority  
- Present a draft pack as an issued credential  

### 9.4 Evidence Pack Minimum

Every Evidence Pack MUST include:

- Learner identifier (as permitted by data governance)  
- Warehouse (ACA or PRO)  
- Knowledge Tree node versions  
- Capability Axis milestone versions  
- Gate history relevant to the claim  
- Assessment or artefact references  
- Risk classification  
- Attestor identity and role  
- Timestamp and credential version  

Incomplete packs are ineligible.

### 9.5 Display and Language

Public or learner-facing language MUST:

- Call the artefact a **Value Credential** or **价值证书**  
- State that it is platform-attested evidence, not an official government or university award  
- Avoid wording that implies VCE, ATAR, AQF, or degree substitution  

---

## 10. Agent Mapping

Education OS behaviours MUST map to canonical Agent categories.

| OS function | Canonical Agent | Notes |
| --- | --- | --- |
| Daily coaching and Gate practice | Learning Agent | MUST NOT interpret formal assessment or issue credentials |
| Gate unlock, retry, and quest sequencing | Progression Agent | New canonical category; see Agent System |
| Formal and Gate-level performance interpretation | Assessment Agent | MUST NOT assign grades or credentials |
| Error and misconception mapping | Misconception Diagnosis Agent | Maps to Knowledge Tree nodes |
| Stage, subject, and warehouse planning | Planning Agent | High-risk plans require humans |
| Capability Axis evidence | Capability Agent | New canonical category |
| Evidence Pack assembly | Credential Evidence Agent | New canonical category; zero issuance authority |

No new Agent may bypass the Orchestrator or the Decision Loop.

---

## 11. Data, Ownership, and Portability

- Learners own their Stage, Gate, track, and credential records  
- Schools retain official assessment and institutional records  
- AcaPro AI remains custodian, not owner  
- Value Credentials are portable to the learner on authorized export  
- Warehouse isolation applies to stored progress and evidence  
- Credential evidence is **assessment and performance data** plus **decision and audit data**  

Export MUST NOT strip attestation, version, or disclaimer fields.

---

## 12. Prohibited Education OS Behaviours

The Education OS SHALL NEVER:

- Collapse Dual Track into a single vanity score  
- Merge ACA and PRO warehouses without versioned maps  
- Unlock Gates by payment, time, or engagement  
- Allow LLMs to decide Stage promotion  
- Autonomously issue, seal, or market Value Credentials as official awards  
- Use quest mechanics to undermine understanding  
- Present VCE Express as a replacement for schools, teachers, or statutory assessment authorities  

Any such behaviour is non-compliant.

---

## 13. Compliance and Change Control

All Education OS implementations MUST comply with:

- Platform Constitution  
- Architecture Overview  
- Agent System  
- Decision Engine  
- Risk Control  
- Human-in-the-Loop  
- Data Governance  
- This specification  

Changes to Stage definitions, warehouse boundaries, Gate pass rules,
or credential issuance rules are **breaking changes**
and require major-version increment plus Founder / Platform Architect approval.

---

## 14. Foundational Statement

The Education OS is a through-line, not a shortcut.

ACA holds what must be known.  
PRO holds what can be practised.  
The Knowledge Tree orders understanding.  
The Capability Axis proves performance.  
Value Credentials record attested worth.

Intelligence may coach the attempt.  
Humans still open the official door.
