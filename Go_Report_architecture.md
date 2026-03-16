# AI-Augmented Inspection Data Engine (POC)

Project Target Completion: 17 April 2026

---

# 1. System Objective

Design and implement an AI-Augmented Inspection Data Engine that automatically analyzes infrastructure inspection images and populates structured report fields.

The system:
- Ingests inspection ZIP archives from Amazon S3
- Extracts SQLite databases and image attachments
- Performs multimodal AI inference using LLaMA Scout (via Groq API)
- Produces structured defect observations
- Augments the original SQLite database
- Uploads the result back to S3
- Sends a Webhook notification to the GoReport backend

The system operates as a machine-to-machine asynchronous processing engine.

---

# 2. High Level Architecture

GoReport Backend
    |
POST /v1/process-report
    |
FastAPI Gateway
    |
Celery Queue (Redis)
    |
Processing Worker
    |-- S3 Fetch
    |-- ZIP Extraction
    |-- SQLite Parsing
    |-- Image Mapping
    |-- Prompt Builder
    |-- AI Inference (Groq)
    |-- Result Aggregation
    |-- SQLite Augmentation
    |-- S3 Upload
    |-- Webhook Notification
    |
Amazon S3 (ZIP + Output DB)

---

# 3. Core Design Principles

Asynchronous Worker Queue
API submits job → background worker executes full pipeline.

Template-Agnostic Processing
Report templates are discovered dynamically from SQLite schema.

Stateless Workers
All processing happens in temporary directories which are deleted after job completion.

Modular AI Architecture
Inference layer abstracted to support future model changes.

Normalized AI Results
Observations stored in a normalized SQLite table.

---

# 4. Technology Stack

API Layer: FastAPI  
Worker Queue: Celery  
Message Broker: Redis  
AI Inference: Groq API (LLaMA Scout multimodal)  
Data Processing: Pandas + SQLAlchemy  
Object Storage: Amazon S3  
State Database: PostgreSQL  
Container Runtime: AWS ECS Fargate  
Secrets Management: AWS Secrets Manager  
Frontend (future): React + Tailwind

---

# 5. API Specification

Endpoint:
POST /v1/process-report

Request Body:
{
  "s3_url": "string",
  "webhook_url": "string",
  "report_id": "string"
}

Response:
202 Accepted

{
  "job_id": "string",
  "status": "queued"
}

---

# 6. Job State Machine

IDLE
INGESTING
PARSING
MAPPING
STAGING
INFERENCE
AGGREGATION
AUGMENTING
EGRESS
NOTIFYING
COMPLETED

Failure state:
FAILED

---

# 7. Processing Pipeline (12 Steps)

1. S3 Ingestion – Download ZIP archive from S3
2. Extraction – Extract SQLite DBs, CSVs, attachments
3. Template Discovery – Detect report structure from tblReportItem
4. Context Resolution – PickList (taxonomy) or Free Text
5. Image Mapping – Join report tables to resolve ImageGuid
6. Asset Filtering – Use only original images
7. Inference Staging – Copy images to /ai_processing workspace
8. Prompt Construction – System prompt + metadata + image
9. AI Inference – Multimodal inference via Groq
10. Result Aggregation – Majority voting across images
11. SQLite Augmentation – Insert rows into tblReportItem_AI
12. Egress – Upload updated SQLite and send webhook

---

# 8. AI Response Validation

Strict JSON validation.

AI response
→ JSON schema validation
→ Valid → Save
→ Invalid → Mark inference failed

No retry for POC.

---

# 9. Image Processing Strategy

Inference runs per image.

Image1 → AI
Image2 → AI
Image3 → AI

Aggregator determines final result using majority voting.

If no majority → return multiple observations.

---

# 10. Template Mapping

Mapping uses normalized FieldName matching.

Source:
Auto-population fields.xlsx

Example:
"Ceiling Tiles" → Detect cracks or sagging tiles

Normalization rules:
lowercase  
remove punctuation  
trim spaces

---

# 11. Missing Image Handling

If image not found:
status = SKIPPED_NO_IMAGE

Processing continues.

---

# 12. Temporary Processing Workspace

Worker directory:
/tmp/ai-engine/job_<job_id>

Contains:
report.sqlite
taxonomy.sqlite
attachments/
ai_processing/

Directory deleted after job completion.

---

# 13. AI Metrics Logging

Stored in PostgreSQL.

Metrics recorded:
JobID
ReportID
TotalImagesProcessed
SuccessfulInferences
FailedInferences
SkippedItems
AverageConfidenceScore
TotalProcessingTime

---

# 14. Infrastructure Deployment (AWS)

API Gateway
→ FastAPI Service (ECS)
→ Redis Queue (ElastiCache)
→ Worker Containers (ECS Fargate)
→ Amazon S3 Storage

---

# 15. Security

Secrets stored in AWS Secrets Manager.

Includes:
Groq API keys
S3 credentials
Webhook tokens

---

# 16. Failure Handling

Graceful handling for:
invalid AI response
missing images
poor image quality
API failures

Pipeline continues processing remaining items.

---

# 17. Human-in-the-Loop

AI results are reviewed after processing in the GoReport portal.

Workflow:
AI Engine → Augmented SQLite → Portal → Human review.

---

# 18. Testing Strategy

Unit Tests:
taxonomy resolver
prompt builder
aggregation logic
JSON validation

Integration Tests:
S3 ingestion
SQLite joins
image extraction
AI inference wrapper
database augmentation

End-to-End Tests:
Full report ingestion
SQLite AI table validation
Webhook delivery
S3 output verification

---

# 19. Future Enhancements

AI improvements:
image quality filtering
video analysis
model fine tuning

Performance improvements:
rate limiting
parallel worker scaling
chunked report processing

Observability:
Prometheus
Grafana
distributed tracing

---

# 20. Expected Output

1. Augmented SQLite database
2. Webhook notification
3. AI processing metrics
