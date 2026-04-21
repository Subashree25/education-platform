# Agentic AI System for Online Education Support

##  Overview

This project implements an Agentic AI system designed to handle large-scale student queries in an online education platform. The system uses an orchestrator to route queries to specialized agents, ensuring efficient and scalable support.

---

##  Problem Statement

An online education platform with 100,000+ students faces:

* High query volume
* Slow response times
* Overloaded support teams

### Solution:

**How might we build an intelligent AI system to handle student queries efficiently so that response time is reduced and learning outcomes improve?**

---

##  System Architecture

User → Orchestrator → Agents → Response

### Orchestrator

* Classifies user intent
* Routes queries to appropriate agent

---

##  Agents

###  Course Guidance Agent

* Explains concepts
* Provides learning support

###  Assignment Help Agent

* Gives hints only
* Prevents direct answers (academic integrity)

###  Technical Support Agent

* Resolves platform issues

###  Escalation Agent

* Transfers complex queries to human support

---

##  Guardrails

*  No direct answers for graded assignments
*  Protects student data privacy
*  Detects misuse attempts

---

##  Monitoring & Metrics

The system tracks:

*  Total requests
*  Misuse attempts
*  Escalation rate
*  Response time
*  Event logs

### APIs:

* `/metrics` → system performance
* `/events` → query logs
* `/alerts` → abnormal activity detection

---

##  API Endpoints

| Endpoint     | Description        |
| ------------ | ------------------ |
| GET /        | Health check       |
| POST /chat   | Main chat endpoint |
| GET /metrics | System metrics     |
| GET /events  | Logs               |
| GET /alerts  | Alerts             |

---

## 🛠️ Tech Stack

* Python
* FastAPI
* Rule-based NLP (extendable to LLM)
* Uvicorn

---

## How to Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Open:
http://127.0.0.1:8000/docs

---

## 🧪 Sample Request

```json
{
  "message": "Explain recursion"
}
```

---

##  Features

* Intelligent query routing
* Multi-agent architecture
* Academic integrity enforcement
* Real-time monitoring

---

##  Future Improvements

* LLM-based responses (OpenAI)
* Chat memory (session tracking)
* Frontend UI (React)
* Database integration

---

##  Conclusion

This Agentic AI system improves scalability, reduces support workload, and enhances student learning experience through intelligent automation.

---
