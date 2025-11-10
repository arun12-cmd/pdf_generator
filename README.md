# Partner Monthly & Yearly PDF Report System  
Systems-Design Document  
Version 1.0 – 2025-11-07

---

## 1. Goals & Non-Goals

| Goal ID | Description |
|---------|-------------|
| G1 | Generate a PDF report per partner per month from BigQuery analytics table. |
| G2 | Store PDF in Cloud Storage and persist metadata (partner, month, URL) in PostgreSQL. |
| G3 | Expose two REST endpoints (month & year) that return JSON containing a signed URL to the PDF plus partner info. |
| G4 | API must be consumable by HubSpot CRM (JSON, HTTPS, 99.9 % availability). |
| G5 | Provide GCP cost estimate for daily & monthly usage. |

**Non-goals**  
Real-time report generation (≤5 min delay acceptable).  
In-place editing of PDFs.  
Multi-region replication of SQL DB.

---

## 2. Functional Requirements

| FR # | Statement |
|------|-----------|
| 1 | Background worker reads partner_stats BigQuery table filtered by month timestamp column. |
| 2 | Worker transforms rows into summary metrics, renders PDF, uploads to GCS bucket. |
| 3 | Worker inserts row into PostgreSQL: partner_id, partner_name, month, gcs_url. |
| 4 | GET /v1/reports/monthly?partner_id=123&month=2025-10 returns JSON with signed URL (15 min TTL). |
| 5 | GET /v1/reports/yearly?partner_id=123&year=2025 returns JSON array of 12 monthly rows. |
| 6 | HubSpot API key authentication (header X-HubSpot-Api-Key). |

---

## 3. High-Level Architecture

┌-----------------------------┐
│  BigQuery: partner_stats   │
└------------┬----------------┘
             │  SQL (partitioned by month)
             ▼
┌-----------------------------┐
│  Cloud Run Job / Cloud      │
│  Tasks + Cloud Functions    │  (background worker)
└----┬----------------┬--------┘
     │1. Query        │2. PDF
     ▼                ▼
┌--------┐       ┌----------┐
│Cloud   │       │ Cloud    │
│Storage │       │ SQL      │
│(PDFs)  │       │(metadata)│
└---┬----┘       └----┬-----┘
    │ 3. signed URL   │
    ▼                 ▼
┌-----------------------------┐
│  Cloud Run Service          │
│  (FastAPI / Flask)          │
└------------┬----------------┘
             │
             ▼
        HubSpot CRM

---

## 4. Component Deep Dive

### 4.1 BigQuery Source Table
sql
CREATE TABLE `proj.dataset.partner_stats` (
  partner_id STRING REQUIRED,
  partner_name STRING REQUIRED,
  metric1 NUMERIC,
  metric2 NUMERIC,
  `month` DATE REQUIRED  -- always YYYY-MM-01
)
PARTITION BY
  DATE_TRUNC(month, MONTH);

### 4.2 Background Worker
**Technology**: Cloud Run Job (Docker) triggered daily at 02:00 UTC via Cloud Scheduler.  
**Language**: Python 3.12 (pandas, jinja2, weasyprint).  
**Steps**  
  1. List distinct partner_id, month where month = CURRENT_DATE() - 1 month.  
  2. For each partner:  
     a. Run SELECT * FROM partner_stats WHERE partner_id=@p AND month=@m.  
     b. Compute KPIs (growth %, rank, etc.).  
     c. Render HTML template → PDF (≤2 MB).  
     d. Upload to gs://partner-reports-prod/monthly/{partner_id}/2025/10.pdf.  
     e. Upsert row in PostgreSQL (ON CONFLICT (partner_id, month) DO UPDATE …).  
**Idempotency**: object name deterministic; GCS versioning disabled (overwrite).  
**Retry**: Cloud Run Job auto-retries up to 3×, exponential backoff.

### 4.3 PostgreSQL Schema
sql
CREATE TABLE partner_reports (
  id          SERIAL PRIMARY KEY,
  partner_id  VARCHAR(64) NOT NULL,
  partner_name VARCHAR(128) NOT NULL,
  month       DATE        NOT NULL,          -- first day of month
  gcs_url     TEXT        NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT now(),
  UNIQUE (partner_id, month)
);
CREATE INDEX idx_partner_month ON partner_reports(partner_id, month);

**Instance**: Cloud SQL for PostgreSQL 15, db-f1-micro (1 vCPU, 0.6 GB) for MVP.  
**HA**: enable in prod (adds ~50 % cost).  
**Backup**: 7-day automated, point-in-time recovery.

### 4.4 API Service
**Runtime**: Cloud Run (min instances = 1 for <100 ms cold start).  
**Framework**: FastAPI.  
**Auth**: API key stored in Secret Manager; middleware validates X-HubSpot-Api-Key.  
**Endpoints**  
 
  GET /v1/reports/monthly?partner_id=123&month=2025-10
  200 OK
  {
    "partner_id": "123",
    "partner_name": "Acme Corp",
    "month": "2025-10-01",
    "pdf_url": "https://storage.googleapis.com/...&sig=...",
    "expires_at": "2025-11-07T18:00:00Z"
  }

  GET /v1/reports/yearly?partner_id=123&year=2025
  200 OK
  {
    "partner_id": "123",
    "partner_name": "Acme Corp",
    "year": "2025",
    "reports": [
      { "month": "2025-01-01", "pdf_url": "...", "expires_at": "..." },
      ...
    ]
  }
 
**Rate-limit**: 100 req/min per key (Cloud Armor).  
**Caching**: Cloud CDN in front of signed URLs (TTL 10 min).

---

## 5. Security & Compliance
GCS bucket: uniform level access, public deny, IAM binding only to Cloud Run SA.  
SQL: private IP via VPC connector, SSL enforced.  
Secrets: API keys & DB credentials in Secret Manager.  
Data retention: PDFs kept 25 months, then lifecycle rule to delete.  
GDPR: partner_name considered personal data; encrypt DB with CMEK if required.

---

## 6. Monitoring & Alerting
Cloud Monitoring dashboard:  
  – Job success rate <95 % page.  
  – API 5xx >1 % page.  
  – GCS egress >10 GB/hr alert (cost).  
Log-based metric: jsonPayload.severity="ERROR" → Slack #alerts.  
Uptime check on /healthz every 1 min.

---

## 7. Cost Estimation (GCP)

Assumptions: 1 000 partners, 1 report/month each, PDF ≈1 MB, API 50 k calls/month.

| Service | Unit | Daily qty | Monthly qty | Unit price | Monthly cost |
|---------|------|-----------|-------------|------------|--------------|
| BigQuery | Bytes scanned | 500 MB | 15 GB | $5/TB | $0.075 |
| Cloud Run Job | vCPU-seconds | 2 000 | 60 k | $0.000024 | $1.44 |
| Cloud Run Job | GB-seconds | 4 000 | 120 k | $0.0000025 | $0.30 |
| Cloud Storage | GB stored | 1 000 MB | 1 GB | $0.020 | $0.02 |
| Cloud Storage | Class A ops | 1 000 | 30 k | $0.05/10k | $0.15 |
| Cloud SQL (db-f1-micro) | Instance hours | 24 | 720 | $0.015 | $10.80 |
| Cloud Run Service | vCPU-seconds | 30 k | 900 k | $0.000024 | $21.60 |
| Cloud Run Service | Requests | 1 700 | 50 k | $0.40/million | $0.02 |
| Secret Manager | Active versions | — | 3 | $0.06 | $0.18 |
| **Total** | | | | | **≈ $34.50 / month** |

> Add 15 % for HA SQL and redundancy → **~$40 / month**.  
> Daily cost ≈ **$1.30**.

---

## 8. Future Improvements
Move to BigQuery BI Engine + DataStudio instead of PDF for interactive dashboards.  
Parallelize worker via Pub/Sub fan-out (1 message per partner).  
Add webhook to notify HubSpot when new report is ready.  
Support multi-language PDF templates.

---

## 9. Appendix – Docker (worker) snippet
dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "main.py"]

requirements.txt  
pandas==2.1.4
weasyprint==61.2
google-cloud-bigquery==3.13.0
google-cloud-storage==2.13.0
psycopg2-binary==2.9.9

