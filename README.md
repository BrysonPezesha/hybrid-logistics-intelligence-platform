# Hybrid Logistics Intelligence Platform

A production-grade, Spark-based hybrid (streaming + batch) logistics analytics platform on GCP, enhanced with an AI-powered RAG assistant.

## 🚀 Overview

This platform simulates a real-world logistics company requiring:

- Real-time delivery monitoring
- Rider performance analytics
- SLA tracking
- Revenue insights
- Fraud signal detection
- AI-powered operational assistant

Built to reflect enterprise architecture patterns used in organizations leveraging Spark and Databricks-like environments.

---

## 🏗 Architecture

### Streaming Layer
Pub/Sub → Spark Structured Streaming (Dataproc) → BigQuery (Bronze)

### Batch Layer
Spark (Dataproc) → Silver → Gold tables

### Modeling
dbt (BigQuery adapter)

### AI Layer
BigQuery metrics → Embeddings → FAISS → FastAPI RAG Assistant

---

## 🧰 Tech Stack

- GCP (Pub/Sub, BigQuery, Dataproc, GCS)
- Terraform (Infrastructure as Code)
- Apache Spark (Structured Streaming + Batch)
- dbt (Analytics modeling)
- FastAPI (AI Assistant API)
- OpenAI API (LLM + embeddings)
- LangChain
- FAISS (Vector Store)

---

## 📁 Repository Structure

See folder breakdown for:
- Infrastructure
- Ingestion
- Processing
- dbt models
- AI assistant
- Orchestration
- Monitoring

---

## ⚙️ Environments

- Region: europe-west1
- Project ID: logistics-intelligence-platform-prod

---

## 🎯 Purpose

Designed to demonstrate:

- Event-driven architecture
- Hybrid data processing
- Idempotent Spark pipelines
- Data modeling best practices
- RAG over analytics
- Cloud cost control strategies
- Enterprise-ready structure