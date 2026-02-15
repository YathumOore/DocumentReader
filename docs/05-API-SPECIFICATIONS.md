# API Specifications

**Last Updated:** February 15, 2026  
**Version:** 1.0  
**Base URL:** `https://api.documentreader.app/v1` (Production)

---

## 1. Overview

### 1.1 API Conventions

- **Format:** REST with JSON payloads
- **Version:** v1 in URL path
- **Authentication:** JWT Bearer Token in Authorization header
- **Response Format:** Standard JSON with metadata
- **Error Handling:** Standard HTTP status codes with error details
- **Pagination:** Limit & Offset (default limit: 20, max: 100)
- **Rate Limiting:** 100 req/min per user (10 req/min for auth endpoints)

### 1.2 Authentication Header

All endpoints (except auth) require:
```
Authorization: Bearer <jwt_token>
```

### 1.3 Standard Response Format

#### Success Response (2xx)
```json
{
  "success": true,
  "data": { /* payload */ },
  "meta": {
    "timestamp": "2026-02-15T10:30:00Z",
    "request_id": "uuid"
  }
}
```

#### Error Response (4xx, 5xx)
```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Human-readable error message",
    "details": { /* field-specific errors */ }
  },
  "meta": {
    "timestamp": "2026-02-15T10:30:00Z",
    "request_id": "uuid"
  }
}
```

---

## 2. Authentication Endpoints

### 2.1 User Registration

**Endpoint:** `POST /auth/register`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "full_name": "John Doe",
  "organization": "Import Export Co."
}
```

**Validation:**
- Email: Valid email format, unique
- Password: Min 8 chars, 1 uppercase, 1 number, 1 special char
- Full name: 2-100 characters

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "created_at": "2026-02-15T10:30:00Z"
  }
}
```

**Errors:**
- `400 - EMAIL_ALREADY_EXISTS` - Email already registered
- `400 - INVALID_EMAIL` - Invalid email format
- `400 - WEAK_PASSWORD` - Password doesn't meet requirements

---

### 2.2 User Login

**Endpoint:** `POST /auth/login`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "role": "user",
    "access_token": "eyJhbGc...",
    "refresh_token": "eyJhbGc...",
    "token_type": "Bearer",
    "expires_in": 900
  }
}
```

**Errors:**
- `401 - INVALID_CREDENTIALS` - Email or password incorrect
- `403 - USER_DISABLED` - User account is inactive

---

### 2.3 Refresh Token

**Endpoint:** `POST /auth/refresh-token`

**Request:**
```json
{
  "refresh_token": "eyJhbGc..."
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGc...",
    "token_type": "Bearer",
    "expires_in": 900
  }
}
```

**Errors:**
- `401 - INVALID_TOKEN` - Refresh token expired or invalid
- `401 - TOKEN_REVOKED` - Token has been revoked

---

### 2.4 Logout

**Endpoint:** `POST /auth/logout`

**Headers:** Authorization required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Successfully logged out"
  }
}
```

---

### 2.5 Forgot Password

**Endpoint:** `POST /auth/forgot-password`

**Request:**
```json
{
  "email": "user@example.com"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Reset link sent to email"
  }
}
```

---

## 3. Document Management Endpoints

### 3.1 Upload Document

**Endpoint:** `POST /documents/upload`

**Headers:** 
- Authorization required
- Content-Type: multipart/form-data

**Request (Form Data):**
```
file: <binary file> (multipart/form-data)
document_type: "bill_of_lading" (optional, auto-detected if not provided)
```

**Validation:**
- File size: Max 20MB
- Supported formats: PDF, PNG, JPG, JPEG, TIFF
- file is required

**Response (202):**
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "filename": "document_2026021501.pdf",
    "original_filename": "shipping_document.pdf",
    "file_size_bytes": 1024000,
    "document_type": "bill_of_lading",
    "status": "processing",
    "uploaded_at": "2026-02-15T10:30:00Z"
  }
}
```

**Errors:**
- `400 - INVALID_FILE_FORMAT` - Unsupported file type
- `400 - FILE_TOO_LARGE` - File exceeds 20MB limit
- `409 - DUPLICATE_FILE` - File already uploaded (Phase 2)

---

### 3.2 List Documents

**Endpoint:** `GET /documents`

**Query Parameters:**
- `limit`: 1-100 (default: 20)
- `offset`: >= 0 (default: 0)
- `document_type`: Filter by type (optional)
- `status`: Filter by status (optional) - processing, processed, error
- `sort_by`: Field to sort (default: uploaded_at)
- `sort_order`: asc or desc (default: desc)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "documents": [
      {
        "document_id": "uuid",
        "filename": "document_2026021501.pdf",
        "document_type": "bill_of_lading",
        "status": "processed",
        "file_size_bytes": 1024000,
        "uploaded_at": "2026-02-15T10:30:00Z",
        "processed_at": "2026-02-15T10:31:00Z"
      }
    ],
    "pagination": {
      "total": 150,
      "limit": 20,
      "offset": 0,
      "pages": 8
    }
  }
}
```

---

### 3.3 Get Document Details

**Endpoint:** `GET /documents/{document_id}`

**Headers:** Authorization required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "filename": "document_2026021501.pdf",
    "original_filename": "shipping_document.pdf",
    "file_size_bytes": 1024000,
    "document_type": "bill_of_lading",
    "status": "processed",
    "page_count": 1,
    "extraction_status": "completed",
    "is_reviewed": false,
    "uploaded_at": "2026-02-15T10:30:00Z",
    "processed_at": "2026-02-15T10:31:00Z",
    "updated_at": "2026-02-15T10:31:00Z"
  }
}
```

**Errors:**
- `404 - DOCUMENT_NOT_FOUND` - Document doesn't exist
- `403 - ACCESS_DENIED` - User doesn't have access

---

### 3.4 Download Document

**Endpoint:** `GET /documents/{document_id}/file`

**Headers:** Authorization required

**Response (200):**
- Content-Type: application/pdf (or image/png, image/jpeg, etc.)
- Content-Disposition: attachment; filename="original_filename.pdf"

**Errors:**
- `404 - DOCUMENT_NOT_FOUND`
- `403 - ACCESS_DENIED`

---

### 3.5 Delete Document

**Endpoint:** `DELETE /documents/{document_id}`

**Headers:** Authorization required

**Response (204):** No content

**Errors:**
- `404 - DOCUMENT_NOT_FOUND`
- `403 - ACCESS_DENIED`

---

## 4. Data Extraction Endpoints

### 4.1 Get Extracted Data

**Endpoint:** `GET /documents/{document_id}/extraction`

**Headers:** Authorization required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "document_type": "bill_of_lading",
    "extraction_status": "completed",
    "extracted_data": [
      {
        "field_name": "bl_number",
        "field_label": "B/L Number",
        "extracted_value": "BL123456789",
        "data_type": "string",
        "confidence_score": 0.98,
        "is_corrected": false,
        "corrected_value": null,
        "validation_status": "valid"
      },
      {
        "field_name": "shipper_name",
        "field_label": "Shipper Name",
        "extracted_value": "ABC Import Export",
        "data_type": "string",
        "confidence_score": 0.92,
        "is_corrected": false,
        "corrected_value": null,
        "validation_status": "valid"
      }
    ],
    "overall_confidence": 0.95,
    "processing_time_ms": 2500
  }
}
```

**Query Parameters:**
- `include_raw_text`: true/false (include raw OCR text)

---

### 4.2 Update Extracted Data

**Endpoint:** `PUT /documents/{document_id}/extraction`

**Headers:** Authorization required

**Request:**
```json
{
  "corrections": [
    {
      "field_name": "shipper_name",
      "corrected_value": "ABC Import Export Ltd."
    },
    {
      "field_name": "bl_number",
      "corrected_value": "BL123456790"
    }
  ]
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "updated_fields": 2,
    "updated_at": "2026-02-15T10:35:00Z"
  }
}
```

**Errors:**
- `404 - DOCUMENT_NOT_FOUND`
- `400 - INVALID_FIELD_NAME` - Field doesn't exist for this document type
- `422 - VALIDATION_FAILED` - Corrected value fails validation

---

### 4.3 Reprocess Document

**Endpoint:** `POST /documents/{document_id}/reprocess`

**Headers:** Authorization required

**Request:**
```json
{
  "force": true,
  "ocr_engine": "tesseract" // optional
}
```

**Response (202):** Accepted (async processing)
```json
{
  "success": true,
  "data": {
    "document_id": "uuid",
    "status": "reprocessing",
    "message": "Document queued for reprocessing"
  }
}
```

---

## 5. Export Endpoints

### 5.1 Export to CSV

**Endpoint:** `POST /export/csv`

**Headers:** Authorization required

**Request:**
```json
{
  "document_ids": ["uuid1", "uuid2"],
  "include_headers": true,
  "include_raw_ocr": false
}
```

**Response (200):**
- Content-Type: text/csv
- Content-Disposition: attachment; filename="export_20260215_103000.csv"

**Errors:**
- `400 - EMPTY_DOCUMENT_LIST` - No documents provided
- `404 - SOME_DOCUMENTS_NOT_FOUND` - Some document IDs don't exist
- `403 - ACCESS_DENIED` - User doesn't have access to some documents

---

### 5.2 Export to JSON

**Endpoint:** `POST /export/json`

**Headers:** Authorization required

**Request:**
```json
{
  "document_ids": ["uuid1", "uuid2"],
  "pretty_print": true
}
```

**Response (200):**
- Content-Type: application/json
- Content-Disposition: attachment; filename="export_20260215_103000.json"

---

### 5.3 Bulk Export to Excel

**Endpoint:** `POST /export/excel`

**Headers:** Authorization required

**Request:**
```json
{
  "document_ids": ["uuid1", "uuid2"],
  "include_summary": true,
  "include_statistics": true
}
```

**Response (200):**
- Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
- Content-Disposition: attachment; filename="export_20260215_103000.xlsx"

---

## 6. User Profile Endpoints

### 6.1 Get User Profile

**Endpoint:** `GET /user/profile`

**Headers:** Authorization required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "organization": "Import Export Co.",
    "phone": "+91 9876543210",
    "role": "user",
    "created_at": "2026-02-15T09:00:00Z",
    "last_login_at": "2026-02-15T10:30:00Z"
  }
}
```

---

### 6.2 Update User Profile

**Endpoint:** `PUT /user/profile`

**Headers:** Authorization required

**Request:**
```json
{
  "full_name": "John Doe",
  "phone": "+91 9876543210",
  "organization": "Import Export Co. Ltd."
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Profile updated successfully",
    "updated_at": "2026-02-15T10:35:00Z"
  }
}
```

---

### 6.3 Change Password

**Endpoint:** `POST /user/change-password`

**Headers:** Authorization required

**Request:**
```json
{
  "current_password": "CurrentPassword123!",
  "new_password": "NewPassword456!"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "message": "Password changed successfully"
  }
}
```

**Errors:**
- `401 - INVALID_CURRENT_PASSWORD` - Current password is incorrect
- `400 - WEAK_PASSWORD` - New password doesn't meet requirements

---

## 7. Dashboard Endpoints

### 7.1 Get Dashboard Statistics

**Endpoint:** `GET /dashboard`

**Headers:** Authorization required

**Response (200):**
```json
{
  "success": true,
  "data": {
    "statistics": {
      "total_documents": 150,
      "documents_processed": 145,
      "documents_pending": 5,
      "average_processing_time_ms": 2500,
      "average_extraction_accuracy": 95.2,
      "total_storage_used_mb": 2500
    },
    "recent_documents": [
      {
        "document_id": "uuid",
        "filename": "document_latest.pdf",
        "document_type": "bill_of_lading",
        "status": "processed",
        "uploaded_at": "2026-02-15T10:30:00Z"
      }
    ],
    "document_type_breakdown": {
      "bill_of_lading": 45,
      "commercial_invoice": 60,
      "packing_list": 35,
      "certificate_of_origin": 10
    }
  }
}
```

---

## 8. Error Codes

### 8.1 Authentication Errors

| Code | HTTP | Description |
|------|------|-------------|
| INVALID_CREDENTIALS | 401 | Email or password incorrect |
| INVALID_TOKEN | 401 | JWT token invalid or expired |
| TOKEN_REVOKED | 401 | Token has been revoked |
| USER_DISABLED | 403 | User account is inactive |

### 8.2 Validation Errors

| Code | HTTP | Description |
|------|------|-------------|
| EMAIL_ALREADY_EXISTS | 400 | Email already registered |
| INVALID_EMAIL | 400 | Invalid email format |
| WEAK_PASSWORD | 400 | Password doesn't meet requirements |
| INVALID_FILE_FORMAT | 400 | Unsupported file type |
| FILE_TOO_LARGE | 400 | File exceeds size limit |
| INVALID_FIELD_NAME | 400 | Field doesn't exist |
| VALIDATION_FAILED | 422 | Field validation failed |

### 8.3 Resource Errors

| Code | HTTP | Description |
|------|------|-------------|
| DOCUMENT_NOT_FOUND | 404 | Document doesn't exist |
| USER_NOT_FOUND | 404 | User doesn't exist |
| ACCESS_DENIED | 403 | User doesn't have access |

### 8.4 System Errors

| Code | HTTP | Description |
|------|------|-------------|
| INTERNAL_ERROR | 500 | Unexpected server error |
| SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |

---

## 9. Rate Limiting

### 9.1 Rate Limits

| Endpoint Group | Limit | Window |
|---|---|---|
| Authentication | 10 req/min | Per IP |
| Document Upload | 20 req/min | Per user |
| General APIs | 100 req/min | Per user |
| Export | 5 req/min | Per user |

### 9.2 Rate Limit Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 85
X-RateLimit-Reset: 1645084200
```

---

## 10. Pagination

### 10.1 Query Parameters

- `limit`: Number of items (default: 20, max: 100)
- `offset`: Number of items to skip (default: 0)

### 10.2 Response Format

```json
{
  "data": { /* array of items */ },
  "pagination": {
    "total": 250,
    "limit": 20,
    "offset": 0,
    "pages": 13
  }
}
```

---

## 11. Future API Enhancements (Phase 2+)

- [ ] Batch document upload endpoint
- [ ] Webhook notifications for processing updates
- [ ] Advanced search API with filters
- [ ] Document sharing and permissions API
- [ ] Template creation for custom document types
- [ ] Workflow automation API
- [ ] Custom field mapping API
- [ ] Analytics and reporting API

---

**Next Steps:**
1. Generate OpenAPI/Swagger documentation
2. Create Postman collection for testing
3. Implement API authentication middleware
4. Set up API documentation portal

