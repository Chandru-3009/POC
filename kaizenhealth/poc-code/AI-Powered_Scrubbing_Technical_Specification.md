# AI-Powered Scrubbing Technical Specification Document

**Kaizen Health**  
*22 Sep 2025*

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Core Features](#2-core-features)
   - [Kaizen History Lookup](#1-kaizen-history-lookup)
   - [NCCI Validation](#2-ncci-validation)
   - [LCD Validation](#3-lcd-validation)
   - [Global Validation](#4-global-validation)
   - [AI Summary](#5-ai-summary)
   - [Human Override & Exception Handling](#6-human-override--exception-handling)
3. [System Architecture](#3-system-architecture)
4. [Core Architecture](#4-core-architecture)
   - [Kaizen History Lookup Service](#1-kaizen-history-lookup-service)
   - [NCCI Validation Engine](#2-ncci-validation-engine)
   - [LCD Validation Module](#3-lcd-validation-module)
   - [Global AI-Enhanced Validation Engine](#4-global-ai-enhanced-validation-engine)
   - [AI Summary & Health Score Service](#5-ai-summary--health-score-service)
   - [Human Override & Exception Management Service](#6-human-override--exception-management-service)
5. [Data Requirements](#4-data-requirements)
   - [Kaizen History Lookup](#1-kaizen-history-lookup)
   - [NCCI Validation](#2-ncci-validation)
   - [LCD Validation](#3-lcd-validation)
   - [Global AI Validation](#4-global-ai-validation)
   - [AI Summary & Health Score](#5-ai-summary--health-score)
   - [Human Override & Exception Management](#6-human-override--exception-management)
6. [Technology Stack](#5-technology-stack)
   - [Backend Services](#backend-services)
   - [Frontend Services](#frontend-services)
   - [External Integrations](#external-integrations)
   - [Infrastructure](#infrastructure)
7. [API Specifications](#6-api-specifications)
   - [Kaizen History Lookup API](#kaizen-history-lookup-api)
   - [NCCI Validation API](#ncci-validation-api)
   - [LCD Validation API](#lcd-validation-api)
   - [Global AI Validation API](#global-ai-validation-api)
   - [AI Summary & Health Score API](#ai-summary--health-score-api)
   - [Human Override Exception API](#human-override-exception-api)
   - [Pre-Finalization Check API](#pre-finalization-check-api)
   - [Error Handling & Exception Management](#error-handling--exception-management)
8. [Non-Functional Requirements (NFRs)](#7-non-functional-requirements-nfrs)
9. [Development Phase / Milestones](#8-development-phase--milestones)
10. [Testing and Validation Approach](#9-testing-and-validation-approach)
11. [Security Considerations](#10-security-considerations)
12. [Compliance & Regulatory Considerations](#11-compliance--regulatory-considerations)

---

## 1. Executive Summary

The AI-driven Claim Scrubber represents a comprehensive, modernized healthcare claim validation system, architected on a fully integrated AWS Cloud-native infrastructure. The platform delivers an end-to-end solution for real-time validation of insurance claims across multiple dimensions, including historical denial analysis, NCCI and LCD compliance, global rule validation, and AI-driven recommendations.

By replacing manual, error-prone validation workflows and siloed rule engines, the system is engineered to achieve significant improvements in claim accuracy, operational efficiency, and reimbursement rates, while providing enterprise-grade scalability, fault tolerance, and reliability.

Key value propositions include a substantial reduction in claim denials, improved first-pass acceptance rates, intelligent health scoring and recommendations powered by AI, and the consolidation of multiple validation steps into a single automated pipeline. The system is designed for elastic scalability, capable of dynamically handling increasing claim volumes with low-latency responses. It leverages Redis caching, PostgreSQL with PgBouncer, Prisma ORM, and Fastify microservices, allowing horizontal scaling of services and databases to meet higher throughput demands as needed.

The architecture consists of modular validation services that handle essential business functions—from Kaizen history lookup to global AI validation—with real-time insights surfaced through a modern React frontend. This strategic initiative positions the AI-driven Claim Scrubber to deliver claim validation with greater speed, accuracy, and adaptability, powered by intelligent automation and establishing a robust foundation for future growth.

---

## 2. Core Features

### 1. Kaizen History Lookup

#### Objective
Leverage historical denial and rejection data stored in the Kaizen PostgreSQL database to enhance claim validation accuracy. The goal is to identify prior denial patterns, causes of rejection, and insurance-specific outcomes for the submitted CPT codes.

#### Data Handling
The Kaizen database contains historical claim denial/error records, including:
- claim_id
- cpt_codes
- icd_codes
- rejection_code
- cause_of_denial
- insurance
- action_taken
- staff_comments

Backend uses Prisma ORM to fetch relevant historical entries for the CPT codes provided in the claim.

Frequently queried results are cached in Redis to minimize database load and deliver sub-10ms lookups.

#### Validation Workflow

**Input**
Frontend submits claim data with CPT codes.

Example:
```json
{
  "claim_id": "C98765",
  "cpt_codes": ["80053", "84443"]
}
```

**Lookup**
Backend queries Redis first for cached denial history.
If not available, fetches from Postgres (Kaizen DB) and populates Redis.

**Pattern Identification**
Retrieve all historical claims with matching CPT codes.
Extract denial trends, such as:
- Bundling conflicts (e.g., CPT 84443 denied when billed with 80053).
- Insurance-specific variations (e.g., Anthem pays for certain CPT pairs, Medicare does not).

Capture relevant metadata: rejection codes, causes, staff comments, and prior resolutions.

**AI Augmentation**
Historical denial data is processed by the AI model to determine:
- Probability of denial for the submitted CPT combination.
- Recommended preventive actions (e.g., apply modifier, adjust claim structure).

**Output**
Example response:
```json
{
  "claim_id": "C98765",
  "validation_step": "Kaizen History Lookup",
  "status": "Matched",
  "historical_findings": [
    {
      "rejection_code": "97",
      "cause": "84443 denied when billed with 80053",
      "insurance": "ANTHEM BLUE CROSS",
      "action_taken": "Adjusted claim by removing 84443"
    }
  ],
  "ai_recommendation": "High probability of denial – avoid billing 84443 with 80053 unless modifier 59 is applied"
}
```

#### Performance Targets
- **Throughput:** 100 claim lookups per second.
- **Cache Hit Rate:** ≥90% via Redis.
- **Latency:** <80ms average, <150ms at P95.
- **Data Freshness:** Near real-time (writes directly into Kaizen DB from claims system).

---

### 2. NCCI Validation

#### Objective
Ensure that submitted claims adhere to CMS National Correct Coding Initiative (NCCI) edit rules by validating CPT code and modifier combinations against the official NCCI dataset.

#### Data Handling
The system ingests the NCCI Excel (.xlsx) dataset from CMS on a quarterly basis.

A Python ETL pipeline (pandas) parses and transforms the file into structured JSON with fields:
- cpt_code_primary
- cpt_code_secondary
- modifier
- edit_flag
- effective_date
- termination_date
- edit_rationale

The processed records are stored in Postgres (persistent layer) and cached in Redis (fast lookup).

#### Validation Workflow

**Input**
Frontend submits claim data (CPT codes + modifiers).

Example:
```json
{
  "claim_id": "C12345",
  "cpt_codes": ["99213", "99214"],
  "modifiers": ["59"]
}
```

**Lookup**
Backend (Fastify + Prisma) queries Redis first for matching CPT + modifier combinations.
If not in Redis, fallback to Postgres.

**Rule Matching**
The claim CPT pairs are checked against NCCI rules:
- PTP Edits (Procedure-to-Procedure) – Detects mutually exclusive or bundled CPT pairs.
- MUE (Medically Unlikely Edits) – Ensures unit count for CPT doesn't exceed CMS-defined limit.

**AI Recommendation**
If a conflict exists, the data (claim CPT + modifier + NCCI rationale) is passed to the AI model.
The AI analyzes historical outcomes (from Kaizen history DB) and recommends:
- Allow (valid combination)
- Deny (invalid combination)
- Conditional (modifier usage required)

**Output**
Example validation response:
```json
{
  "claim_id": "C12345",
  "validation_step": "NCCI",
  "status": "Failed",
  "conflict": {
    "primary": "99213",
    "secondary": "99214",
    "modifier": "59",
    "edit_rationale": "Mutually exclusive services"
  },
  "ai_recommendation": "Deny - Use modifier 25 only if significant, separately identifiable E/M service"
}
```

#### Performance Targets
- **Throughput:** 100 claim validations per second.
- **Latency:** <100ms per validation (P95).
- **Cache Hit Rate:** >90% via Redis.
- **Data Freshness:** Quarterly refresh aligned with CMS release schedule.

---

### 3. LCD Validation

#### Objective
Validates claim CPT codes (HCPC codes) and ICD codes against Local Coverage Determinations (LCDs) based on the patient's state and CMS contractor rules, ensuring compliance with regional coverage requirements.

#### Data Handling

**Source Data**
Lookup tables (state, contractor, article, HCPC/CPT, ICD coverage) are maintained as Excel files.
Updated quarterly from CMS or internal sources.

**ETL Process (Excel → CSV → Database)**

Step 1: Parse Excel – Load Excel sheets into memory using pandas.read_excel().

Step 2: Transform – Normalize schema for each table:

```json
{
  "state_abbrev": "AK",
  "description": "Alaska",
  "state_id": 1
}
```

```json
{
  "contractor_id": 139,
  "state_id": 1,
  "contractor_type_id": 10
}
```

```json
{
  "article_id": 52369,
  "contractor_id": 139,
  "article_version": 13
}
```

```json
{
  "article_id": 52369,
  "hcpc_code_id": "29877",
  "hcpc_code_version": 91,
  "covered_icd_codes": ["M17.0", "M17.1"]
}
```

Step 3: Convert to CSV – Store normalized tables as CSV for ingestion.

**Load to Database**
CSV files are ingested into Postgres (persistent storage).
Redis cache mirrors the tables for fast lookup (<10ms) during validation.

#### Validation Workflow

**Input**
Frontend submits claims: CPT codes, ICD codes, patient state, and modifiers.

**State Mapping**
Map patient_state → state_id using stateLookupData.

**Contractor Mapping**
Map state_id → contractor_id using contractorLookupData.

**Article Lookup**
Map contractor_id → article_id using articleLookupData.

**HCPC/CPT Validation**
Verify submitted CPT/HCPC code exists under the article_id for the patient's location.

**ICD Coverage Validation**
Check whether submitted ICD codes are covered under the article_id for the patient's location.

**AI Recommendation**
AI evaluates the CPT + ICD + location combination to provide:
- Approved – CPT/ICD valid for location.
- Denied – CPT/ICD invalid for location.
- Conditional – Requires modifier/documentation.

**Output**
Example:
```json
{
  "claim_id": "C45678",
  "validation_step": "LCD Validation",
  "status": "Failed",
  "conflict": {
    "cpt_code": "29877",
    "icd_code": "M17.0",
    "article_id": 52369,
    "region": "AK",
    "reason": "CPT 29877 not covered for ICD M17.0 in Alaska under Article 52369"
  },
  "ai_recommendation": "Claim likely denied – adjust CPT/ICD or provide modifier 59 documentation"
}
```

#### Performance Targets
- **Throughput:** 100 claims/sec.
- **Cache Hit Rate:** ≥90% via Redis.
- **Latency:** <120ms average, <250ms at P95.
- **Data Freshness:** Quarterly update aligned with CMS LCD releases.

---

### 4. Global Validation

#### Objective
Perform a comprehensive, AI-driven validation of the claim by integrating:
- CPT codes
- ICD codes
- Modifiers
- Prior validation results (Kaizen History, NCCI, LCD)

The goal is to produce a final risk assessment and recommendation before claim submission.

#### Data Handling

**Input Data Sources**
- Claim Data: CPT codes, ICD codes, modifiers, patient demographics.
- Kaizen History Lookup: Historical denial/error patterns.
- NCCI Validation Results: CPT combination checks.
- LCD Validation Results: CPT/ICD coverage by patient location.
- Global Reference Data: CMS global rules and payer-specific edits.

**Data Storage**
Intermediate results stored in Postgres and cached in Redis.
Aggregated claim data is fed into the AI engine in structured JSON.

#### Validation Workflow

**Input Aggregation**
Backend aggregates all relevant data into a single payload for AI processing.

Sample Input JSON:
```json
{
  "claim_id": "C78901",
  "patient_id": "P001",
  "cpt_codes": ["99213", "99214"],
  "icd_codes": ["Z23", "J10.1"],
  "modifiers": ["25"],
  "patient_state": "AK",
  "kaizen_history": [
    {
      "rejection_code": "97",
      "cpt_codes": ["99214", "99213"],
      "cause": "99214 denied when billed with 99213",
      "insurance": "ANTHEM BLUE CROSS",
      "action_taken": "Applied modifier 25 to separate E/M service",
      "staff_comments": "Historical denial pattern observed for this combination"
    }
  ],
  "ncci_result": [
    {
      "primary_cpt": "99213",
      "secondary_cpt": "99214",
      "modifier": "25",
      "edit_flag": "0",
      "status": "Valid",
      "edit_rationale": "PTP edit check passed; combination allowed with modifier 25"
    }
  ],
  "lcd_result": [
    {
      "cpt_code": "99214",
      "icd_code": "J10.1",
      "article_id": 52369,
      "region": "AK",
      "status": "Covered",
      "reason": "CPT 99214 covered for ICD J10.1 under Article 52369"
    },
    {
      "cpt_code": "99213",
      "icd_code": "Z23",
      "article_id": 52368,
      "region": "AK",
      "status": "Covered",
      "reason": "CPT 99213 covered for ICD Z23 under Article 52368"
    }
  ]
}
```

**AI Processing**
AI analyzes:
- CPT + ICD combinations
- Modifier usage
- Historical denial patterns (Kaizen)
- NCCI and LCD compliance results
- Regional and payer-specific rules

Computes:
- Risk Score: Probability of denial (0–100)
- Recommended Actions: Modifier suggestions, documentation needs, or claim adjustments

**Recommendation Logic**
- Approve: Claim compliant and low risk.
- Deny: Claim non-compliant or high risk.
- Conditional: Modifier or documentation required for approval.

**Output**
Sample Output JSON:
```json
{
  "claim_id": "C78901",
  "validation_step": "Global AI Validation",
  "status": "Conditional",
  "risk_score": 78,
  "ai_recommendation": "Add modifier 25 to CPT 99214 for separate E/M service. ICD J10.1 is acceptable.",
  "detailed_analysis": {
    "kaizen_history": "Matched prior denial pattern; risk high without modifier",
    "ncci_result": "PTP edit valid with modifier 25",
    "lcd_result": "All CPT/ICD codes covered for patient region"
  }
}
```

#### Performance Targets
- **Throughput:** 100 claims/sec
- **Latency:** <150ms average, <300ms at P95
- **Scalability:** ECS Fargate auto-scales to handle high concurrency
- **Cache Hit Rate:** ≥90% via Redis for intermediate results

---

### 5. AI Summary

#### Objective
Provide a comprehensive, user-friendly summary of the claim validation process, consolidating results from Kaizen History, NCCI, LCD, and Global AI Validation. Display the existing health score and actionable recommendations in one place.

#### Data Handling

**Input Data Sources**
- Global AI Validation Results: Health score, risk, and AI recommendations.
- Prior Validation Steps: Kaizen, NCCI, and LCD results.
- Claim Data: CPT codes, ICD codes, modifiers, patient info.

**Data Storage**
Aggregated summary stored in Postgres and cached in Redis for fast retrieval and reporting.

#### Summary Workflow

**Input Aggregation**
Collect results from all previous steps:
- kaizen_history
- ncci_result
- lcd_result
- global_ai_validation (includes health score)

Sample Input JSON:
```json
{
  "claim_id": "C78901",
  "patient_id": "P001",
  "cpt_codes": ["99213", "99214"],
  "icd_codes": ["Z23", "J10.1"],
  "modifiers": ["25"],
  "kaizen_history": [
    {
      "rejection_code": "97",
      "cpt_codes": ["99214", "99213"],
      "cause": "99214 denied when billed with 99213",
      "insurance": "ANTHEM BLUE CROSS",
      "action_taken": "Applied modifier 25"
    }
  ],
  "ncci_result": [
    { "primary_cpt": "99213", "secondary_cpt": "99214", "modifier": "25", "status": "Valid" }
  ],
  "lcd_result": [
    { "cpt_code": "99214", "icd_code": "J10.1", "status": "Covered" },
    { "cpt_code": "99213", "icd_code": "Z23", "status": "Covered" }
  ],
  "global_ai_validation": {
    "status": "Conditional",
    "health_score": 82,
    "ai_recommendation": "Add modifier 25 to CPT 99214 for separate E/M service."
  }
}
```

**Summary Generation**
Present all previous validation results in a concise, user-friendly format.
Include the health score from Global AI Validation.
Highlight final recommendation for claim submission.

**Output**
Sample Output JSON:
```json
{
  "claim_id": "C78901",
  "validation_step": "AI Summary",
  "health_score": 82,
  "overall_status": "Conditional",
  "summary": {
    "kaizen_history": "One prior denial observed; action applied",
    "ncci_result": "CPT combination valid with modifier 25",
    "lcd_result": "All CPT/ICD codes covered for patient region",
    "global_ai_validation": "Conditional – modifier 25 recommended"
  },
  "final_recommendation": "Apply modifier 25 to CPT 99214 and submit. Risk of denial is moderate."
}
```

#### Performance Targets
- **Throughput:** 100 claims/sec
- **Latency:** <50ms average
- **Scalability:** Microservices auto-scale on ECS Fargate

---

### 6. Human Override & Exception Handling

#### Objective
Handle exceptional cases where AI validation results conflict with human expert judgment, ensuring the system can learn from human expertise and maintain accuracy in complex scenarios that may not be adequately captured by automated rules.

#### Data Handling

**Exception Storage**
Human overrides are stored in a dedicated PostgreSQL table `human_override_exceptions` with the following structure:
- exception_id (Primary Key)
- claim_id (Foreign Key)
- validation_step (kaizen_history, ncci, lcd, global_ai)
- ai_recommendation (Original AI output)
- human_override_decision (Human expert decision)
- override_reason (Justification for override)
- override_timestamp
- reviewed_by (User ID of expert)
- confidence_level (Human confidence in override: 1-10)
- supporting_documentation (Optional file references)

**Data Flow and Dependencies**
- Exception data is stored in PostgreSQL (persistent layer) and cached in Redis for fast lookup
- Override decisions are immediately available for future similar claim validations
- Historical override patterns are fed back into the AI model for continuous learning

#### Exception Handling Workflow

**Input**
When AI validation conflicts with human judgment:
```json
{
  "claim_id": "C78901",
  "validation_step": "global_ai_validation",
  "ai_recommendation": "Deny - High risk of denial",
  "human_override_decision": "Approve - Valid medical necessity",
  "override_reason": "Patient has documented medical history supporting procedure",
  "reviewed_by": "user_12345",
  "confidence_level": 9,
  "supporting_documentation": ["medical_records_001.pdf", "physician_notes_002.pdf"]
}
```

**Override Processing**
1. Human expert reviews AI recommendation and provides override decision
2. System captures override with detailed justification and confidence level
3. Override is stored in dedicated exception table with full audit trail
4. Supporting documentation is securely stored in S3 with proper access controls

**Learning Integration**
- Override patterns are analyzed to identify common scenarios where AI may be overly conservative
- High-confidence overrides (>8) are prioritized for AI model retraining
- Exception data is used to refine AI prompts and validation thresholds

**Output**
Example override response:
```json
{
  "claim_id": "C78901",
  "validation_step": "Human Override",
  "status": "Override Applied",
  "final_decision": "Approve - Valid medical necessity",
  "override_details": {
    "ai_recommendation": "Deny - High risk of denial",
    "human_decision": "Approve - Valid medical necessity",
    "override_reason": "Patient has documented medical history supporting procedure",
    "reviewed_by": "Dr. Smith (ID: user_12345)",
    "confidence_level": 9,
    "override_timestamp": "2024-01-15T10:30:00Z"
  },
  "learning_impact": "Override pattern will be incorporated into AI model training"
}
```

#### Pre-Finalization Validation

**Objective**
Before finalizing any claim, the system performs a comprehensive check against all stored human overrides to ensure consistency with expert decisions.

**Validation Process**
1. **Exception Lookup**: Query human_override_exceptions table for similar claim patterns
2. **Pattern Matching**: Compare current claim against historical overrides using:
   - CPT code combinations
   - ICD code patterns
   - Patient demographics
   - Insurance provider
   - Validation step context

3. **Override Application**: If matching override found with high confidence (>7):
   - Apply human override decision
   - Log override application with audit trail
   - Update claim status accordingly

4. **Conflict Resolution**: If multiple overrides exist for similar patterns:
   - Prioritize by confidence level
   - Consider recency of override
   - Apply most recent high-confidence decision

**Pre-Finalization API**
Endpoint: `/api/pre-finalization-check`
Method: POST

Input:
```json
{
  "claim_id": "C78901",
  "cpt_codes": ["99213", "99214"],
  "icd_codes": ["Z23", "J10.1"],
  "modifiers": ["25"],
  "patient_state": "AK",
  "insurance": "Medicare"
}
```

Output:
```json
{
  "claim_id": "C78901",
  "pre_finalization_status": "Override Applied",
  "final_decision": "Approve",
  "override_applied": {
    "exception_id": "EXC_001234",
    "override_reason": "Similar case approved by Dr. Smith on 2024-01-10",
    "confidence_level": 9,
    "applied_timestamp": "2024-01-15T10:35:00Z"
  },
  "validation_summary": {
    "ai_recommendation": "Deny",
    "human_override": "Approve",
    "final_status": "Approve"
  }
}
```

#### Performance Targets
- **Override Lookup**: <50ms average response time for exception queries
- **Pattern Matching**: <100ms for complex pattern comparisons
- **Pre-Finalization Check**: <200ms end-to-end validation
- **Data Freshness**: Real-time override availability (immediate cache update)

#### Audit and Compliance
- All human overrides are logged with complete audit trail
- Override decisions are tracked for compliance reporting
- Regular review of override patterns ensures system accuracy
- Exception data is retained per regulatory requirements

---

## 3. System Architecture

### Explanation of the Architecture

#### Modular Backend Microservices

Kaizen history lookup service, NCCI validation service, LCD validation service, Global validation service, and Human Override & Exception Management service are separated into microservices.

**Reason:** Enables independent scaling, development, and maintenance for each validation module. If one service needs updates or a new validation rule, it can be deployed without affecting others.

Promotes fault isolation, so failure in one service doesn't crash the entire system.

#### Frontend (Kaizen Frontend)

Provides a visual interface, showing AI Summary, health scores, and validation results.

Optional human interaction is possible without being mandatory, supporting both fully automated and review-enabled workflows.

#### Data Stores

- **Postgres (Kaizen error codes)** – Stores historical claims data for pattern analysis.
- **NCCI Data** – Stores standardized code combination rules from CMS.
- **LCD Data** – Stores regional/state-specific coverage rules.
- **Human Override Exceptions** – Stores human expert override decisions and patterns.
- **Redis Cache** – Speeds up repeated validation queries to reduce latency.

**Reason:** Separating data layers and caching improves performance, scalability, and reliability.

#### External Integrations

Pulls data from NCCI and LCD sources through ETL pipelines.

**Reason:** Keeps the system updated with the latest compliance rules while decoupling real-time validation from external data availability.

#### AI Engine (Prompt Input/Output)

Consumes combined outputs from Kaizen, NCCI, LCD, and Human Override services.

Generates health scores, risk assessments, and recommendations.

**Reason:** Centralizes decision-making in AI, allowing intelligent validation that considers historical trends, compliance rules, coverage policies, and human expert knowledge.

#### Monitoring and Logging

Uses CloudWatch, Audit Logs, API Gateway logs for real-time monitoring, error detection, and compliance auditing.

**Reason:** Ensures operational visibility, supports debugging, and satisfies regulatory requirements.

### Why this architecture is used

- **Scalability:** Microservices + serverless or containerized services allow scaling individual validation modules independently.
- **Flexibility:** Easy to add or modify validation rules, AI models, or data sources.
- **Resilience:** Fault isolation ensures the system continues functioning even if one service fails.
- **Performance:** Redis caching + ETL pipelines reduce latency and support high-throughput claim validation.
- **Compliance & Auditability:** Centralized logging and monitoring ensure regulatory requirements (HIPAA, CMS rules) are met.
- **Automation:** Supports fully automated claim validation while optionally allowing human review through the frontend.
- **Learning Capability:** Human override system enables continuous improvement and adaptation to complex scenarios.

---

## 4. Core Architecture

### 1. Kaizen History Lookup Service

**Purpose:** Provides historical context to claims by fetching denial/error patterns from prior submissions, helping to reduce repeated mistakes.

**Key Components:**
- PostgreSQL Adapter: Connects to the Kaizen database for historical claim records.
- Redis Cache Layer: Stores frequently queried results to reduce database load and improve performance.
- API Layer: Exposes endpoints for other services, including AI validation, to fetch historical data.

**Configuration Capabilities:**
- Adjustable cache expiry and retention policies.
- Flexible filtering for CPT codes, date ranges, or claim types.

### 2. NCCI Validation Engine

**Purpose:** Ensures compliance with NCCI coding standards to prevent mutually exclusive or bundled claim errors.

**Key Components:**
- Local NCCI Dataset: Maintains official CMS guidelines for fast reference.
- Validation Logic: Checks CPT code combinations for potential conflicts.
- Integration with AI Layer: Passes validation results for advanced risk assessment.

**Data Sources/Connections:**
- PostgreSQL for storing NCCI edits and previous validation results.
- Redis for caching commonly queried CPT combinations.

**Configuration Capabilities:**
- Ability to enable/disable specific NCCI rules or rule sets.
- Configurable handling of exceptions and warnings.

### 3. LCD Validation Module

**Purpose:** Validates CPT/ICD combinations against Local Coverage Determinations to ensure regional medical necessity.

**Key Components:**
- LCD Rule Engine: Applies payer-specific and region-specific policies.
- Validation API: Feeds results to AI Summary & Health Score module.
- Caching Layer: Optimizes repeated lookups of common CPT/ICD pairings.

**Data Sources/Connections:**
- PostgreSQL for structured LCD rules and historical results.
- Redis for performance optimization.

**Configuration Capabilities:**
- Customizable per payer or region-specific rules.
- Adjustable thresholds for flagging high-risk claims.

### 4. Global AI-Enhanced Validation Engine

**Purpose:** Combines structured rule validation with AI-driven insights to detect at-risk claims beyond static rules.

**Key Components:**
- Multi-Input Processing: Accepts CPT codes, ICD codes, modifiers, and Kaizen history.
- AI Model Layer: Interprets historical trends and applies predictive scoring for claim risk.
- Recommendation Generator: Suggests corrective actions such as modifier adjustments or code changes.

**Data Sources/Connections:**
- AI models hosted on AWS SageMaker or containerized microservices.
- Redis cache for intermediate results and model inference speed-up.

**Configuration Capabilities:**
- Dynamic model updates and threshold adjustments.
- Enable/disable specific rule overlays (CMS, payer, global).

### 5. AI Summary & Health Score Service

**Purpose:** Provides a consolidated claim assessment with risk scoring and actionable recommendations.

**Key Components:**
- Health Score Calculator: Aggregates validation results and AI insights into a 0–100 risk score.
- Reporting API: Exposes claim summaries to the React frontend dashboard.
- Recommendation Engine: Highlights corrective actions and potential optimizations.

**Data Sources/Connections:**
- Inputs from NCCI, LCD, Kaizen, and Global AI engines.
- PostgreSQL and Redis for storing scores and summaries.

**Configuration Capabilities:**
- Customizable scoring algorithms and weighting per validation type.
- Configurable report formats for different stakeholder needs.

### 6. Human Override & Exception Management Service

**Purpose:** Handles exceptional cases where AI validation conflicts with human expert judgment, enabling the system to learn from human expertise and maintain accuracy in complex scenarios.

**Key Components:**
- Exception Storage Engine: Manages human override decisions in dedicated PostgreSQL table.
- Pattern Matching Engine: Compares current claims against historical overrides using CPT/ICD patterns.
- Pre-Finalization Validator: Performs final checks against stored overrides before claim finalization.
- Learning Integration Module: Feeds override patterns back into AI model for continuous improvement.

**Data Sources/Connections:**
- PostgreSQL for persistent storage of human override exceptions.
- Redis cache for fast lookup of override patterns.
- S3 for secure storage of supporting documentation.
- Integration with all validation services for override application.

**Configuration Capabilities:**
- Adjustable confidence thresholds for override application.
- Configurable pattern matching algorithms for similar claim detection.
- Customizable audit trail and compliance reporting settings.

---

## 4. Data Requirements

### 1. Kaizen History Lookup

**Existing Data Sources:**
Kaizen PostgreSQL database containing historical claim denial/error records.

**Required Data Inputs:**
- CPT codes from the submitted claim.
- Optional filters: ICD codes, insurance, date ranges.

**Data Flow and Dependencies:**
- Claim CPT codes are sent to the Kaizen Lookup Service.
- Service queries PostgreSQL via Prisma ORM for matching historical records.
- Frequently accessed results are cached in Redis for sub-10ms response.
- Output (denial patterns, rejection causes) is passed to the Global AI Validation Engine for risk scoring.

### 2. NCCI Validation

**Existing Data Sources:**
CMS-provided NCCI Excel dataset, ingested quarterly.

**Required Data Inputs:**
- CPT codes and associated modifiers from the claim.

**Data Flow and Dependencies:**
- Python ETL pipeline parses NCCI Excel files and transforms them into structured JSON.
- Processed data stored in PostgreSQL (persistent layer) and Redis (fast lookup).
- Validation Engine checks submitted CPT/modifier combinations against stored NCCI rules.
- Results (edit flags, conflicts) are sent to the Global AI Validation Engine.

### 3. LCD Validation

**Existing Data Sources:**
LCD lookup tables (state, contractor, article, HCPC/CPT, ICD coverage), maintained as Excel files, updated quarterly.

**Required Data Inputs:**
- Claim CPT/HCPC codes, ICD codes, and patient location (state).

**Data Flow and Dependencies:**
- ETL process: Excel → pandas → normalized CSV → PostgreSQL → Redis cache.
- LCD Validation Service queries PostgreSQL/Redis to check CPT/ICD coverage for the patient's state and payer.
- Validation results are passed to the Global AI Validation Engine for further scoring.

### 4. Global AI Validation

**Existing Data Sources:**
- Outputs from Kaizen, NCCI, and LCD validation steps.
- CMS global rules and payer-specific reference data.

**Required Data Inputs:**
- CPT codes, ICD codes, modifiers, patient demographics.
- Prior validation results: Kaizen, NCCI, LCD.

**Data Flow and Dependencies:**
- Aggregates all claim data and previous validation results into a structured JSON payload.
- AI engine processes data to generate a risk score and actionable recommendations.
- Results are stored in PostgreSQL and cached in Redis for quick retrieval.
- AI outputs feed the AI Summary & Health Score Service for reporting.

### 5. AI Summary & Health Score

**Existing Data Sources:**
Aggregated validation results from Kaizen, NCCI, LCD, and Global AI Validation.

**Required Data Inputs:**
- Health score, risk assessment, and AI recommendations from Global AI Engine.
- Claim metadata (CPT codes, ICD codes, modifiers, patient info).

**Data Flow and Dependencies:**
- Consolidates validation results and health score into a single summary object.
- Stores the summary in PostgreSQL and Redis for fast retrieval.
- Exposes summary via API to React frontend dashboard for staff review.

### 6. Human Override & Exception Management

**Existing Data Sources:**
- Human override exceptions stored in dedicated PostgreSQL table `human_override_exceptions`.
- Supporting documentation stored in S3 with proper access controls.
- Historical override patterns for pattern matching and learning.

**Required Data Inputs:**
- AI validation results that conflict with human judgment.
- Human expert override decisions with detailed justifications.
- Confidence levels and supporting documentation for overrides.
- Claim patterns for matching against historical overrides.

**Data Flow and Dependencies:**
- Human overrides are captured and stored with complete audit trail.
- Override patterns are cached in Redis for fast lookup during pre-finalization checks.
- Pattern matching compares current claims against historical overrides using CPT/ICD combinations.
- High-confidence overrides are fed back into AI model training for continuous improvement.
- Pre-finalization validation ensures consistency with expert decisions before claim finalization.

---

## 5. Technology Stack

### Backend Services

**Purpose:** Handle claim ingestion, validation, AI processing, and API orchestration.

**Technologies & Components:**
- Node.js + Fastify: High-performance microservices framework for RESTful APIs.
- Prisma ORM: PostgreSQL ORM for structured data access and queries.
- Python (pandas, NumPy, scikit-learn, PyTorch/TensorFlow): AI/ETL pipelines for NCCI/LCD data processing and predictive scoring.
- Redis: In-memory caching layer for low-latency retrieval of historical data, rule sets, and AI results.
- PostgreSQL (Amazon RDS): Persistent storage for claims, validation results, and lookup tables.
- AWS Lambda: Event-driven serverless functions for ETL, small processing tasks, and notifications.

### Frontend Services

**Purpose:**
Provide a lightweight, interactive interface to display claim validation results, health scores, and AI recommendations, using icons and visual cues for quick interpretation.

**Technologies & Components:**
- React.js: Frontend framework for rendering claim results and recommendations.
- State Management: Minimal state handling using React Context or Zustand to manage validation data.
- Tailwind CSS / Material UI: Simple styling and icon integration for visual representation of validation outcomes.
- Axios / Fetch API: Fetch validation results, health scores, and AI recommendations from backend microservices.
- Icon Libraries: Material Icons / Font Awesome for visually indicating claim status, risk levels, and alerts.
- Lightweight Visualization: Optional use of small charts or progress bars to show health score or claim risk without a full dashboard.

**Notes:**
The frontend focuses on clarity and speed, prioritizing concise display of results over complex interactions.
Designed to integrate seamlessly with the backend API responses, displaying icons, text, and simple visual indicators for each claim.

### External Integrations

**Purpose:** Access external payer, CMS, and reference data sources for validation.

**Technologies & Components:**
- CMS NCCI & LCD Datasets: Quarterly downloads, ingested via ETL pipelines.
- External APIs: Payer-specific APIs for validation, coverage checks, and updates.
- AWS S3: Storage for bulk Excel/CSV reference data and AI model artifacts.
- AWS Glue / Lambda: ETL orchestration for ingesting and transforming external data.

### Infrastructure

**Purpose:**
Provide scalable, reliable, and fault-tolerant cloud infrastructure to support high-throughput claim processing and AI-driven validation.

**Technologies & Components:**
- Amazon VPC: Isolated network for backend services, databases, and caches.
- Amazon EC2 / Auto Scaling Groups: Compute instances for backend microservices, with horizontal scaling based on traffic.
- Amazon RDS (PostgreSQL): Managed relational database with read replicas for high availability.
- Amazon ElastiCache (Redis): In-memory caching for low-latency query results.
- AWS Lambda & EventBridge: Serverless compute and event-driven orchestration for asynchronous processing.
- Amazon S3: Persistent storage for static files, reference data, and AI-related assets.
- AWS CloudWatch: Logging, monitoring, and alerting for all services.
- AWS IAM: Fine-grained access control for services, APIs, and data sources.
- AWS CloudFormation / CDK: Infrastructure as Code for reproducible deployments.
- Amazon SageMaker Endpoints (Inference Only): Used to send AI prompts with input data and receive claim health score predictions or recommendations; no model training occurs.
- Amazon API Gateway: Securely expose microservice APIs to the frontend and external integrations.

**Notes:**
The AI engine uses SageMaker endpoints for inference only; all models are pre-trained and hosted.
Infrastructure is designed for low-latency, high-throughput processing of claims with automated scaling and fault tolerance.

---

## 6. API Specifications

### Kaizen History Lookup API

**Purpose:** Fetch historical denial/error data for given CPT codes to support validation and AI scoring.

**Endpoint:** `/api/kaizen-lookup`

**Method:** POST

**Input:**
```json
{
  "cpt_codes": ["99203", "90662"]
}
```

**Output:**
```json
{
  "results": [
    {
      "claim_id": "C12345",
      "cpt_codes": ["99203"],
      "icd_codes": ["M17.0"],
      "rejection_code": "D23",
      "cause_of_denial": "Bundled procedure",
      "insurance": "Medicare",
      "action_taken": "Adjusted modifier",
      "staff_comments": "Previous similar claim denied",
      "frequency_count": 5
    },
    {
      "claim_id": "C12346",
      "cpt_codes": ["90662"],
      "icd_codes": ["J07.1"],
      "rejection_code": "D10",
      "cause_of_denial": "Incorrect code combination",
      "insurance": "Medicare",
      "action_taken": "Corrected CPT code",
      "staff_comments": "Denied in past submission",
      "frequency_count": 3
    }
  ]
}
```

### NCCI Validation API

**Purpose:** Validate CPT code combinations against NCCI rules to detect conflicts or bundling issues.

**Endpoint:** `/api/ncci-validation`

**Method:** POST

**Input:**
```json
{
  "cpt_codes": ["99203", "90662"],
  "modifiers": ["25"]
}
```

**Output:**
```json
{
  "validation_results": [
    {
      "cpt_primary": "99203",
      "cpt_secondary": "90662",
      "modifier": "25",
      "edit_flag": "1",
      "edit_rationale": "Mutually exclusive procedure",
      "status": "Fail"
    }
  ]
}
```

### LCD Validation API

**Purpose:** Ensure CPT/ICD codes meet regional coverage (LCD) requirements.

**Endpoint:** `/api/lcd-validation`

**Method:** POST

**Input:**
```json
{
  "cpt_codes": ["29877"],
  "icd_codes": ["M17.0"],
  "state": "AK",
  "payer": "Medicare"
}
```

**Output:**
```json
{
  "validation_results": [
    {
      "cpt_code": "29877",
      "icd_codes": ["M17.0", "M17.1"],
      "state": "AK",
      "contractor_id": 139,
      "coverage_status": "Covered",
      "notes": "Region-specific coverage confirmed"
    }
  ]
}
```

### Global AI Validation API

**Purpose:** Perform AI-driven claim assessment using historical and rule-based validations.

**Endpoint:** `/api/global-ai-validation`

**Method:** POST

**Input:**
```json
{
  "claim_id": "C12345",
  "cpt_codes": ["99203", "90662"],
  "icd_codes": ["M17.0"],
  "modifiers": ["25"],
  "kaizen_results": [...],
  "ncci_results": [...],
  "lcd_results": [...],
  "patient_info": {
    "age": 45,
    "gender": "Female"
  }
}
```

**Output:**
```json
{
  "claim_id": "C12345",
  "risk_score": 78,
  "ai_recommendations": [
    "Consider adding modifier 59",
    "Review bundled CPT code 99203/90662"
  ],
  "validation_summary": {
    "kaizen": "Fail",
    "ncci": "Fail",
    "lcd": "Pass"
  }
}
```

### AI Summary & Health Score API

**Purpose:** Consolidate all validation results and provide an overall claim health score with actionable insights.

**Endpoint:** `/api/ai-summary`

**Method:** GET or POST

**Input:**
```json
{
  "claim_id": "C12345"
}
```

**Output:**
```json
{
  "claim_id": "C12345",
  "health_score": 82,
  "status": "Medium Risk",
  "ai_recommendations": [
    "Add modifier 59 for CPT 99203",
    "Double-check ICD code pairing"
  ],
  "validation_breakdown": {
    "kaizen": {...},
    "ncci": {...},
    "lcd": {...},
    "global_ai": {...}
  }
}
```

### Human Override Exception API

**Purpose:** Handle human expert overrides when AI validation conflicts with expert judgment.

**Endpoint:** `/api/human-override`

**Method:** POST

**Input:**
```json
{
  "claim_id": "C78901",
  "validation_step": "global_ai_validation",
  "ai_recommendation": "Deny - High risk of denial",
  "human_override_decision": "Approve - Valid medical necessity",
  "override_reason": "Patient has documented medical history supporting procedure",
  "reviewed_by": "user_12345",
  "confidence_level": 9,
  "supporting_documentation": ["medical_records_001.pdf", "physician_notes_002.pdf"]
}
```

**Output:**
```json
{
  "exception_id": "EXC_001234",
  "claim_id": "C78901",
  "status": "Override Applied",
  "final_decision": "Approve - Valid medical necessity",
  "override_details": {
    "ai_recommendation": "Deny - High risk of denial",
    "human_decision": "Approve - Valid medical necessity",
    "override_reason": "Patient has documented medical history supporting procedure",
    "reviewed_by": "Dr. Smith (ID: user_12345)",
    "confidence_level": 9,
    "override_timestamp": "2024-01-15T10:30:00Z"
  },
  "learning_impact": "Override pattern will be incorporated into AI model training"
}
```

### Pre-Finalization Check API

**Purpose:** Perform final validation check against stored human overrides before claim finalization.

**Endpoint:** `/api/pre-finalization-check`

**Method:** POST

**Input:**
```json
{
  "claim_id": "C78901",
  "cpt_codes": ["99213", "99214"],
  "icd_codes": ["Z23", "J10.1"],
  "modifiers": ["25"],
  "patient_state": "AK",
  "insurance": "Medicare"
}
```

**Output:**
```json
{
  "claim_id": "C78901",
  "pre_finalization_status": "Override Applied",
  "final_decision": "Approve",
  "override_applied": {
    "exception_id": "EXC_001234",
    "override_reason": "Similar case approved by Dr. Smith on 2024-01-10",
    "confidence_level": 9,
    "applied_timestamp": "2024-01-15T10:35:00Z"
  },
  "validation_summary": {
    "ai_recommendation": "Deny",
    "human_override": "Approve",
    "final_status": "Approve"
  }
}
```

### Error Handling & Exception Management

- APIs return structured error responses with HTTP status codes (4xx for client errors, 5xx for server errors).
- Failed requests trigger retries where appropriate, with exponential backoff for transient errors.
- Invalid inputs are validated with descriptive error messages to the caller.
- All errors are logged in CloudWatch; critical failures trigger notifications to the development/operations team via SNS.

---

## 7. Non-Functional Requirements (NFRs)

- **Performance:** The system is designed to process 100 claims per second with a median latency under 50ms and P95 under 100ms.
- **Scalability:** Microservices and AWS infrastructure can scale horizontally via Auto Scaling Groups, Lambda concurrency, and Redis cluster scaling.
- **Availability / Uptime:** Target uptime of 99.9% across backend services and databases, leveraging RDS Multi-AZ, ElastiCache replication, and load balancers.
- **Reliability / Fault Tolerance:** Critical services deploy in multiple availability zones; failure of one instance does not impact overall system availability.
- **Maintainability / Logging and Monitoring:** Centralized logging using CloudWatch, structured logs for all services, automated alerts for errors and high-latency events.

---

## 8. Development Phase / Milestones

### Phase 1: Requirements Analysis & Planning
**Timeline:** Week 1–2

**Activities:**
- Gather detailed functional and non-functional requirements.
- Finalize core features: Kaizen History Lookup, NCCI, LCD, Global AI Validation, AI Summary & Health Score.
- Define data requirements, data sources, and validation rules.
- Identify technology stack, AWS services, and integration points.

**Deliverables:**
- Detailed requirement specification document.
- Initial system architecture diagram.
- Data mapping and input/output schema for APIs.

### Phase 2: Backend Microservices Development
**Timeline:** Week 3–6

**Activities:**
- Implement Kaizen History Lookup Service with PostgreSQL and Redis caching.
- Build NCCI Validation Engine with ETL pipeline for CMS NCCI data.
- Develop LCD Validation Module with regional coverage rules and ETL process.
- Create Global AI Validation Service to integrate prior validation results and send prompts to the AI engine.
- Implement AI Summary & Health Score Service to consolidate results and generate risk scoring.

**Deliverables:**
- Fully functional backend microservices.
- Database schemas and caching layer implemented.
- API endpoints exposed with input/output validation.

### Phase 3: Frontend Development
**Timeline:** Week 5–7 (parallel with backend)

**Activities:**
- Implement lightweight frontend interface using React.js.
- Integrate with backend APIs to display claim validation results.
- Add icons and visual cues for health score, risk levels, and recommendations.
- Ensure fast rendering and low-latency response using cached results.

**Deliverables:**
- Interactive frontend showing claim results and AI recommendations.
- Tested API integration with backend services.

### Phase 4: External Integrations & ETL Pipelines
**Timeline:** Week 6–8

**Activities:**
- Ingest CMS NCCI datasets and LCD Excel files via ETL pipelines (Python/pandas).
- Set up automated quarterly updates for NCCI and LCD datasets.
- Integrate external payer APIs as required.

**Deliverables:**
- Fully operational ETL pipelines.
- External data ingestion and integration validated.

### Phase 5: Testing & Validation
**Timeline:** Week 7–9

**Activities:**
- Unit testing for all backend services and API endpoints.
- Integration testing between services (Kaizen → NCCI → LCD → AI Validation).
- Performance and load testing to ensure processing of 100 claims per second.
- Validation of health score calculations and AI recommendations.

**Deliverables:**
- Test reports with coverage metrics.
- Performance benchmark results.
- Bug fixes and optimization logs.

### Phase 6: Deployment & Monitoring
**Timeline:** Week 9–10

**Activities:**
- Deploy backend and frontend on AWS Cloud infrastructure.
- Set up monitoring and alerting via AWS CloudWatch.
- Configure auto-scaling for EC2 instances and caching layers.
- Final user acceptance testing (UAT) with sample claims.

**Deliverables:**
- Production-ready environment with live endpoints.
- Monitoring dashboards and alerts configured.
- UAT sign-off and go-live readiness.

### Phase 7: Maintenance & Iterative Improvements
**Timeline:** Ongoing after Week 10

**Activities:**
- Monitor system performance and error rates.
- Update AI models (if required) or adjust prompts for accuracy.
- Apply quarterly updates for NCCI/LCD datasets.
- Implement new features or refinements based on user feedback.

**Deliverables:**
- Regular system health reports.
- Updated documentation for changes and improvements.
- Continuous optimization of claim validation performance.

---

## 9. Testing and Validation Approach

Our commitment to quality assurance is central throughout the development lifecycle of the AI-driven Claim Scrubber. A multi-layered testing strategy will be executed to ensure reliability, accuracy, and performance across all modules.

### QA Testing
Before each major delivery milestone, comprehensive QA testing will be performed, covering:

**Functional Testing:**
- Validate each API (Kaizen, NCCI, LCD, Global AI, AI Summary) with expected inputs and outputs.
- Ensure proper integration between services and correct aggregation of validation results.
- Verify AI-driven recommendations and health score calculations align with input data.

**Performance Testing:**
- Measure response times for individual APIs and end-to-end claim processing.
- Confirm system can handle 100 claims per second with sub-50ms median latency.
- Test caching efficiency and database load under high concurrency.

**Security Testing:**
- Verify authentication, authorization, and secure data transmission across APIs.
- Ensure sensitive patient and claim data are encrypted at rest and in transit.

**Usability & UI Validation:**
- Confirm clear representation of validation results, risk levels, and AI recommendations.
- Validate proper iconography and minimal interface design for clarity and rapid interpretation.

### Integration Testing
- Test the complete data flow across modules: Kaizen Lookup → NCCI → LCD → Global AI → AI Summary.
- Ensure consistency of intermediate results and health score aggregation.
- Validate ETL pipelines for NCCI and LCD datasets, including quarterly updates.

### AI Validation Testing
- Confirm that AI recommendations are logical, actionable, and aligned with historical patterns.
- Validate that the health score (0–100) correctly reflects risk based on input data and prior validation results.
- Perform edge-case testing with unusual CPT/ICD combinations to ensure robust AI inference.

### User Acceptance Testing (UAT)
After internal QA and integration testing:
- Key stakeholders (billing staff, claims analysts, compliance officers) will validate the system with real-world claim data.
- UAT will verify that the system meets business requirements and improves operational efficiency.
- Feedback from UAT will be documented and addressed prior to release.

### Continuous Monitoring and Validation
- Post-deployment, all services will be monitored using AWS CloudWatch for error rates, latency, and throughput.
- Redis and database caches will be monitored for performance optimization.
- AI inference logs will be analyzed periodically to maintain accuracy and reliability of recommendations.

---

## 10. Security Considerations

### Data Security
- PostgreSQL, Redis, and S3 buckets are encrypted using AES-256 with AWS KMS-managed keys.
- All API communications and frontend-backend interactions occur over HTTPS/TLS.
- AI prompt data and responses are transmitted securely, minimizing exposure of sensitive patient information.

### Access Control
- AWS IAM policies provide fine-grained permissions for microservices, Lambda functions, S3 storage, and RDS instances.
- Role-based access control (RBAC) restricts access to claim data and AI recommendations based on user roles (billing staff, admins).
- API endpoints are protected using JWT tokens or API keys.

### Frontend Security
- Input validation is applied even for minimal UI components to prevent injection attacks.
- Icon-based displays and result rendering avoid exposure of raw data structures.

### Audit and Logging
- CloudWatch and application logs record all API requests, AI calls, and validation outcomes.
- Complete audit trails track access, modifications, and administrative actions.

### AI / Inference Security
- Only pre-approved, structured prompts are sent to AI endpoints.
- Logs from AI inference services avoid sensitive patient information.
- Access to AI endpoints is controlled via IAM roles and permissions.

### Security Testing
- Penetration testing evaluates APIs and backend services.
- Security validation is incorporated into QA cycles, including authentication, authorization, and data protection.
- Continuous monitoring identifies unusual access patterns or potential breaches.

---

## 11. Compliance & Regulatory Considerations

- **HIPAA / PHI Handling:** All claim and patient data is treated as Protected Health Information (PHI). Data at rest and in transit is encrypted. Access is restricted via RBAC and IAM policies.
- **Data Retention & Privacy:** Claim and validation data follow retention policies per regulatory requirements; historical data is anonymized where appropriate.
- **Audit & Traceability:** All actions, API calls, and data access events are logged; audit trails provide traceability for compliance reviews.
