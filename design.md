# Design Document: TaxCopilot AI

## Overview

TaxCopilot AI is a cloud-native AI platform built on AWS that helps CAs respond to tax notices efficiently. The system uses Google Gemini and Anthropic Claude APIs for LLM capabilities, PostgreSQL with pgvector for semantic search, Graph RAG for advanced reasoning, and a microservices architecture on ECS.

**Key Technologies**:
- Frontend: React + TypeScript
- Backend: Node.js/Express on ECS
- AI: Google Gemini (Flash/Pro) & Anthropic Claude
- Database: PostgreSQL + pgvector, Redis Cache
- Storage: S3 with encryption
- Infrastructure: CloudFront, API Gateway, ALB, Route53

## Architecture

### High-Level System Architecture

![System Architecture](./image/architecture.png)

The architecture follows a three-tier pattern:
- **Frontend Layer**: React Web App delivered via CloudFront
- **API Gateway Layer**: Request routing, rate limiting, authentication
- **Application Layer**: ECS services (Case Controller, AI Orchestrator, Gov Portal Sync, Document Service)
- **AI & Data Layer**: Gemini/Claude APIs, PostgreSQL+pgvector, Redis Cache, S3 Storage

### Detailed System Design

![System Design](./image/system-desing.png)

This diagram shows the complete data flow and component interactions:
- User interactions through the web interface
- API request routing and processing
- AI orchestration and LLM integration
- Database operations and caching
- External GST portal integration
- Document storage and retrieval

### Component Flow

**1. Document Upload Flow**:
```
Frontend → API Gateway → Document Service → S3 → AI Orchestrator → Intelligent OCR (Gemini Multimodal)
```

**2. Analysis Flow**:
```
AI Orchestrator → Gemini/Claude (LLM) → Vector DB (law search) → Graph DB (clause mapping) → Strategy Generation
```

**3. Portal Sync Flow**:
```
Gov Portal Sync → External GST API → Validation → PostgreSQL → Liability Calculation
```

**4. Draft Generation Flow**:
```
Content Generator → Claude/Gemini → Draft Assembly → PDF Export → S3
```

## Components and Interfaces

### 1. Frontend Application (React)

**Modules**:
- DocumentUploadModule: File upload with progress
- WorkspaceModule: Case list and navigation
- AnalysisModule: AI results, legal references, strategies
- DraftingStudioModule: Interactive draft editor

**State Management**: React Context + React Query

### 2. API Gateway

**Key Endpoints**:
```
POST   /v1/cases                    - Create case
GET    /v1/cases                    - List cases
GET    /v1/cases/:id                - Get case details
POST   /v1/cases/:id/analyze        - Trigger analysis
POST   /v1/cases/:id/draft          - Generate draft
POST   /v1/documents/upload         - Upload document
POST   /v1/portal/sync              - Sync GST data
```

**Features**: Rate limiting (100 req/min), JWT validation, CORS

### 3. Case Controller (Node.js)

**Responsibilities**: Manage case lifecycle, coordinate services, enforce business rules

**Data Model**:
```typescript
interface Case {
  id: string;
  caUserId: string;
  noticeType: string;
  status: 'intake' | 'analyzing' | 'strategy' | 'drafting' | 'completed' | 'archived';
  allegations: Allegation[];
  analysisMode: 'full' | 'privacy';
  createdAt: Date;
  updatedAt: Date;
}
```

### 4. AI Orchestrator

**Pipeline**:
1. Intelligent OCR → Extract structured data
2. Legal Issue Identification → Classify problems
3. Vector Search → Find relevant laws (similarity >= 0.7)
4. Graph Traversal → Map clause relationships
5. Strategy Generation → Create options
6. Confidence Scoring → Rank strategies

### 5. Intelligent OCR (Gemini Multimodal)

**Process**: Document → Gemini Vision API → Parse tax notice structure → Extract allegations

**Output**: Notice type, number, date, allegations with bounding boxes, tables, signatures

### 6. Vector Database (PostgreSQL + pgvector)

**Purpose**: Semantic search for relevant tax laws

**Schema**:
```sql
CREATE TABLE legal_documents (
  id UUID PRIMARY KEY,
  title TEXT,
  content TEXT,
  embedding vector(1536),
  metadata JSONB
);
CREATE INDEX ON legal_documents USING ivfflat (embedding vector_cosine_ops);
```

**Similarity Threshold**: 0.7 (cosine similarity)

### 7. Graph Database (PostgreSQL)

**Purpose**: Map relationships between legal clauses

**Relationships**: references, supersedes, amends, contradicts

**Schema**:
```sql
CREATE TABLE clause_relationships (
  source_clause_id UUID,
  target_clause_id UUID,
  relationship_type VARCHAR(50),
  strength DECIMAL(3,2)
);
```

### 8. Content Generator (Anthropic Claude / Gemini)

**Prompt Structure**:
```
System: Tax law expert for GST compliance

Context:
- Notice Type: {noticeType}
- Allegations: {allegations}
- Relevant Laws: {legalReferences}
- Strategy: {selectedStrategy}

Task: Generate formal response addressing all allegations with legal citations
```

**Output**: Draft with legal references, CA input sections marked, proper formatting

### 9. Government Portal Sync

**Flow**: Authenticate → Fetch GSTR-3B → Validate → Cache (1-hour TTL)

**Error Handling**: Portal unavailable → Fall back to Privacy Mode

### 10. Document Service (S3)

**Storage Structure**:
```
s3://taxcopilot-documents/
  ├── uploads/{caUserId}/{caseId}/{documentId}.pdf
  ├── drafts/{caUserId}/{caseId}/{draftId}.pdf
  └── exports/{caUserId}/{caseId}/{exportId}.pdf
```

**Security**: SSE-S3 encryption, presigned URLs (15-min expiry), soft deletion (90 days)

## Data Models

### Core Entities

**Strategy**:
```typescript
interface Strategy {
  id: string;
  caseId: string;
  title: string;
  type: 'payment' | 'appeal' | 'clarification' | 'partial_payment';
  confidenceScore: number;  // 0-100
  financialImplication?: { amount: number; breakdown: Record<string, number> };
  timeline?: { estimatedDuration: string; milestones: string[] };
  legalReferences: LegalReference[];
  rank: number;
}
```

**Draft**:
```typescript
interface Draft {
  id: string;
  caseId: string;
  strategyId: string;
  content: string;
  legalReferences: LegalReference[];
  caInputSections: CAInputSection[];
  version: number;
  status: 'draft' | 'reviewed' | 'approved' | 'exported';
}
```

## Correctness Properties

*A property is a characteristic that should hold true across all valid executions—a formal statement about what the system should do.*

### Property 1: File Upload Size Validation
*For any* file upload, files under 10MB should be accepted and files >= 10MB should be rejected.
**Validates: Requirements 1.1**

### Property 2: Workspace Unique ID Generation
*For any* sequence of workspace creations, each should receive a unique identifier.
**Validates: Requirements 1.3**

### Property 3: Vector Search Similarity Threshold
*For any* legal issue query, all returned laws should have similarity scores >= 0.7.
**Validates: Requirements 2.2**

### Property 4: Privacy Mode Data Isolation
*For any* case in Privacy Mode, the system should generate strategies without accessing GST portal data.
**Validates: Requirements 2.4**

### Property 5: Minimum Strategy Generation
*For any* completed analysis, the AI should generate at least 2 distinct strategies.
**Validates: Requirements 3.1**

### Property 6: Strategy Confidence Score Bounds
*For any* generated strategy, confidence score should be between 0 and 100 inclusive.
**Validates: Requirements 3.2**

### Property 7: Strategy Ranking by Confidence
*For any* set of strategies, when ordered by rank, confidence scores should be descending.
**Validates: Requirements 3.3**

### Property 8: Draft Legal Reference Inclusion
*For any* generated draft, it should include all legal references from the selected strategy.
**Validates: Requirements 4.2**

### Property 9: Research Mode Draft Exclusion
*For any* case in Research Only Mode, the system should not generate drafts.
**Validates: Requirements 5.1**

### Property 10: Workspace Access Control
*For any* CA user, listing workspaces should return only their own workspaces.
**Validates: Requirements 6.1**

### Property 11: Archive Data Preservation
*For any* archived case, all documents and analysis should remain retrievable.
**Validates: Requirements 6.5**

### Property 12: Document Unique ID Generation
*For any* sequence of document uploads, each should receive a unique identifier.
**Validates: Requirements 8.2**

### Property 13: Soft Deletion Behavior
*For any* document deletion, it should be marked deleted but retained for 90 days.
**Validates: Requirements 8.4**

### Property 14: Document Access Authorization
*For any* CA attempting document access, access should be granted only for their own cases.
**Validates: Requirements 8.5**

### Property 15: Role-Based Access Control
*For any* user with role 'ca', admin endpoint access should be denied with HTTP 403.
**Validates: Requirements 9.3**

### Property 16: Audit Logging
*For any* sensitive data access, an audit log entry should be created.
**Validates: Requirements 9.4**

### Property 17: API Input Validation
*For any* API request with invalid input, the API should return HTTP 400 with error details.
**Validates: Requirements 10.2, 10.3**

### Property 18: Rate Limiting Enforcement
*For any* CA making >100 requests in 60 seconds, subsequent requests should be rejected with HTTP 429.
**Validates: Requirements 10.4**

### Property 19: HTTP Status Code Correctness
*For any* API request, response status should match outcome (200/201 success, 400 invalid, 401 unauth, 403 forbidden, 404 not found, 500 error).
**Validates: Requirements 10.5**

### Property 20: JSON Payload Format
*For any* API request/response, payload should be valid parseable JSON.
**Validates: Requirements 10.6**

## Error Handling

**Error Categories**:
1. **User Input Errors**: Invalid uploads, malformed requests → HTTP 400
2. **Auth Errors**: Missing/invalid tokens, insufficient permissions → HTTP 401/403
3. **External Service Errors**: Portal unavailable, LLM API failures → Graceful degradation, log, notify
4. **Data Errors**: Not found, incomplete data → HTTP 404/422
5. **System Errors**: DB failures, S3 errors → HTTP 500, alert admins

**Strategies**:
- **Retry Logic**: Exponential backoff (3 retries for external services)
- **Circuit Breaker**: Open after 5 failures, close after 5 minutes
- **Graceful Degradation**: Portal down → Privacy Mode, Vector search fails → Keyword search
- **Error Logging**: CloudWatch with structured format, SNS alerts for critical errors

## Testing Strategy

### Dual Testing Approach

**Unit Tests** (Jest):
- Specific examples and edge cases
- Boundary conditions (10MB file, empty allegations)
- Error scenarios (portal timeout, invalid credentials)
- Integration points between components

**Property Tests** (fast-check):
- Verify universal properties across randomized inputs
- Minimum 100 iterations per property
- Tag format: `// Feature: tax-copilot-ai, Property {N}: {description}`
- Each of the 20 correctness properties implemented as property test

**Coverage Targets**:
- Line: 80%, Branch: 75%, Function: 85%
- All 20 correctness properties implemented

**Test Infrastructure**:
- Testcontainers for PostgreSQL integration tests
- Mock External APIs (Gemini, Claude, S3)
- Sample tax notices and legal documents for testing

### CI Pipeline

1. Lint & format (ESLint, Prettier)
2. Type checking (TypeScript)
3. Unit tests (Jest)
4. Property tests (fast-check)
5. Integration tests (Testcontainers)
6. Build Docker images
7. Security scanning (npm audit, Snyk)
8. Coverage report

**Quality Gates**: All tests pass, coverage thresholds met, no high-severity vulnerabilities

## Deployment

**Infrastructure**:
- ECS Fargate (auto-scaling on CPU/memory)
- RDS PostgreSQL Multi-AZ
- ElastiCache Redis
- S3 with lifecycle policies
- CloudFront CDN
- Route53 DNS

**Strategy**: Blue-green deployment with automated rollback

**Security**:
- TLS 1.3 in transit, AES-256 at rest
- AWS KMS key management (90-day rotation)
- WAF for web protection
- VPC with private subnets

**Monitoring**:
- CloudWatch logs and metrics
- X-Ray distributed tracing
- SNS alerts for critical events

## Scalability

- **Horizontal Scaling**: ECS auto-scale at 70% CPU
- **Database**: Read replicas, connection pooling (max 100)
- **Caching**: Redis with 1-hour TTL, invalidation on updates
- **Async Processing**: SQS queues for OCR and PDF generation

## Future Enhancements

**Phase 2**:
- Multi-language support (Hindi, Tamil, Telugu)
- Mobile apps (iOS, Android)
- Bulk notice processing
- Integration with accounting software (Tally, QuickBooks)

**AI Improvements**:
- Fine-tune LLM on Indian tax law corpus
- Custom OCR model for tax notices
- Predictive analytics for case outcomes
