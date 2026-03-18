# AI-Powered Claim Scrubber - Software Specification Document

**Kaizen Health** | **Version 1.0** | **Date: September 2025**

## Table of Contents
1. [System Overview](#system-overview)
2. [Functional Requirements](#functional-requirements)
3. [System Architecture](#system-architecture)
4. [API Specifications](#api-specifications)
5. [Database Schema](#database-schema)
6. [Component Specifications](#component-specifications)
7. [Development Standards](#development-standards)
8. [Testing Requirements](#testing-requirements)
9. [Deployment Specifications](#deployment-specifications)

## System Overview

### Purpose
The AI-Powered Claim Scrubber is a real-time healthcare claim validation system that processes insurance claims through multiple validation layers to reduce denials and improve first-pass acceptance rates.

### Key Performance Targets
- **Throughput**: 100 claims per second
- **Latency**: <50ms median, <100ms P95
- **Availability**: 99.9% uptime
- **Cache Hit Rate**: ≥90% via Redis

### Technology Stack
- **Backend**: Node.js + Fastify, Prisma ORM, PostgreSQL, Redis
- **Frontend**: React.js, Tailwind CSS, Material UI
- **AI/ML**: Python, AWS SageMaker (inference only)
- **Infrastructure**: AWS (ECS, RDS, ElastiCache, S3, Lambda)

## Functional Requirements

### Core Modules

#### 1. Kaizen History Lookup Service
**Purpose**: Retrieve historical denial patterns for CPT codes

**Input**:
```json
{
  "cpt_codes": ["99213", "84443"]
}
```

**Output**:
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

#### 2. NCCI Validation Engine
**Purpose**: Validate CPT code combinations against CMS NCCI rules

**Input**:
```json
{
  "cpt_codes": ["99213", "99214"],
  "modifiers": ["59"]
}
```

**Output**:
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

#### 3. LCD Validation Module
**Purpose**: Validate CPT/ICD codes against Local Coverage Determinations

**Input**:
```json
{
  "cpt_codes": ["29877"],
  "icd_codes": ["M17.0"],
  "patient_state": "AK"
}
```

**Output**:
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

#### 4. Global AI Validation Engine
**Purpose**: Comprehensive AI-driven claim assessment

**Input**: Aggregated data from all previous validation steps

**Output**:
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

#### 5. AI Summary & Health Score Service
**Purpose**: Consolidated claim assessment with actionable recommendations

**Output**:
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

## System Architecture

### Microservices Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Frontend │    │   API Gateway   │    │   Load Balancer │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Kaizen History  │    │   NCCI Engine   │    │   LCD Module    │
│    Service      │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Global AI       │    │   AI Summary    │    │   Redis Cache   │
│   Engine        │    │   Service       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   PostgreSQL    │
                    │   Database      │
                    └─────────────────┘
```

### Data Flow
1. **Claim Input** → Frontend receives claim data
2. **Validation Pipeline** → Sequential processing through all validation modules
3. **AI Processing** → Global AI engine analyzes aggregated results
4. **Summary Generation** → Final health score and recommendations
5. **Response** → Structured JSON response to frontend

## API Specifications

### Base URL
```
https://api.kaizenhealth.com/v1
```

### Authentication
- **Method**: JWT Bearer Token
- **Header**: `Authorization: Bearer <token>`
- **Token Expiry**: 24 hours

### Endpoints

#### 1. Kaizen History Lookup
```http
POST /api/kaizen-lookup
Content-Type: application/json

{
  "cpt_codes": ["99203", "90662"]
}
```

#### 2. NCCI Validation
```http
POST /api/ncci-validation
Content-Type: application/json

{
  "cpt_codes": ["99203", "90662"],
  "modifiers": ["25"]
}
```

#### 3. LCD Validation
```http
POST /api/lcd-validation
Content-Type: application/json

{
  "cpt_codes": ["29877"],
  "icd_codes": ["M17.0"],
  "state": "AK",
  "payer": "Medicare"
}
```

#### 4. Global AI Validation
```http
POST /api/global-ai-validation
Content-Type: application/json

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

#### 5. AI Summary
```http
GET /api/ai-summary/{claim_id}
```

### Error Handling
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid CPT code format",
    "details": "CPT codes must be 5 digits",
    "timestamp": "2025-09-22T10:30:00Z"
  }
}
```

## Database Schema

### Core Tables

#### Claims Table
```sql
CREATE TABLE claims (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id VARCHAR(50) UNIQUE NOT NULL,
    patient_id VARCHAR(50),
    cpt_codes JSONB NOT NULL,
    icd_codes JSONB,
    modifiers JSONB,
    patient_state VARCHAR(2),
    insurance VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Validation Results Table
```sql
CREATE TABLE validation_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id VARCHAR(50) REFERENCES claims(claim_id),
    validation_step VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    result_data JSONB NOT NULL,
    risk_score INTEGER,
    ai_recommendation TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### NCCI Rules Table
```sql
CREATE TABLE ncci_rules (
    id SERIAL PRIMARY KEY,
    cpt_primary VARCHAR(10) NOT NULL,
    cpt_secondary VARCHAR(10) NOT NULL,
    modifier VARCHAR(10),
    edit_flag VARCHAR(5) NOT NULL,
    edit_rationale TEXT,
    effective_date DATE,
    termination_date DATE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### LCD Coverage Table
```sql
CREATE TABLE lcd_coverage (
    id SERIAL PRIMARY KEY,
    article_id INTEGER NOT NULL,
    cpt_code VARCHAR(10) NOT NULL,
    icd_codes JSONB,
    state_id INTEGER,
    contractor_id INTEGER,
    coverage_status VARCHAR(20) NOT NULL,
    effective_date DATE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## Component Specifications

### Backend Services

#### 1. Kaizen History Service
```typescript
interface KaizenHistoryService {
  lookupHistory(cptCodes: string[]): Promise<HistoryResult[]>;
  cacheResult(key: string, data: any, ttl: number): Promise<void>;
  getCachedResult(key: string): Promise<any>;
}

interface HistoryResult {
  claim_id: string;
  cpt_codes: string[];
  rejection_code: string;
  cause_of_denial: string;
  insurance: string;
  action_taken: string;
  staff_comments: string;
  frequency_count: number;
}
```

#### 2. NCCI Validation Service
```typescript
interface NCCIValidationService {
  validateCombination(cptCodes: string[], modifiers: string[]): Promise<ValidationResult>;
  loadNCCIRules(): Promise<void>;
  updateRulesFromCMS(): Promise<void>;
}

interface ValidationResult {
  cpt_primary: string;
  cpt_secondary: string;
  modifier: string;
  edit_flag: string;
  edit_rationale: string;
  status: 'Pass' | 'Fail' | 'Warning';
}
```

#### 3. LCD Validation Service
```typescript
interface LCDValidationService {
  validateCoverage(cptCodes: string[], icdCodes: string[], state: string): Promise<CoverageResult[]>;
  loadLCDRules(): Promise<void>;
  updateRulesFromCMS(): Promise<void>;
}

interface CoverageResult {
  cpt_code: string;
  icd_codes: string[];
  state: string;
  contractor_id: number;
  coverage_status: 'Covered' | 'Not Covered' | 'Conditional';
  notes: string;
}
```

#### 4. Global AI Service
```typescript
interface GlobalAIService {
  processClaim(claimData: ClaimData): Promise<AIValidationResult>;
  calculateRiskScore(validationResults: ValidationResults): Promise<number>;
  generateRecommendations(claimData: ClaimData): Promise<string[]>;
}

interface AIValidationResult {
  claim_id: string;
  risk_score: number;
  ai_recommendations: string[];
  validation_summary: {
    kaizen: string;
    ncci: string;
    lcd: string;
  };
}
```

### Frontend Components

#### 1. Claim Input Component
```typescript
interface ClaimInputProps {
  onSubmit: (claimData: ClaimData) => void;
  loading: boolean;
}

interface ClaimData {
  claim_id: string;
  cpt_codes: string[];
  icd_codes: string[];
  modifiers: string[];
  patient_state: string;
  insurance: string;
}
```

#### 2. Validation Results Component
```typescript
interface ValidationResultsProps {
  results: ValidationResult[];
  healthScore: number;
  recommendations: string[];
}

interface ValidationResult {
  step: string;
  status: 'Pass' | 'Fail' | 'Warning';
  details: any;
  icon: string;
}
```

## Development Standards

### Code Standards
- **Language**: TypeScript for all backend services
- **Linting**: ESLint with TypeScript rules
- **Formatting**: Prettier with 2-space indentation
- **Testing**: Jest for unit tests, Supertest for API tests
- **Documentation**: JSDoc for all public methods

### Git Workflow
- **Branch Strategy**: GitFlow with feature branches
- **Commit Messages**: Conventional Commits format
- **Pull Requests**: Required for all changes
- **Code Review**: Minimum 2 approvals required

### Environment Configuration
```typescript
interface EnvironmentConfig {
  NODE_ENV: 'development' | 'staging' | 'production';
  DATABASE_URL: string;
  REDIS_URL: string;
  AWS_REGION: string;
  SAGEMAKER_ENDPOINT: string;
  JWT_SECRET: string;
  API_PORT: number;
}
```

## Testing Requirements

### Unit Testing
- **Coverage Target**: 90% minimum
- **Framework**: Jest + Supertest
- **Mocking**: Redis, PostgreSQL, AWS services

### Integration Testing
- **API Testing**: All endpoints with valid/invalid inputs
- **Database Testing**: CRUD operations and data integrity
- **Cache Testing**: Redis cache hit/miss scenarios

### Performance Testing
- **Load Testing**: 100 claims/second sustained load
- **Latency Testing**: P95 < 100ms response time
- **Memory Testing**: No memory leaks under load

### Test Data
```typescript
const testClaimData = {
  claim_id: "TEST_001",
  cpt_codes: ["99213", "99214"],
  icd_codes: ["Z23", "J10.1"],
  modifiers: ["25"],
  patient_state: "AK",
  insurance: "Medicare"
};
```

## Deployment Specifications

### AWS Infrastructure
- **Compute**: ECS Fargate with auto-scaling
- **Database**: RDS PostgreSQL Multi-AZ
- **Cache**: ElastiCache Redis cluster
- **Storage**: S3 for static assets and logs
- **Monitoring**: CloudWatch with custom metrics

### Container Configuration
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Environment Variables
```bash
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@host:5432/db
REDIS_URL=redis://host:6379
AWS_REGION=us-east-1
SAGEMAKER_ENDPOINT=https://endpoint.execute-api.us-east-1.amazonaws.com
JWT_SECRET=your-secret-key
API_PORT=3000
```

### Health Checks
```typescript
app.get('/health', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabase(),
      redis: await checkRedis(),
      ai: await checkAIService()
    }
  };
  res.json(health);
});
```

### Monitoring & Alerting
- **Metrics**: Response time, error rate, throughput
- **Alerts**: P95 latency > 100ms, error rate > 1%
- **Logging**: Structured JSON logs to CloudWatch
- **Dashboards**: Real-time system health monitoring

---

**Document Version**: 1.0  
**Last Updated**: September 22, 2025  
**Next Review**: October 22, 2025
