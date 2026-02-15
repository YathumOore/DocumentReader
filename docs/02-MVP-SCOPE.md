# MVP Scope & Features

**Last Updated:** February 15, 2026  
**Version:** 1.0  
**Timeline:** 3 months

---

## 1. MVP Definition

The MVP will deliver a working proof-of-concept focused on core scanning and extraction capabilities with simplified feature set for initial validation and user feedback.

---

## 2. In-Scope for MVP

### 2.1 Core Features - Phase 1 (Month 1)

#### A. User Authentication & Management
- [ ] User registration (email-based)
- [ ] Login/Logout
- [ ] Forgot password
- [ ] Basic role support (Admin, User)
- [ ] User profile management

#### B. Document Upload & Storage
- [ ] Single document upload
- [ ] Support: PDF, PNG, JPG formats
- [ ] File size limit: Max 20MB
- [ ] Automatic file storage in cloud (S3/similar)
- [ ] Basic folder organization

#### C. Basic OCR & Data Extraction
- [ ] Text extraction from documents
- [ ] Confidence scoring
- [ ] Manual correction interface
- [ ] Data export to CSV/JSON

#### D. Supported Document Types (Phase 1)
1. **Bill of Lading (B/L)** - Basic
2. **Commercial Invoice** - Basic
3. **Packing List** - Basic

**Definition of "Basic":** Extract 10-15 key fields without advanced parsing logic

#### E. Document Management
- [ ] View uploaded documents
- [ ] Search documents by name
- [ ] Delete documents
- [ ] Document metadata display (upload date, file size, extracted text)

#### F. Dashboard
- [ ] Count of documents uploaded
- [ ] Recent documents list
- [ ] Quick stats

### 2.2 Core Features - Phase 2 (Month 2-3)

#### A. Additional Document Types
1. Certificate of Origin
2. Shipping Bill (Bill of Export)
3. GST Invoice
4. Customs Declaration

#### B. Advanced Search & Filtering
- [ ] Search by document type
- [ ] Filter by date range
- [ ] Filter by status (new, reviewed, exported)

#### C. Batch Operations
- [ ] Bulk upload (5-10 documents)
- [ ] Bulk data export
- [ ] Bulk document tagging

#### D. Data Management
- [ ] Export extracted data to Excel
- [ ] Validation rules for extracted fields
- [ ] Flag invalid/suspicious data

#### E. Basic Analytics
- [ ] Documents uploaded count (time-series)
- [ ] Processing time metrics
- [ ] Accuracy metrics

---

## 3. Out-of-Scope for MVP

- [ ] Mobile app (web responsive only)
- [ ] Regional language support
- [ ] Handwritten text recognition
- [ ] Multi-page document processing (concatenation, splitting)
- [ ] Advanced AI/ML post-processing
- [ ] Integration with customs systems
- [ ] Advanced RBAC (detailed permissions)
- [ ] Complex workflow automation
- [ ] API marketplace/developer portal
- [ ] Real-time collaboration
- [ ] Digital signatures
- [ ] Payment integration
- [ ] Kubernetes/complex orchestration

---

## 4. MVP Feature Matrix

| Feature | Month 1 | Month 2 | Month 3 | Notes |
|---------|---------|---------|---------|-------|
| User Auth | ✓ | ✓ | ✓ | Email only |
| Single Upload | ✓ | ✓ | ✓ | |
| OCR (3 doc types) | ✓ | ✓ | ✓ | |
| Manual Correction | ✓ | ✓ | ✓ | |
| CSV Export | ✓ | ✓ | ✓ | |
| Doc Mgmt (Basic) | ✓ | ✓ | ✓ | Search, delete, view |
| 4 More Doc Types | | ✓ | ✓ | |
| Bulk Upload | | ✓ | ✓ | Initial: 5-10 docs |
| Advanced Search | | ✓ | ✓ | By type, date, status |
| Excel Export | | ✓ | ✓ | |
| Analytics (Basic) | | | ✓ | Simple metrics |
| Batch Operations | | | ✓ | Tag, export, validate |

---

## 5. Technical Stack - MVP

### Frontend
- **Framework:** React.js 18+
- **UI Library:** Material-UI / Tailwind CSS
- **State Management:** Redux or Zustand
- **Styling:** CSS-in-JS or Tailwind
- **Build Tool:** Vite or Create React App

### Backend
- **Runtime:** Node.js (Express.js) or Python (FastAPI)
- **Database:** PostgreSQL 14+
- **ORM:** Prisma (Node.js) or SQLAlchemy (Python)
- **Authentication:** JWT + bcrypt
- **File Storage:** AWS S3 / Google Cloud Storage / MinIO

### OCR & APIs
- **OCR Engine:** Tesseract.js (initial) or AWS Textract
- **Document Processing:** Document Intelligence APIs

### Infrastructure (MVP)
- **Hosting:** AWS EC2 (simple) or Railway/Render
- **Database:** AWS RDS PostgreSQL
- **Storage:** AWS S3
- **Monitoring:** CloudWatch + Simple logging

### DevOps
- **Containerization:** Docker (single container initially)
- **CI/CD:** GitHub Actions / GitLab CI
- **VS:** Git + GitHub/GitLab

---

## 6. Database Schema - MVP

### Tables (Simplified)

```
users
├── id (PK)
├── email (unique)
├── password_hash
├── full_name
├── role (admin, user)
├── created_at
└── updated_at

documents
├── id (PK)
├── user_id (FK)
├── filename
├── file_path (S3 path)
├── document_type (e.g., "bill_of_lading")
├── file_size
├── status (uploaded, processed, error)
├── uploaded_at
└── updated_at

extracted_data
├── id (PK)
├── document_id (FK)
├── field_name (e.g., "shipper_name")
├── extracted_value
├── confidence_score
├── is_corrected (boolean)
├── corrected_value
└── updated_at

processing_logs
├── id (PK)
├── document_id (FK)
├── process_type (ocr, validation, export)
├── status (success, error)
├── error_message
└── created_at
```

---

## 7. API Endpoints - MVP (Phase 1 Priority)

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh-token` - Refresh JWT

### Documents
- `POST /api/documents/upload` - Upload single document
- `GET /api/documents` - List user's documents
- `GET /api/documents/{id}` - Get document details
- `DELETE /api/documents/{id}` - Delete document
- `GET /api/documents/{id}/file` - Download original file

### Data Extraction
- `GET /api/documents/{id}/extraction` - Get extracted data
- `PUT /api/documents/{id}/extraction` - Update/correct extracted data
- `POST /api/documents/{id}/reprocess` - Reprocess document

### Export
- `POST /api/export/csv` - Export to CSV
- `POST /api/export/json` - Export to JSON

### User
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update profile
- `GET /api/dashboard` - Get dashboard stats

---

## 8. Success Criteria - MVP

| Criteria | Target |
|----------|--------|
| Successful user registration & login | 100% |
| Document upload success rate | 99%+ |
| OCR accuracy for basic document types | 85%+ |
| System uptime | 99%+ |
| Document processing time | < 1 minute |
| User can extract & export data in < 5 steps | 100% |
| At least 5 internal testers onboarded | Yes |
| All critical bugs fixed | 100% |

---

## 9. Known Limitations & Future Improvements

### MVP Limitations
1. Single document upload only (no bulk initially)
2. Only 3 document types supported
3. English text only
4. Single-page documents
5. No advanced analytics
6. Basic UI (not polished for production)
7. Limited mobile responsiveness

### Phase 2 Improvements
1. Bulk upload & processing
2. Additional document types (8+)
3. Multi-language support
4. Multi-page support
5. Advanced search & filtering
6. Workflow automation
7. API integrations
8. Mobile app

### Phase 3 & Beyond
1. AI-based auto-categorization
2. Anomaly detection
3. Customs system integrations
4. Advanced compliance reporting
5. Global expansion

---

## 10. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| OCR accuracy lower than expected | Medium | High | Choose proven OCR library, manual review process |
| Slow document processing | Medium | Medium | Optimize OCR pipeline, async processing |
| User adoption challenges | Low | High | Early user interviews, iterative feedback |
| Data security concerns | Low | Critical | Security audit, encryption, compliance planning |

---

## 11. Deliverables Checklist

- [ ] Requirements finalized
- [ ] Architecture designed
- [ ] UI/UX wireframes
- [ ] Database schema created
- [ ] API contracts defined
- [ ] Development environment setup
- [ ] Testing plan prepared
- [ ] Deployment pipeline ready

---

**Next Step:** Finalize technical architecture and create detailed API specifications.

