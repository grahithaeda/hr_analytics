# AWS + Neo4j GraphRAG Platform for HR Analytics

**Technical Build Requirements & Specification**  
HR / Payroll / Time & Attendance AI-Ready Data Pipeline  
**Track A: AWS — Enterprise-Scale Edition (80K–100K Employees)**

End-to-end proof of concept using **synthetic data only**: PeopleSoft/Workday-style HR, Kronos-style time & attendance, and ADP-style payroll extracts are transformed through a **medallion pipeline** (Bronze → Silver → Gold), modeled as a **tiered ontology** in a **Neo4j knowledge graph**, and exposed via **semantic (vector) search** and **graph-grounded natural-language Q&A (GraphRAG)** using **Amazon Bedrock**.

> **Important:** This project uses synthetic data only. No real employee or client data should be used at any stage.

## Overview

This repository implements a hands-on, enterprise-scale reference architecture for HR/HCM modernization, MDM, and AI-readiness assessments. The platform targets **80,000–100,000 synthetic employees** with **2 years** of realistic effective-dated history (hires, promotions, transfers, terminations, and rehires).

### Definition of Done

A working demo running against the full 80K–100K employee graph where a user can type a natural-language HR question — including one requiring multi-hop traversal across the extended ontology (e.g., *"Which job families have the highest promotion rate into management positions?"*) — into the front end and receive a **correct, graph-grounded answer** within an acceptable response time, with the **underlying Cypher query visible** for explainability.

## Architecture

```
Synthetic CSV/Parquet
        │
        ▼
  Amazon S3 (Bronze)
        │
        ▼
  AWS Glue / PySpark (Silver)
  — cleanse, entity resolution, aggregation
        │
        ├──────────────────────────────┐
        ▼                              ▼
  Neo4j (Gold)                  Lakehouse (full grain)
  — ontology-backed graph         — raw punches (~93M rows)
  — ~10–12M nodes                 — payroll transaction lines (~28M rows)
        │
        ├─ Vector index (PerformanceReview embeddings)
        │
        ▼
  Amazon Bedrock + neo4j-graphrag-python (GraphRAG)
        │
        ▼
  Streamlit or React + Lambda (Front end)
```

### Component Map

| Layer | Component | Purpose |
|-------|-----------|---------|
| Bronze | Amazon S3 (Parquet / CSV) | Raw synthetic extracts, partitioned by source system and date |
| Silver | AWS Glue (PySpark) | Cleansing, entity resolution, period-level aggregation |
| Gold | Neo4j AuraDB Professional | Ontology-backed knowledge graph, bulk-loaded via `neo4j-admin import` |
| Vector | Neo4j vector index (or OpenSearch Serverless) | Semantic search over ~150K–200K performance reviews |
| LLM | Amazon Bedrock + neo4j-graphrag-python | Text2Cypher, answer generation, grounding |
| Front end | Streamlit or React + Lambda | User-facing Q&A with query latency display |

### Graph Modeling Principle (Section 5.9)

Raw time punches and individual payroll transaction lines **must not** be loaded as graph nodes. They remain in the lakehouse at full grain. Only **aggregated summaries** (`TimecardSummary`, `PayrollSummary` — one row per employee per pay period) are loaded into Neo4j.

## Ontology

### Tier 1 — Core

- **Organizational & job structure:** LegalEntity, Division, Department, Location, JobFamily, JobProfile, Position, Grade
- **Employment & compensation:** Person, Employee, Assignment (effective-dated), CompensationRecord
- **Payroll:** PayGroup, PayPeriod, PayElement, PayrollSummary
- **Time & attendance:** Schedule, TimecardSummary, AbsenceRequest

### Tier 2 — Extended

- **Performance & skills:** PerformanceReview, Goal, Skill
- **Benefits:** BenefitPlan, BenefitEnrollment

Key modeling choices:

- **Person vs Employee** — supports rehire scenarios
- **Assignment** — effective-dated promotions, transfers, and org changes
- **REPORTS_TO** — effective-dated manager relationship on the edge

## Build Phases

| Phase | Objective | Key deliverables |
|-------|-----------|------------------|
| **1 — Bronze** | Land synthetic source data in S3 | Configurable generator; pilot at 2K–5K employees first, then scale to 80K–100K |
| **2 — Silver** | Cleanse, resolve entities, aggregate | Glue jobs; canonical employee key; PayrollSummary & TimecardSummary |
| **3 — Gold** | Bulk-load Neo4j knowledge graph | `neo4j-admin import`; constraints/indexes; 8+ validation Cypher queries |
| **4a — Vector** | Semantic search over reviews | Bedrock embeddings; vector index on PerformanceReview.review_text |
| **4b — GraphRAG** | Natural-language Q&A | Text2Cypher pipeline; 20+ question test bank (16/20 correct target) |
| **5 — Front end** | Demo application | Streamlit or React; answer + Cypher + response time display |

## Planned Repository Structure

```
hr_analytics/
├── phase-1-bronze/          # Synthetic data generator, S3 landing
├── phase-2-silver/          # AWS Glue PySpark transformation jobs
├── phase-3-gold/            # Neo4j schema, bulk import, validation queries
├── phase-4a-vector/         # Embedding generation and vector index
├── phase-4b-graphrag/       # Bedrock GraphRAG / Text2Cypher service
├── phase-5-frontend/        # Streamlit or React demo app
└── docs/                    # Architecture, runbook, sizing/cost guidance
```

## Data Volume Targets (~90K employees, 2 years biweekly)

| Entity | Approx. volume | Graph or lakehouse |
|--------|----------------|--------------------|
| Person | ~95,000 | Graph |
| Employee | ~97,000 | Graph |
| Assignment | ~230,000 | Graph |
| CompensationRecord | ~200,000 | Graph |
| PayrollSummary | ~4,680,000 | Graph |
| TimecardSummary | ~4,680,000 | Graph |
| Raw payroll transaction lines | ~28,000,000 | Lakehouse only |
| Raw time punches | ~93,600,000 | Lakehouse only |
| PerformanceReview | ~180,000 | Graph + vector index |

## Prerequisites

- AWS account with S3, Glue, Bedrock, and CloudWatch access
- Amazon Bedrock model access (chat + embedding models)
- Neo4j AuraDB Professional (or sized self-hosted Neo4j on EC2)
- Python 3.10+ (`pandas`, `boto3`, `neo4j`, `neo4j-graphrag`, `Faker`, `streamlit`)
- PySpark via AWS Glue for high-volume generation and Silver processing
- `neo4j-admin` for offline bulk import (Phase 3)

## Non-Functional Requirements

- **Security:** Least-privilege IAM; no hardcoded credentials — use environment variables or AWS Secrets Manager
- **Data privacy:** Synthetic data only; demographic attributes are categorical buckets, never real PII
- **Cost control:** Tag all resources; set budget alerts; monitor Glue DPU-hours and Bedrock token spend
- **Reproducibility:** Document setup, teardown, sizing, and cost estimates for full-scale rebuild

## Reference Materials

- [Neo4j GraphAcademy](https://graphacademy.neo4j.com/) — Cypher, graph modeling, GraphRAG
- [neo4j-admin database import](https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/) — bulk import at scale
- [neo4j-partners/hands-on-lab-neo4j-and-amazon](https://github.com/neo4j-partners/hands-on-lab-neo4j-and-amazon) — Bedrock + GraphRAG integration pattern (pilot scale)

## License

Internal proof of concept — license TBD.
