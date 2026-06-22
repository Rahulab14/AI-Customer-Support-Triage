# AI Customer Support Triage System

## Overview

This project automates customer support ticket triage using Anthropic Claude AI. Instead of manually reading and categorizing hundreds of support tickets, the system processes an entire batch of tickets in a single LLM call, stores results in SQLite, supports human feedback corrections, and generates category-wise accuracy reports.

The goal is to create a production-style AI workflow with:

* Batch ticket classification
* SQLite persistence
* Human feedback loop
* Accuracy monitoring
* Operational statistics

---

## Features

### 1. Batch Ticket Classification

**POST /triage**

Processes multiple support tickets using a single Claude API call and returns:

* Category
* Priority
* Assigned Team
* Confidence Score

Benefits:

* Lower token usage
* Faster processing
* Reduced API cost
* Consistent classifications

---

### 2. Operational Statistics

**GET /triage/stats**

Returns:

* Total tickets processed
* Processing time
* Token usage
* Category distribution

Useful for monitoring system performance.

---

### 3. Human Feedback Endpoint

**POST /triage/:id/feedback**

Allows support agents to correct AI classifications.

Stores:

* Original AI decision
* Human-corrected decision
* Delta between predictions and corrections

This creates a feedback loop for future model improvements.

---

### 4. Accuracy Reporting

**GET /triage/accuracy**

Generates category-level performance metrics.

Shows:

* Total reviewed tickets
* Correct predictions
* Incorrect predictions
* Accuracy percentage
* Most frequently misclassified categories

Output is also saved to:

```bash
accuracy_report.json
```

---

# Tech Stack

| Technology     | Purpose               |
| -------------- | --------------------- |
| Node.js        | Runtime               |
| Express.js     | REST API              |
| Claude Sonnet  | Ticket Classification |
| SQLite         | Database              |
| better-sqlite3 | SQLite Driver         |
| dotenv         | Environment Variables |

---

# Project Structure

```bash
project-root/
│
├── server.js
├── package.json
├── .env
├── .gitignore
│
├── db/
│   └── db.js
│
├── services/
│   ├── triage.service.js
│   ├── feedback.service.js
│   └── accuracy.service.js
│
├── routes/
│   └── triage.routes.js
│
├── outputs/
│   ├── triage_results.json
│   └── accuracy_report.json
│
└── README.md
```

---

# Database Schema

## Tickets Table

```sql
CREATE TABLE tickets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    description TEXT,
    ai_category TEXT,
    ai_priority TEXT,
    ai_team TEXT,
    confidence REAL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## Feedback Table

```sql
CREATE TABLE feedback (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    ticket_id INTEGER,
    human_category TEXT,
    human_priority TEXT,
    human_team TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(ticket_id) REFERENCES tickets(id)
);
```

---

# Environment Variables

Create a `.env` file:

```env
PORT=3000
ANTHROPIC_API_KEY=your_api_key_here
CLAUDE_MODEL=claude-3-5-sonnet-20241022
```

---

# Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/ai-customer-support-triage.git

cd ai-customer-support-triage
```

### Install Dependencies

```bash
npm install
```

### Required Packages

```bash
npm install express dotenv axios better-sqlite3
```

### Start Server

```bash
npm start
```

or

```bash
node server.js
```

Server runs on:

```bash
http://localhost:3000
```

---

# API Documentation

---

## POST /triage

Classify a batch of support tickets.

### Request

```json
{
  "tickets": [
    {
      "title": "Cannot login",
      "description": "User unable to access dashboard"
    },
    {
      "title": "Payment failed",
      "description": "Credit card charge unsuccessful"
    }
  ]
}
```

---

### Response

```json
{
  "processed": 2,
  "results": [
    {
      "ticket_id": 1,
      "category": "Authentication",
      "priority": "High",
      "team": "Support",
      "confidence": 0.96
    }
  ]
}
```

---

### CURL Example

```bash
curl -X POST http://localhost:3000/triage \
-H "Content-Type: application/json" \
-d @tickets.json
```

---

## GET /triage/stats

Returns operational metrics.

### CURL Example

```bash
curl http://localhost:3000/triage/stats
```

### Response

```json
{
  "totalTickets": 50,
  "processingTimeMs": 2140,
  "tokensUsed": 3812,
  "categoryDistribution": {
    "Billing": 14,
    "Authentication": 10,
    "Bug": 12,
    "Feature Request": 14
  }
}
```

---

## POST /triage/:id/feedback

Submit human corrections.

### Request

```json
{
  "human_category": "Billing",
  "human_priority": "High",
  "human_team": "Finance"
}
```

---

### CURL Example

```bash
curl -X POST http://localhost:3000/triage/1/feedback \
-H "Content-Type: application/json" \
-d '{
      "human_category":"Billing",
      "human_priority":"High",
      "human_team":"Finance"
    }'
```

---

### Response

```json
{
  "message": "Feedback saved successfully",
  "delta": {
    "categoryChanged": true,
    "priorityChanged": false,
    "teamChanged": true
  }
}
```

---

## GET /triage/accuracy

Generate category-level accuracy report.

### CURL Example

```bash
curl http://localhost:3000/triage/accuracy
```

---

### Response

```json
{
  "overallAccuracy": 82.5,
  "categories": [
    {
      "category": "Billing",
      "total": 12,
      "correct": 10,
      "incorrect": 2,
      "accuracy": 83.33
    },
    {
      "category": "Authentication",
      "total": 8,
      "correct": 7,
      "incorrect": 1,
      "accuracy": 87.5
    }
  ]
}
```

---

# Prompt Engineering Strategy

The system sends all tickets in a single Claude request.

Prompt structure:

```text
You are a support triage assistant.

For each ticket classify:
1. Category
2. Priority
3. Assigned Team
4. Confidence Score

Return ONLY valid JSON.

Tickets:
[ ... ]
```

### Why Temperature = 0?

* Deterministic output
* Consistent classifications
* Easier JSON parsing
* Better reproducibility
* Reduced hallucinations

---

# Output Files

Generated after execution:

## triage_results.json

Contains all classified tickets.

Example:

```json
[
  {
    "ticket_id": 1,
    "category": "Billing",
    "priority": "High"
  }
]
```

---

## accuracy_report.json

Contains full accuracy metrics.

Example:

```json
{
  "overallAccuracy": 82.5
}
```

---

# Known Limitations

* Depends on Claude API availability
* Human feedback required before accuracy reporting
* Large ticket batches may require prompt chunking
* No authentication layer implemented

---

# Assignment Deliverables Checklist

* [x] POST /triage
* [x] GET /triage/stats
* [x] POST /triage/:id/feedback
* [x] GET /triage/accuracy
* [x] SQLite Integration
* [x] better-sqlite3 Usage
* [x] Human Feedback Loop
* [x] Accuracy Report Generation
* [x] triage_results.json
* [x] accuracy_report.json
* [x] README Documentation
* [x] Environment Variables
* [x] Sample CURL Commands

---

# Author

Kalvium AI Customer Support Triage Assignment

Built using Node.js, Express.js, Claude AI, SQLite, and better-sqlite3.
