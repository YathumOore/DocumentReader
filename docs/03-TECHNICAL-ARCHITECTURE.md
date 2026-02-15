# Technical Architecture

**Last Updated:** February 15, 2026  
**Version:** 1.0

---

## 1. Architecture Overview

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                         │
│  ┌──────────────┐              ┌──────────────┐             │
│  │  Web App     │              │  Mobile Web  │             │
│  │  (React)     │              │  (Responsive)│             │
│  └──────────────┘              └──────────────┘             │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │ HTTPS/REST
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                     API GATEWAY                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Rate Limiting | CORS | Request Validation          │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────┐  ┌─────▼─────┐  ┌────▼────────┐
│   Auth     │  │   Docs    │  │   Export    │
│  Service   │  │  Service  │  │  Service    │
└───────┬────┘  └─────┬─────┘  └────┬────────┘
        │             │             │
        └──────────────┼─────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   BUSINESS LOGIC LAYER                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ OCR Manager | Data Extractor | Validator            │    │
│  │ File Handler | Error Handler                        │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────┐  ┌─────▼─────┐  ┌────▼────────┐
│ PostgreSQL │  │  S3/Cloud │  │   Cache     │
│ Database   │  │  Storage  │  │  (Redis)    │
└────────────┘  └───────────┘  └─────────────┘

┌──────────────────────────────────────────────────────────────┐
│                    OCR LAYER                                 │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Tesseract.js (Client) OR AWS Textract (Cloud)       │    │
│  │ With preprocessing & post-processing                │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. System Components

### 2.1 Frontend Architecture

**Technology Stack:**
- Framework: React.js 18+
- Build Tool: Vite
- Styling: Tailwind CSS + Material-UI
- State Management: Redux or Zustand
- HTTP Client: Axios or Fetch API
- Form Management: React Hook Form
- UI Components: MUI or shadcn/ui

**Folder Structure:**
```
frontend/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── Auth/
│   │   ├── Documents/
│   │   ├── Dashboard/
│   │   └── Common/
│   ├── pages/            # Page components
│   ├── services/         # API service layer
│   ├── hooks/            # Custom React hooks
│   ├── store/            # Redux/Zustand state
│   ├── utils/            # Helper functions
│   ├── types/            # TypeScript definitions
│   ├── styles/           # Global styles
│   └── App.tsx
├── public/
└── package.json
```

**Key Features:**
- Responsive design (mobile-first)
- File upload with progress tracking
- Real-time OCR result preview
- Document viewer (PDF.js or similar)
- Offline capability (PWA - Phase 2)

### 2.2 Backend Architecture

**Technology Stack:**
- Runtime: Node.js 18+ with Express.js
- Database: PostgreSQL 14+
- ORM: Prisma
- Authentication: JWT + bcrypt
- Validation: Joi or Zod
- Logging: Winston or Pino

**Alternative:** Python FastAPI
- Framework: FastAPI
- ORM: SQLAlchemy
- Database: PostgreSQL
- Authentication: python-jose
- Validation: Pydantic

**Folder Structure (Node.js + Express):**
```
backend/
├── src/
│   ├── controllers/      # Request handlers
│   ├── services/         # Business logic
│   ├── models/           # Database models (Prisma)
│   ├── middlewares/      # Express middlewares
│   ├── routes/           # API routes
│   ├── utils/            # Helper functions
│   ├── validators/       # Input validation
│   ├── types/            # TypeScript definitions
│   ├── config/           # Configuration
│   └── app.ts            # Express app setup
├── prisma/
│   └── schema.prisma     # Database schema
├── tests/                # Test files
├── .env.example
└── package.json
```

**Key Services:**
1. **Authentication Service**
   - User registration & login
   - JWT token generation
   - Password hashing
   - Session management

2. **Document Service**
   - File upload handling
   - File storage (S3)
   - Document metadata management
   - Search & filtering

3. **OCR Service**
   - Document preprocessing
   - OCR processing (Tesseract or AWS)
   - Confidence score calculation
   - Error handling & retries

4. **Extraction Service**
   - Field mapping for document types
   - Data validation
   - Correction handling
   - Confidence scoring

5. **Export Service**
   - Data export (CSV, JSON, Excel)
   - Formatting & transformation
   - File generation

6. **File Service**
   - S3 upload/download
   - File validation
   - Cleanup (temporary files)

### 2.3 Database Layer

**Primary Database:** PostgreSQL 14+

**Key Tables:**
```sql
-- Users & Authentication
users (id, email, password_hash, full_name, role, created_at, updated_at)
refresh_tokens (id, user_id, token, expires_at)

-- Documents & Storage
documents (id, user_id, filename, file_path, document_type, file_size, status, uploaded_at)
document_versions (id, document_id, version_number, file_path, created_at) -- Future

-- Extraction & Data
extracted_data (id, document_id, field_name, extracted_value, confidence_score, is_corrected, corrected_value, updated_at)
extraction_mappings (id, document_type, field_name, field_label, data_type, required, regex_pattern) -- Config

-- Processing & Logging
processing_logs (id, document_id, process_type, status, error_message, duration_ms, created_at)
audit_logs (id, user_id, entity, entity_id, action, changes, created_at)

-- Future: Advanced Features
folders (id, user_id, name, parent_folder_id, created_at) -- For organization
tags (id, user_id, name, color_code, created_at)
document_tags (document_id, tag_id)
sharing (id, document_id, shared_with_user_id, permission_level, created_at)
```

### 2.4 OCR & Data Processing Layer

**Option 1: Tesseract.js (Client-side)**
- Pros: No API costs, privacy, instant feedback
- Cons: Slower, resource-intensive, limited accuracy
- Best for: MVP with frequent users on powerful machines

**Option 2: AWS Textract**
- Pros: Higher accuracy, handles complex layouts, table detection
- Cons: API costs, slower, data privacy concerns (partially mitigated with data localization)
- Best for: Production with accuracy requirements

**Option 3: Google Vision API**
- Pros: Very high accuracy, multilingual support
- Cons: API costs, data privacy, latency
- Best for: Premium features

**MVP Choice:** Tesseract.js for Phase 1, consideration of cloud APIs in Phase 2

**Processing Pipeline:**
```
1. Image Upload
   ↓
2. Preprocessing
   - Deskew/Rotate
   - Contrast adjustment
   - Noise removal
   ↓
3. OCR Processing
   - Extract text
   - Get confidence scores
   - Identify regions
   ↓
4. Post-Processing
   - Text cleaning
   - Field extraction
   - Validation
   ↓
5. Data Storage
   - Save extracted data
   - Store confidence scores
   - Log processing
```

### 2.5 File Storage Architecture

**Solution:** AWS S3 / Google Cloud Storage / MinIO (self-hosted)

**Structure:**
```
bucket/
├── documents/
│   ├── {user_id}/
│   │   ├── {year}/
│   │   │   ├── {month}/
│   │   │   │   └── {document_id}/{original_filename}
│   │   │   └── {month}-archive/
│   │   └── temp/
│   └── thumbnails/
│       └── {document_id}_thumb.jpg
├── exports/
│   ├── {user_id}/
│   │   └── {export_id}_data.csv
```

**Lifecycle Policies:**
- Delete temporary files after 7 days
- Archive old documents after 1 year
- Automatic cleanup of failed uploads

---

## 3. Authentication & Security

### 3.1 Authentication Flow

```
1. User Registration
   Email + Password → Bcrypt Hash → Store in DB
   
2. User Login
   Email + Password → Verify Hash → Generate JWT + Refresh Token → Return Tokens
   
3. Authenticated Requests
   JWT in Header → Middleware Validation → Route Handler
   
4. Token Refresh
   Expired JWT + Valid Refresh Token → New JWT → Return
```

### 3.2 Security Measures

- [ ] Password: Bcrypt (cost factor: 12)
- [ ] JWT: HS256 or RS256 (15 min expiry, refresh token: 7 days)
- [ ] HTTPS/TLS enforcement
- [ ] CORS policy restricted
- [ ] Rate limiting (10 req/min for auth, 100 req/min for general)
- [ ] Input validation & sanitization
- [ ] SQL injection prevention (ORM/Parameterized queries)
- [ ] XSS prevention (Content Security Policy)
- [ ] CSRF protection (SameSite cookies)
- [ ] File upload validation (type, size, content scanning)
- [ ] API keys for programmatic access (Phase 2)

### 3.3 Role-Based Access Control (RBAC)

**MVP Roles:**
- **Admin:** Full system access, user management
- **User:** Document upload, view own documents, manage own data

**Future Roles (Phase 2):**
- **Manager:** Manage team, view team documents, reporting
- **Viewer:** Read-only access
- **API User:** Programmatic access

---

## 4. Deployment Architecture

### 4.1 Development Environment

```
Local Machine
├── Docker Desktop
├── Docker Compose (app, db, redis)
├── Environment: .env.local
└── Debugging tools
```

### 4.2 MVP Deployment (Simple)

**Option A: AWS EC2 + RDS**
- Single EC2 instance (t3.medium)
- Application server (Node.js + Express)
- RDS PostgreSQL (db.t3.micro)
- S3 for file storage
- CloudFront for CDN (optional)

**Option B: Containerized (Better for MVP)**
```
AWS/GCP/DigitalOcean
├── Container Registry (ECR, GCR, Docker Hub)
├── Container Instance / Cloud Run
│   ├── Frontend (React SPA)
│   ├── Backend API (Express/FastAPI)
│   └── Redis Cache
├── Managed Database (RDS, Cloud SQL)
└── Storage (S3, Cloud Storage)
```

**Option C: Simple Hosting**
- Railway / Vercel / Render (easier setup)
- Serverless functions (AWS Lambda - future)

### 4.3 CI/CD Pipeline

**Tool:** GitHub Actions / GitLab CI

```
Git Push
├── Lint & Format Check
├── Unit Tests
├── Build Docker Image
├── Push to Registry
├── Deploy to Staging
├── Smoke Tests
└── Deploy to Production
```

---

## 5. Monitoring & Observability

### 5.1 Logging

- **Tool:** CloudWatch / ELK Stack
- **Levels:** ERROR, WARN, INFO, DEBUG
- **Centralized:** All services log to single sink
- **Retention:** 30 days default, 1 year for critical

### 5.2 Metrics

- Application Performance: Request latency, error rate, throughput
- System Health: CPU, memory, disk usage, DB connections
- Business Metrics: Documents processed, users active, export count

### 5.3 Alerting

- High error rate (>5%)
- Database connection pool threshold
- Disk space < 10%
- Response time > 2 seconds

---

## 6. Scalability Considerations

### 6.1 Horizontal Scaling

- **Stateless API:** Multiple instances behind load balancer
- **Database:** Connection pooling (PgBouncer)
- **Caching:** Redis for sessions & extraction cache
- **Queue:** Bull/RabbitMQ for async OCR processing (Phase 2)

### 6.2 Performance Optimization

- Database indexing on frequently queried columns
- Query optimization & N+1 prevention
- Frontend code-splitting & lazy loading
- Image optimization & compression
- API response caching
- Database query caching (Redis)

---

## 7. Technology Decision Matrix

| Component | Options | MVP Choice | Rationale |
|-----------|---------|----------|-----------|
| Framework | Express, FastAPI, Django | Express.js | Node.js ecosystem, rapid development |
| Database | PostgreSQL, MongoDB, MySQL | PostgreSQL | ACID compliance, structured data |
| ORM | Prisma, SQLAlchemy, Sequelize | Prisma | Type-safe, excellent DX |
| Frontend | React, Vue, Angular | React | Community, ecosystem, learning curve |
| OCR | Tesseract, AWS Textract, GCP | Tesseract.js | No costs, privacy |
| Storage | S3, GCS, Azure Blob | S3 | Industry standard, reliable |
| Hosting | AWS, GCP, Azure, Railway | AWS or Railway | Simplicity, scalability |
| Auth | JWT, OAuth2, Firebase | JWT | Simplicity, self-hosted control |

---

## 8. Integrations (Future)

### 8.1 Planned Integrations

- **Email:** SendGrid / AWS SES for notifications
- **Payment:** Stripe (Phase 3)
- **Analytics:** Mixpanel / Posthog
- **Customs APIs:** ICEGATE (Phase 3)
- **Mobile:** React Native (Phase 2)

---

## 9. Disaster Recovery & Backup

### 9.1 Backup Strategy

- **Database:** Automated daily snapshots (RDS automatic backups)
- **Files:** Cross-region S3 replication
- **Configuration:** Version controlled in Git
- **RTO:** 1 hour, RPO: 24 hours (MVP)
- **Testing:** Monthly backup restoration drill

### 9.2 Failover

- Database failover (RDS Multi-AZ)
- Application auto-recovery
- DNS failover (Route 53)

---

## 10. Architecture Decision Records (ADRs)

### ADR-001: Backend Framework Choice
**Decision:** Node.js + Express.js
**Rationale:** 
- Faster development cycles
- Large ecosystem
- JavaScript across stack
- Good async/await support

### ADR-002: Database Choice
**Decision:** PostgreSQL with Prisma ORM
**Rationale:**
- ACID compliance for financial data
- Type-safe with Prisma
- Better than NoSQL for structured import/export docs
- Superior query capabilities

### ADR-003: OCR Engine for MVP
**Decision:** Tesseract.js initially
**Rationale:**
- No API costs during MVP validation
- Privacy-first approach
- Adequate for MVP accuracy requirements
- Can migrate to cloud APIs later

---

**Next Steps:**
1. Finalize technical stack with team
2. Create detailed API specifications
3. Set up development environment
4. Begin database schema implementation

