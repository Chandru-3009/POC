# Software Requirements Specification
## AI-Driven Claim Scrubber System

---

## 1. Introduction

### 1.1 Purpose
The purpose of the AI-Driven Claim Scrubber system is to establish a unified platform for healthcare claim validation that ensures accuracy, compliance, and efficiency across the entire claim lifecycle.

The system is designed to:
- Provide real-time claim validation across multiple dimensions, including historical denial analysis, NCCI compliance, LCD rules, and AI-driven global validation.
- Enhance claim accuracy and first-pass acceptance rates, thereby reducing denials and improving reimbursement outcomes.
- Deliver high-performance processing capable of handling large claim volumes with low latency.
- Generate intelligent health scores and recommendations based on AI-driven insights.
- Consolidate multiple validation functions into a single integrated pipeline accessible through APIs and a modern user interface.
- Ensure scalability, reliability, and adaptability to support future growth and evolving regulatory requirements.

### 1.2 Scope
The AI-Driven Claim Scrubber system provides a multi-layered validation process to ensure claims are accurate, compliant, and optimized for acceptance before submission to payers.

#### In-Scope Functions
The system will:
- **Kaizen History Lookup** – Use CPT codes from the submitted claim to query the Kaizen PostgreSQL database and retrieve historical denial and rejection data, including payer-specific patterns and outcomes.
- **NCCI Validation** – Verify CPT code and modifier combinations against CMS National Correct Coding Initiative (NCCI) datasets.
- **LCD Validation** – Validate CPT/HCPCS and ICD codes against Local Coverage Determination (LCD) rules based on patient location and CMS contractor requirements.
- **Global Validation** – Combine the outputs of Kaizen, NCCI, and LCD validations and feed them into an AI model through a structured prompt-based input/output mechanism. The AI generates:
  - A health score representing overall claim quality.
  - A risk assessment identifying potential issues.
  - Recommended corrective actions for claim improvement.
- **AI Summary** – Provide a consolidated and structured report of all validation results, highlighting errors, warnings, health score, and AI recommendations before claim submission.

#### Data Considerations
**Inputs:**
- Claim data: CPT codes, ICD codes, modifiers, patient attributes (e.g., state).
- Validation results: Outputs from Kaizen History Lookup, NCCI Validation, and LCD Validation.
- AI Input: Aggregated results from rule-based validations, structured into a prompt for the AI model.

**Reference Data:**
- Kaizen DB: Historical claim outcomes linked to CPT codes.
- CMS NCCI Dataset: Coding and modifier compliance rules.
- CMS LCD Dataset: Regional coverage requirements.
- AI Knowledge Source: Model reasoning capabilities with access to global patterns, enabling identification of possible error combinations not explicitly defined in Kaizen/NCCI/LCD datasets.

**Outputs:**
- Rule-based validation results (Kaizen, NCCI, LCD).
- AI-generated insights, including:
  - Claim health score (overall quality measure).
  - Risk assessment (probability of denial or rejection).
  - Predicted error combinations beyond existing rule datasets.
  - Recommended corrective actions to improve claim acceptance.
- Final consolidated AI Summary combining both rule-based and AI-driven results.

### 1.3 Definitions, Acronyms, Abbreviations
- **CPT** – Current Procedural Terminology
- **ICD** – International Classification of Diseases
- **HCPCS** – Healthcare Common Procedure Coding System
- **NCCI** – National Correct Coding Initiative
- **LCD** – Local Coverage Determination
- **CMS** – Centers for Medicare & Medicaid Services

### 1.4 References
- CMS NCCI datasets
- CMS LCD guidelines
- Kaizen PostgreSQL database schema

---

## 2. Overall Description

### 2.1 Product Perspective
The AI-Driven Claim Scrubber functions as an integrated validation engine within the broader claims processing ecosystem. It is not a standalone system but a modular component designed to plug into the existing claims application workflow.

**Integration Point:**
- Sits between the claim intake module and the claim submission module.
- Receives claim data (CPT, ICD, modifiers, patient demographics, payer) before submission to external payers.
- Returns validation outcomes in real time, allowing corrective actions prior to claim submission.

**System Role:**
- Acts as an intelligent validation layer, applying both rule-based checks (Kaizen history, NCCI, LCD) and AI-driven analysis.
- Provides consolidated results in the form of an AI Summary, including validation errors, warnings, risk scores, and recommendations.
- Reduces the dependency on multiple disconnected rule engines by unifying them into a single processing pipeline.

**External Interfaces:**
- Kaizen Frontend: Displays validation results and recommendations to claim processors via the existing application interface.
- Databases: Interacts with Kaizen DB, CMS NCCI dataset, and LCD dataset for rule-based validations.
- AI Engine: Communicates with AI services (prompt-based inference) for global validation and intelligent error prediction.

**Operational Perspective:**
- Functions as a real-time service capable of validating claims at scale.
- Designed for low-latency performance (targeting 100 claims per second).
- Supports future extensibility, enabling integration of additional validation modules or AI models without disrupting existing workflows.

### 2.2 Product Functions (High-Level)
- Lookup historical denials to identify patterns.
- Validate coding compliance against NCCI.
- Validate coverage compliance against LCD rules.
- Perform AI-based global validation and provide a health/risk score.

### 2.3 User Classes and Characteristics
- **Claims Processors** – Receive validated claim outputs and AI Summary generated by the system.
- **Administrators** – manage rules, configurations.
- **System Integrations** – External systems invoke validation services for automated processing.

### 2.4 Operating Environment
**Backend Services:**
- Implemented as serverless microservices using AWS Lambda (Node.js runtime).
- Exposed through Amazon API Gateway for request routing and scaling.
- Stateless execution ensures automatic scaling and fault tolerance.

**Database:**
- Amazon RDS (PostgreSQL) for claims and Kaizen historical data.
- Connection pooling handled through RDS Proxy to optimize Lambda-to-database connections.
- Accessed via Prisma ORM for efficient queries.

**Caching Layer:**
- Amazon ElastiCache (Redis) for low-latency access to frequently used validation data.

**APIs:**
- RESTful JSON APIs exposed via API Gateway.
- Secured using OAuth 2.0 / JWT and AWS IAM policies.

**AI Engine:**
- Prompt-based AI validation through Amazon SageMaker endpoints or integrated LLM APIs.
- Aggregates outputs from Kaizen, NCCI, and LCD checks for global validation.

### 2.5 Dependencies
**CMS Datasets (NCCI & LCD)**
- Requires access to the most recent CMS National Correct Coding Initiative (NCCI) edits and Local Coverage Determination (LCD) datasets.
- Updates must be ingested periodically (monthly or quarterly) into the system's validation layer to ensure compliance with current coding rules.
- Any delay in updates can result in inaccurate validation outcomes.

**Kaizen Database (Historical Data)**
- Depends on the availability and integrity of historical denial and rejection data stored in the Kaizen PostgreSQL database.
- The system uses CPT-driven lookups from this dataset to identify prior denial/rejection patterns.
- Requires continuous synchronization with claim outcomes to remain effective.

**AI Model for Global Validation**
- Relies on a pre-trained AI model that consumes validation outputs (Kaizen, NCCI, LCD) along with claim attributes.
- The model must be hosted and accessible via an inference endpoint (e.g., AWS SageMaker).
- Requires version control and retraining capabilities for ongoing improvements in accuracy.

**Infrastructure & Services**
- Availability of AWS Lambda, API Gateway, RDS (PostgreSQL), and ElastiCache (Redis) for backend operation.
- Proper IAM policies and secure VPC networking are required for integration.

---

## 3. System Features (Functional Requirements)

### 3.1 Kaizen History Lookup
**Objective:**
Utilize historical denial and rejection data from the Kaizen PostgreSQL database to identify potential risks in new claims.

**Inputs:**
- CPT codes from the claim
- Patient demographic details
- Payer information

**Process:**
- Query Kaizen DB for prior claims matching CPT, payer, and patient attributes.
- Retrieve denial reasons, rejection codes, and payer-specific outcomes.
- Analyze frequency and patterns of denials for similar claims.

**Outputs:**
- Prior denial/rejection patterns.
- Risk warnings highlighting CPT-payer combinations prone to denials.
- Contextual insights for downstream validation modules.

### 3.2 NCCI Validation
**Objective:**
Validate CPT and modifier combinations against the CMS National Correct Coding Initiative (NCCI) rules to ensure coding compliance.

**Inputs:**
- CPT codes
- Modifiers

**Process:**
- Match submitted CPT-modifier combinations with NCCI edit tables.
- Identify invalid or restricted pairings.
- Flag conflicts requiring code or modifier adjustments.

**Outputs:**
- Compliance result (valid / invalid).
- Error codes for failed validations.
- Recommended corrective actions.

### 3.3 LCD Validation
**Objective:**
Verify coverage compliance by validating CPT/HCPCS and ICD codes against Local Coverage Determination (LCD) rules based on patient state and CMS contractor guidelines.

**Inputs:**
- CPT/HCPCS codes
- ICD diagnosis codes
- Patient state
- Payer information

**Process:**
- Cross-reference submitted claim with the applicable LCD dataset.
- Evaluate whether diagnosis-procedure combinations meet coverage criteria.
- Apply state-specific and contractor-specific rules.

**Outputs:**
- Coverage validation status (covered / not covered).
- Error and warning messages.
- Guidance on required ICD codes or CPT adjustments.

### 3.4 Global Validation
**Objective:**
Deliver a comprehensive AI-driven validation by integrating outputs from Kaizen, NCCI, and LCD checks with claim attributes.

**Inputs:**
- CPT codes
- ICD diagnosis codes
- Modifiers
- Kaizen history results
- NCCI validation results
- LCD validation results

**Process:**
- Aggregate results from all prior validation modules.
- Pass structured inputs to the AI inference model via prompt-based requests.
- AI evaluates historical patterns, coding compliance, and coverage rules collectively.
- Predict claim risk and recommend corrective actions.

**Outputs:**
- Final claim health score.
- Comprehensive risk assessment.
- Consolidated AI Summary report with validation outcomes and recommendations.

---

## 4. External Interface Requirements

- **User Interface:** Dashboard to display validation results.
- **APIs:** REST APIs to receive claim data and return validation output.
- **External Data Sources:** CMS NCCI & LCD datasets, Kaizen DB.

---

## 5. Non-Functional Requirements (NFRs)

- **Performance:** Validation requests must execute with low latency to support real-time claim workflows.
- **Scalability:** The system should dynamically scale to handle varying claim submission volumes without performance degradation.
- **Availability:** The platform should remain continuously accessible, with resilience measures to minimize downtime and disruptions.
- **Reliability:** Designed with fault-tolerant mechanisms, ensuring consistent operation and automatic recovery in case of failures.
- **Security:** Enforces compliance with healthcare data protection standards (e.g., HIPAA), using encryption for both data in transit and data at rest.
- **Maintainability:** Provides configurable rule updates, comprehensive logging, monitoring, and structured error management to simplify maintenance.

---

## 6. Use Cases

### Use Case 1: Validate a Claim
**Actors:**
- API Consumer (System Integration) – External claim processing systems invoking validation services via API.
- Claims Processor – May review validation results through the dashboard if manual oversight is enabled, though claims can also be validated and processed automatically.

**Pre-condition:**
- Valid claim data is available, including CPT, ICD, modifiers, patient attributes, and payer details.
- External systems or users have appropriate authentication to access validation services.

**Steps:**
1. Claim data is submitted through the API or user interface.
2. The system performs validations in sequence:
   - Kaizen History Lookup
   - NCCI Validation
   - LCD Validation
   - Global AI-driven Validation
3. The system consolidates results into an AI Summary Report, including health score, risk assessment, and recommendations.
4. Results are returned to the calling API or displayed on the dashboard.

**Post-condition:**
- API consumer system receives structured validation results for automated workflows.
- Where configured, Claims Processor can access results via the dashboard for review.

---

## 7. Data Requirements

The validation system depends on multiple structured datasets, each serving a specific role in ensuring accurate and compliant claim validation.

### 7.1 Kaizen Data
- **Source:** Internal PostgreSQL database.
- **Purpose:** Provides historical claim outcomes and denial reasons for identifying prior rejection patterns.
- **Usage:** Queried to detect risks and improve accuracy in claim assessments.

### 7.2 NCCI Data
- **Source:** CMS-published National Correct Coding Initiative (NCCI) datasets.
- **Purpose:** Ensures compliance with coding standards by validating code combinations and modifier rules.
- **Usage:** Validates procedure code pairings and flags incorrect or non-compliant claims.

### 7.3 LCD Data
- **Source:** CMS Local Coverage Determination (LCD) rules.
- **Purpose:** Verifies coverage eligibility based on state-specific and contractor-specific policies.
- **Usage:** Confirms whether CPT/HCPCS and ICD combinations are covered in the claim's geographic and payer context.

### 7.4 Global Validation Data
- **Source:** AI model integrating outputs from Kaizen, NCCI, and LCD checks.
- **Purpose:** Provides consolidated claim assessment with health scoring, risk categorization, and corrective recommendations.
- **Usage:** Generates the AI Summary, which delivers the final validation outcome with actionable insights.

---

## 8. Constraints

- **Regulatory Compliance** – All validations must strictly adhere to CMS rules and published coding/coverage guidelines.
- **Data Privacy & Security** – The system must maintain HIPAA compliance for all Protected Health Information (PHI).
- **Dataset Currency** – Validation accuracy depends on regular updates of CMS datasets (NCCI and LCD).
- **Integration Dependency** – System operation requires reliable access to the Kaizen database and external CMS data sources.

---

## 9. Appendices

### 9.1 Glossary
- **CPT (Current Procedural Terminology)** – Standardized codes used to describe medical, surgical, and diagnostic services.
- **ICD (International Classification of Diseases)** – Codes used to classify and report diagnoses and medical conditions.
- **LCD (Local Coverage Determination)** – Regional coverage rules issued by CMS contractors that specify when a service is considered covered.
- **NCCI (National Correct Coding Initiative)** – CMS initiative that defines coding rules to prevent improper payments for certain CPT/HCPCS code combinations.

### 9.2 Sample Validation Report (AI Summary Format)
- **Claim ID** – Unique identifier of the claim.
- **Validation Results** – Consolidated outcomes from Kaizen, NCCI, and LCD checks.
- **Health Score** – AI-generated numeric score indicating overall claim quality.
- **Risk Assessment** – Categorized risk (e.g., Low, Medium, High) based on combined validations.
- **Recommendations** – Suggested corrective actions for identified errors or warnings.
- **Summary** – Brief overview of validation results, highlighting errors, warnings, and passes.
