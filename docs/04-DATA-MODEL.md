# Data Model & Field Mappings

**Last Updated:** February 15, 2026  
**Version:** 1.0

---

## 1. Database Schema

### 1.1 User Management

#### `users` Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255),
  phone VARCHAR(20),
  organization VARCHAR(255),
  role VARCHAR(20) NOT NULL DEFAULT 'user', -- 'admin', 'user'
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login_at TIMESTAMP,
  
  INDEX idx_email (email),
  INDEX idx_role (role),
  INDEX idx_is_active (is_active)
);
```

#### `refresh_tokens` Table
```sql
CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token VARCHAR(512) NOT NULL UNIQUE,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_user_id (user_id),
  INDEX idx_expires_at (expires_at)
);
```

---

### 1.2 Document Management

#### `documents` Table
```sql
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  filename VARCHAR(500) NOT NULL,
  original_filename VARCHAR(500) NOT NULL,
  file_path VARCHAR(1000) NOT NULL, -- S3 path
  file_size_bytes INT NOT NULL,
  mime_type VARCHAR(50),
  document_type VARCHAR(50) NOT NULL, -- 'bill_of_lading', 'commercial_invoice', etc.
  status VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending', 'processing', 'processed', 'error'
  page_count INT DEFAULT 1,
  extraction_status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'processing', 'completed', 'failed'
  is_reviewed BOOLEAN DEFAULT false,
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  processed_at TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id_uploaded_at (user_id, uploaded_at DESC),
  INDEX idx_document_type (document_type),
  INDEX idx_status (status),
  INDEX idx_extraction_status (extraction_status)
);
```

#### `document_folders` Table (Future: Phase 2)
```sql
CREATE TABLE document_folders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  parent_folder_id UUID REFERENCES document_folders(id) ON DELETE CASCADE,
  description TEXT,
  color_code VARCHAR(7), -- For UI
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_user_id (user_id),
  INDEX idx_parent_folder_id (parent_folder_id)
);
```

#### `document_tags` Table (Future: Phase 2)
```sql
CREATE TABLE document_tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  tag_name VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  UNIQUE(document_id, tag_name),
  INDEX idx_document_id (document_id),
  INDEX idx_tag_name (tag_name)
);
```

---

### 1.3 Data Extraction

#### `extracted_data` Table
```sql
CREATE TABLE extracted_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  field_name VARCHAR(100) NOT NULL, -- e.g., 'shipper_name', 'invoice_number'
  field_label VARCHAR(150), -- e.g., 'Shipper Name'
  extracted_value TEXT,
  data_type VARCHAR(20), -- 'string', 'number', 'date', 'currency'
  confidence_score DECIMAL(3,2), -- 0.00 to 1.00
  is_corrected BOOLEAN DEFAULT false,
  corrected_value TEXT,
  correction_user_id UUID REFERENCES users(id),
  corrected_at TIMESTAMP,
  validation_status VARCHAR(20) DEFAULT 'unvalidated', -- 'unvalidated', 'valid', 'invalid'
  validation_error TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (document_id) REFERENCES documents(id) ON DELETE CASCADE,
  INDEX idx_document_id_field (document_id, field_name),
  INDEX idx_confidence_score (confidence_score),
  INDEX idx_validation_status (validation_status)
);
```

#### `extraction_field_mappings` Table
```sql
CREATE TABLE extraction_field_mappings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_type VARCHAR(50) NOT NULL,
  field_name VARCHAR(100) NOT NULL,
  field_label VARCHAR(150),
  data_type VARCHAR(20), -- 'string', 'number', 'date', 'currency', 'array'
  is_required BOOLEAN DEFAULT false,
  display_order INT,
  validation_regex VARCHAR(500),
  validation_rules JSONB, -- Complex validation
  help_text TEXT,
  example_value VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  PRIMARY KEY (document_type, field_name),
  INDEX idx_document_type (document_type)
);
```

---

### 1.4 Processing & Logging

#### `processing_logs` Table
```sql
CREATE TABLE processing_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
  process_type VARCHAR(50) NOT NULL, -- 'ocr', 'extraction', 'validation', 'export'
  status VARCHAR(20) NOT NULL, -- 'started', 'completed', 'failed'
  duration_ms INT,
  error_message TEXT,
  metadata JSONB, -- Additional info
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_document_id (document_id),
  INDEX idx_process_type (process_type),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at)
);
```

#### `audit_logs` Table
```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  entity_type VARCHAR(50) NOT NULL, -- 'document', 'extraction_data', 'user'
  entity_id UUID NOT NULL,
  action VARCHAR(50) NOT NULL, -- 'create', 'update', 'delete', 'export'
  old_values JSONB,
  new_values JSONB,
  ip_address VARCHAR(50),
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_user_id (user_id),
  INDEX idx_entity (entity_type, entity_id),
  INDEX idx_action (action),
  INDEX idx_created_at (created_at DESC)
);
```

---

### 1.5 Export & Sharing (Future)

#### `data_exports` Table
```sql
CREATE TABLE data_exports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  export_type VARCHAR(20) NOT NULL, -- 'csv', 'excel', 'json', 'xml'
  document_ids UUID[] NOT NULL,
  file_path VARCHAR(1000),
  file_size_bytes INT,
  status VARCHAR(20) NOT NULL DEFAULT 'processing', -- 'processing', 'completed', 'failed'
  row_count INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  
  INDEX idx_user_id (user_id),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at)
);
```

---

## 2. Document Type Field Mappings

### 2.1 Bill of Lading (B/L)

#### Common Fields for Extraction
```json
{
  "document_type": "bill_of_lading",
  "fields": [
    {
      "field_name": "bl_number",
      "field_label": "B/L Number",
      "data_type": "string",
      "is_required": true,
      "display_order": 1,
      "example_value": "BL123456789"
    },
    {
      "field_name": "shipper_name",
      "field_label": "Shipper Name",
      "data_type": "string",
      "is_required": true,
      "display_order": 2
    },
    {
      "field_name": "shipper_address",
      "field_label": "Shipper Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "consignee_name",
      "field_label": "Consignee Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "consignee_address",
      "field_label": "Consignee Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "vessel_name",
      "field_label": "Vessel/Flight Name",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "voyage_number",
      "field_label": "Voyage Number",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "port_of_loading",
      "field_label": "Port of Loading",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "port_of_discharge",
      "field_label": "Port of Discharge",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "goods_description",
      "field_label": "Description of Goods",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "total_packages",
      "field_label": "Total Packages/Units",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "gross_weight_kg",
      "field_label": "Gross Weight (KG)",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "measurement_cbm",
      "field_label": "Measurement (CBM)",
      "data_type": "number",
      "is_required": false
    },
    {
      "field_name": "freight_charges",
      "field_label": "Freight Charges",
      "data_type": "currency",
      "is_required": false
    },
    {
      "field_name": "currency",
      "field_label": "Currency",
      "data_type": "string",
      "is_required": false,
      "example_value": "USD"
    },
    {
      "field_name": "issue_date",
      "field_label": "Date of Issue",
      "data_type": "date",
      "is_required": true,
      "validation_regex": "^\\d{1,2}-\\w{3}-\\d{4}$"
    }
  ]
}
```

### 2.2 Commercial Invoice

```json
{
  "document_type": "commercial_invoice",
  "fields": [
    {
      "field_name": "invoice_number",
      "field_label": "Invoice Number",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "invoice_date",
      "field_label": "Invoice Date",
      "data_type": "date",
      "is_required": true
    },
    {
      "field_name": "seller_name",
      "field_label": "Seller/Exporter Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "seller_address",
      "field_label": "Seller Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "buyer_name",
      "field_label": "Buyer/Importer Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "buyer_address",
      "field_label": "Buyer Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "po_reference",
      "field_label": "PO Reference Number",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "line_items",
      "field_label": "Line Items",
      "data_type": "array",
      "is_required": true,
      "sub_fields": [
        { "name": "item_description", "label": "Item Description" },
        { "name": "item_code", "label": "Item Code/SKU" },
        { "name": "quantity", "label": "Quantity", "data_type": "number" },
        { "name": "unit", "label": "Unit of Measurement" },
        { "name": "unit_price", "label": "Unit Price", "data_type": "currency" },
        { "name": "total_price", "label": "Total Price", "data_type": "currency" }
      ]
    },
    {
      "field_name": "subtotal",
      "field_label": "Subtotal",
      "data_type": "currency",
      "is_required": true
    },
    {
      "field_name": "freight_charges",
      "field_label": "Freight Charges",
      "data_type": "currency",
      "is_required": false
    },
    {
      "field_name": "insurance_charges",
      "field_label": "Insurance Charges",
      "data_type": "currency",
      "is_required": false
    },
    {
      "field_name": "other_charges",
      "field_label": "Other Charges",
      "data_type": "currency",
      "is_required": false
    },
    {
      "field_name": "total_amount",
      "field_label": "Total Amount",
      "data_type": "currency",
      "is_required": true
    },
    {
      "field_name": "currency",
      "field_label": "Currency",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "payment_terms",
      "field_label": "Payment Terms",
      "data_type": "string",
      "is_required": false,
      "example_value": "Net 30"
    },
    {
      "field_name": "incoterms",
      "field_label": "Incoterms",
      "data_type": "string",
      "is_required": false,
      "example_value": "FOB"
    }
  ]
}
```

### 2.3 Packing List

```json
{
  "document_type": "packing_list",
  "fields": [
    {
      "field_name": "packing_list_number",
      "field_label": "Packing List Number",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "date",
      "field_label": "Date",
      "data_type": "date",
      "is_required": true
    },
    {
      "field_name": "supplier_name",
      "field_label": "Supplier Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "supplier_address",
      "field_label": "Supplier Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "buyer_name",
      "field_label": "Buyer Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "po_number",
      "field_label": "PO Number",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "packages",
      "field_label": "Packages",
      "data_type": "array",
      "is_required": true,
      "sub_fields": [
        { "name": "package_number", "label": "Package #" },
        { "name": "contents", "label": "Contents/Items" },
        { "name": "quantity", "label": "Quantity", "data_type": "number" },
        { "name": "unit", "label": "Unit" },
        { "name": "unit_weight", "label": "Unit Weight", "data_type": "number" },
        { "name": "total_weight", "label": "Total Weight", "data_type": "number" },
        { "name": "dimensions", "label": "Dimensions (LxWxH cm)" }
      ]
    },
    {
      "field_name": "total_packages_count",
      "field_label": "Total Number of Packages",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "total_weight_kg",
      "field_label": "Total Weight (KG)",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "total_cbm",
      "field_label": "Total CBM",
      "data_type": "number",
      "is_required": false
    },
    {
      "field_name": "shipping_marks",
      "field_label": "Shipping Marks",
      "data_type": "string",
      "is_required": false
    }
  ]
}
```

### 2.4 Certificate of Origin

```json
{
  "document_type": "certificate_of_origin",
  "fields": [
    {
      "field_name": "certificate_number",
      "field_label": "Certificate Number",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "issue_date",
      "field_label": "Issue Date",
      "data_type": "date",
      "is_required": true
    },
    {
      "field_name": "exporter_name",
      "field_label": "Exporter Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "exporter_country",
      "field_label": "Exporter Country",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "goods_origin_country",
      "field_label": "Country of Origin",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "importer_name",
      "field_label": "Importer/Consignee Name",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "goods_description",
      "field_label": "Description of Goods",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "hs_code",
      "field_label": "HS Code",
      "data_type": "string",
      "is_required": true,
      "validation_regex": "^\\d{4,10}$"
    },
    {
      "field_name": "quantity",
      "field_label": "Quantity",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "invoice_number",
      "field_label": "Invoice Number",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "certifying_body",
      "field_label": "Certifying Authority",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "signatories",
      "field_label": "Authorized Signatories",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "validity_from",
      "field_label": "Valid From",
      "data_type": "date",
      "is_required": false
    },
    {
      "field_name": "validity_to",
      "field_label": "Valid Until",
      "data_type": "date",
      "is_required": false
    }
  ]
}
```

### 2.5 Shipping Bill (Bill of Export)

```json
{
  "document_type": "shipping_bill",
  "fields": [
    {
      "field_name": "shipping_bill_number",
      "field_label": "Shipping Bill Number",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "date_of_export",
      "field_label": "Date of Export",
      "data_type": "date",
      "is_required": true
    },
    {
      "field_name": "exporter_name",
      "field_label": "Export House Name",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "exporter_address",
      "field_label": "Export House Address",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "exporter_gst_number",
      "field_label": "GST Registration Number",
      "data_type": "string",
      "is_required": false
    },
    {
      "field_name": "port_of_shipment",
      "field_label": "Port of Shipment",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "foreign_port_of_discharge",
      "field_label": "Foreign Port of Discharge",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "description_of_goods",
      "field_label": "Description of Goods",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "hs_code",
      "field_label": "HS Code",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "quantity",
      "field_label": "Quantity",
      "data_type": "number",
      "is_required": true
    },
    {
      "field_name": "unit_of_measurement",
      "field_label": "Unit",
      "data_type": "string",
      "is_required": true
    },
    {
      "field_name": "fob_value",
      "field_label": "FOB Value (USD)",
      "data_type": "currency",
      "is_required": true
    },
    {
      "field_name": "shipping_bill_value",
      "field_label": "Shipping Bill Value",
      "data_type": "currency",
      "is_required": true
    }
  ]
}
```

---

## 3. Validation Rules

### 3.1 Data Type Validations

```javascript
{
  "string": {
    "min_length": 1,
    "max_length": 500,
    "allowed_chars": "alphanumeric + spaces + common symbols"
  },
  "number": {
    "min": 0,
    "max": 999999999,
    "decimal_places": 2,
    "pattern": "^\\d+(\\.\\d{1,2})?$"
  },
  "date": {
    "format": "DD-MMM-YYYY or YYYY-MM-DD",
    "min_date": "1900-01-01",
    "max_date": "2100-12-31",
    "cannot_be_future": true  // For historical documents
  },
  "currency": {
    "format": "numeric with 2 decimals",
    "min": 0,
    "max": 999999999.99
  }
}
```

### 3.2 Field-Specific Rules

```javascript
{
  "gst_number": {
    "pattern": "^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[1-9A-Z]{1}Z[0-9A-Z]{1}$",
    "error_message": "Invalid GST number format"
  },
  "pan_number": {
    "pattern": "^[A-Z]{5}[0-9]{4}[A-Z]{1}$",
    "error_message": "Invalid PAN format"
  },
  "hs_code": {
    "pattern": "^\\d{4,10}$",
    "error_message": "HS Code must be 4-10 digits"
  },
  "phone": {
    "pattern": "^[0-9]{7,15}$",
    "error_message": "Invalid phone number"
  },
  "email": {
    "pattern": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
    "error_message": "Invalid email address"
  }
}
```

---

## 4. Data Quality Metrics

### 4.1 Extraction Accuracy

```
Accuracy Score = (Correctly Extracted Fields / Total Fields) × 100

Target for MVP:
- Commercial Invoice: 90%+
- Bill of Lading: 85%+
- Packing List: 88%+
- Certificate of Origin: 85%+
```

### 4.2 Confidence Levels

```
High: 0.95 - 1.00  (Trust extracted value)
Medium: 0.80 - 0.94 (Review recommended)
Low: 0.00 - 0.79   (Manual entry suggested)
```

---

## 5. Data Migration Strategy

### 5.1 Initial Data Import (Future)

When integrating with existing systems, map legacy data to new schema:

```
Legacy System → Mapping → New Database
- Old field names → New standardized names
- Date format conversion
- Currency conversion
- Reference ID mapping
```

### 5.2 Data Export Formats

#### CSV Export
- Header row with field labels
- UTF-8 encoding
- Comma delimiter
- Quoted fields with special characters

#### JSON Export
```json
{
  "export_date": "2026-02-15T10:30:00Z",
  "total_records": 100,
  "records": [
    {
      "document_id": "uuid",
      "document_type": "bill_of_lading",
      "extracted_data": {
        "bl_number": "value",
        "shipper_name": "value"
      }
    }
  ]
}
```

#### Excel Export
- Multiple worksheets (one per document type)
- Formatted headers
- Auto-fit columns
- Summary sheet with statistics

---

## 6. Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-02-15 | Initial data model with 5 document types |

---

**Next Steps:**
1. Define specific validation rules for each field
2. Create Prisma schema implementation
3. Set up database migrations
4. Implement data import/export utilities

