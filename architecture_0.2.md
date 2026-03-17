# AI-Augmented Inspection Data Engine --- architecture.md

## 1. System Overview

AI‑Augmented Inspection Data Engine is an asynchronous processing
service that automates property inspection report augmentation.

The system:

1.  Receives an **S3 ZIP package** containing SQLite databases and
    inspection images.
2.  Extracts relational metadata and resolves image mappings.
3.  Uses **Groq-hosted Multimodal LLaMA Scout** to analyze inspection
    images.
4.  Generates structured inspection observations and confidence scores.
5.  Writes results into a new SQLite table `tblReportItem_AI`.
6.  Uploads the augmented database to S3.
7.  Notifies GoReport via webhook.

Architecture style: **Monolithic layered architecture optimized for POC
speed, maintainability, and extensibility.**

------------------------------------------------------------------------

# 2. Logical Architecture

GoReport → FastAPI API → Background Processing → AI Processing Engine →
S3 Storage

Processing Engine responsibilities:

1.  S3 ZIP Download
2.  ZIP Extraction
3.  SQLite Parsing
4.  Relational Mapping
5.  Image Filtering
6.  AI Inference (Groq LLaMA Scout)
7.  SQLite Augmentation
8.  Upload Augmented SQLite to S3
9.  Webhook Notification

------------------------------------------------------------------------

# 3. API Specification

### Endpoint

POST /v1/process-report

### Request

{ "s3_url": "s3://bucket/report_package.zip", "webhook_url":
"https://goreport/webhook", "report_id": "RPT_123" }

### Response

HTTP 202 Accepted

{ "job_id": "uuid", "status": "processing" }

------------------------------------------------------------------------

# 4. Processing Pipeline (12 Steps)

## 1. Ingestion

Download ZIP from S3.

## 2. Extraction

Extract into temporary directory:

/tmp/report_job_xxxx/

## 3. Template Discovery

Inspect `tblReportItem` dynamically to identify template structure.

## 4. Context Resolution

Determine:

PickList → Load taxonomy hierarchy\
Free Text → Extract user observations

## 5. Relational Mapping

Resolve image GUID using SQL JOIN.

SELECT r.ReportItemInternalID, a.AttachmentID, g.ImageGuid FROM
tblReportItem r JOIN tblReportItemAttachment a ON r.ReportItemInternalID
= a.ReportItemInternalID JOIN tblReportItemAttachmentID g ON
a.AttachmentID = g.AttachmentID;

## 6. Asset Extraction

Filter only original images.

Exclude: \*\_300* *\_800\*

## 7. Inference Staging

Copy images into:

/ai_processing/

## 8. Prompt Assembly

Prompt =

Base Prompt\
+ Template Prompt\
+ Area\
+ Element\
+ SubElement\
+ User Free Text

## 9. AI Inference

Call Groq Multimodal LLaMA Scout.

Input: Image + Prompt

Output JSON:

{ "ItemValue_AI": "Moderate cracking in mortar joints",
"ItemValue_AI_confidence": 82 }

## 10. Output Capture

Parse AI JSON response.

## 11. SQLite Augmentation

Create table if not exists.

CREATE TABLE IF NOT EXISTS tblReportItem_AI ( ReportItemID TEXT,
ItemValue_AI TEXT, ItemValue_AI_confidence INTEGER );

Insert predictions.

## 12. Egress

Upload augmented SQLite to S3 and trigger webhook.

------------------------------------------------------------------------

# 5. Folder Architecture

app/ api/ process_report.py

services/ ingestion_service.py template_service.py mapping_service.py
image_service.py inference_service.py augmentation_service.py
webhook_service.py

repositories/ sqlite_repository.py

utils/ s3_utils.py file_utils.py image_utils.py

core/ config.py logger.py constants.py

prompts/ base_prompt.txt template_default.txt

main.py

------------------------------------------------------------------------

# 6. Logging Strategy

Structured JSON logging.

Example:

{ "job_id": "RPT_123", "stage": "INFERENCE", "event": "groq_api_call",
"status": "success", "confidence": 87 }

Logs are written to STDOUT and collected by CloudWatch.

------------------------------------------------------------------------

# 7. Error Handling

Fail‑Fast strategy.

If any stage fails:

STATE → FAILED

Webhook payload example:

{ "report_id": "RPT_123", "status": "FAILED", "error_stage": "INFERENCE"
}

------------------------------------------------------------------------

# 8. Deployment Architecture

AWS Infrastructure:

AWS ECS Fargate

Components:

FastAPI Container (single container) AWS S3 (input/output storage) AWS
Secrets Manager CloudWatch Logs

Container includes:

FastAPI AI Processing Engine Groq SDK SQLite Processing Logic Background
Tasks

------------------------------------------------------------------------

# 9. Configuration (.env)

GROQ_API_KEY= S3_BUCKET= AWS_REGION= AI_PROCESSING_DIR=/ai_processing

------------------------------------------------------------------------

# 10. Incremental Implementation Plan

Phase 1 API + S3 download

Phase 2 ZIP extraction + SQLite parsing

Phase 3 Relational image mapping

Phase 4 Image filtering

Phase 5 AI inference integration

Phase 6 SQLite augmentation

Phase 7 S3 upload + webhook

------------------------------------------------------------------------

# 11. Development Strategy

Use TDD with small functions (\<100 lines).

Example development tasks:

Task 1: create download_from_s3() Task 2: create extract_zip() Task 3:
create resolve_image_guid() Task 4: create filter_original_images() Task
5: create llama_scout_inference()

------------------------------------------------------------------------

# 12. Post‑POC Enhancements

Future roadmap:

Celery worker queue Parallel inference Retryable webhook Monitoring
dashboard AI model abstraction layer Model fine‑tuning feedback loop
