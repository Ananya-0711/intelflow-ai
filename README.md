<div align="center">

# 🤖 IntelFlow AI

### Daily AI & Enterprise Intelligence Pipeline

*From scattered news to actionable intelligence — automatically.*

![Version](https://img.shields.io/badge/Version-1.1-2563EB?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-MVP-success?style=for-the-badge)

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![RSS](https://img.shields.io/badge/RSS-F88900?style=for-the-badge&logo=rss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Collect • Process • Analyze • Deliver • Monitor**

[Overview](#-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Demonstration](#-project-demonstration) •
[Setup](#-installation--setup) •
[Docker](#-docker-deployment) •
[Roadmap](#-future-roadmap)

</div>

---

## 📌 Overview

**IntelFlow AI** is an AI-powered intelligence automation system designed to transform scattered news articles into concise, prioritized, and actionable daily intelligence reports.

The system automatically collects news from multiple RSS sources, preprocesses the collected data, and leverages Google Gemini to identify important developments in artificial intelligence, machine learning, enterprise analytics, and automation.

Instead of manually browsing multiple news platforms, users can receive a professionally formatted intelligence newsletter directly in their inbox every morning.

The project combines **workflow automation, data preprocessing, generative AI, enterprise intelligence, and execution monitoring** into a single end-to-end pipeline.

---

## 🎯 Problem Statement

The rapid growth of artificial intelligence makes it increasingly difficult for students, developers, researchers, and enterprise professionals to stay informed.

Traditional news consumption involves:

- Manually browsing multiple platforms.
- Reading repetitive or irrelevant articles.
- Identifying important technological developments.
- Understanding their potential business implications.
- Spending significant time on information gathering.

IntelFlow AI addresses these challenges through automated information collection, intelligent filtering, AI-driven analysis, and personalized intelligence delivery.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| ⏰ Scheduled Automation | Configured to execute daily at 8 AM IST |
| 🌐 Multi-Source Ingestion | Collects articles from three RSS news sources |
| 🔍 Temporal Filtering | Retains articles from the previous 24 hours |
| 🧹 Deduplication | Removes articles with duplicate titles |
| 📊 Data Preprocessing | Sorts, limits, and aggregates news articles |
| 🧠 AI Intelligence | Uses Google Gemini for contextual analysis |
| 🎯 Relevance Scoring | Ranks stories on a scale of 0–100 |
| 🏢 Enterprise Insights | Explores potential enterprise analytics applications |
| 📝 Interview Preparation | Generates three technical interview questions |
| 📧 HTML Newsletter | Delivers professionally formatted email reports |
| 📈 Execution Monitoring | Maintains execution logs in Google Sheets |
| 🚨 Error Notifications | Configured failure alerts through an Error Trigger |
| 🐳 Self-Hosted Deployment | Runs independently using Docker |
| 💾 Persistent Storage | Preserves workflow data through Docker volumes |

---

## 🛠️ Technology Stack

<div align="center">

| Technology | Role |
|:---:|---|
| <img src="https://cdn.simpleicons.org/n8n/EA4B71" width="35"/> **n8n** | Workflow orchestration |
| <img src="https://cdn.simpleicons.org/googlegemini/4285F4" width="35"/> **Google Gemini** | Generative AI and intelligence analysis |
| <img src="https://cdn.simpleicons.org/rss/F88900" width="35"/> **RSS** | External news ingestion |
| <img src="https://cdn.simpleicons.org/gmail/EA4335" width="35"/> **Gmail SMTP** | Email delivery |
| <img src="https://cdn.simpleicons.org/googlesheets/34A853" width="35"/> **Google Sheets** | Execution monitoring |
| <img src="https://cdn.simpleicons.org/html5/E34F26" width="35"/> **HTML5** | Newsletter structure |
| <img src="https://cdn.simpleicons.org/css/663399" width="35"/> **CSS** | Newsletter styling |
| <img src="https://cdn.simpleicons.org/json/808080" width="35"/> **JSON** | Portable workflow configuration |
| <img src="https://cdn.simpleicons.org/docker/2496ED" width="35"/> **Docker** | Containerization and self-hosted deployment |
| <img src="https://cdn.simpleicons.org/docker/2496ED" width="35"/> **Docker Compose** | Container configuration and orchestration |

</div>

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    A["⏰ Schedule Trigger<br/>8 AM IST"]

    subgraph INGESTION["1. Data Ingestion"]
        B["Google News"]
        C["OpenAI News"]
        D["Hacker News"]
    end

    subgraph PROCESSING["2. Data Preprocessing"]
        E["Merge Articles"]
        F["24-Hour Filter"]
        G["Remove Duplicate Titles"]
        H["Sort by Publication Date"]
        I["Limit to 30 Articles"]
        J["Aggregate Articles"]
    end

    subgraph INTELLIGENCE["3. AI Intelligence Layer"]
        K["Basic LLM Chain"]
        L["Google Gemini"]
        K -.-> L
        L -.-> K
    end

    subgraph DELIVERY["4. Delivery and Monitoring"]
        M["HTML Newsletter"]
        N["Gmail SMTP"]
        O["Google Sheets Logs"]
    end

    subgraph ERROR["5. Error Handling"]
        P["Error Trigger"]
        Q["Failure Notification"]
        P --> Q
    end

    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E

    E --> F --> G --> H --> I --> J
    J --> K
    K --> M --> N --> O

    classDef trigger fill:#7C3AED,color:#fff,stroke:#6D28D9
    classDef source fill:#EA580C,color:#fff,stroke:#C2410C
    classDef process fill:#2563EB,color:#fff,stroke:#1D4ED8
    classDef ai fill:#0891B2,color:#fff,stroke:#0E7490
    classDef delivery fill:#16A34A,color:#fff,stroke:#15803D
    classDef error fill:#DC2626,color:#fff,stroke:#B91C1C

    class A trigger
    class B,C,D source
    class E,F,G,H,I,J process
    class K,L ai
    class M,N,O delivery
    class P,Q error
```

The Error Trigger is associated with the main workflow through n8n workflow settings rather than a direct node connection.

---

## ⚙️ Workflow Implementation

### 01 — Automated Scheduling

The Schedule Trigger is configured to initiate the workflow every morning at **8:00 AM IST**, eliminating the need for manual execution when the hosting environment is running.

### 02 — Multi-Source News Ingestion

| Source | Focus |
|---|---|
| [Google News](https://news.google.com/) | AI-related news from multiple publishers |
| [OpenAI News](https://openai.com/news/) | AI research and product developments |
| [Hacker News](https://news.ycombinator.com/) | Technology and developer discussions |

Three RSS Read nodes collect articles independently and combine them through a Merge node.

### 03 — Data Preprocessing

The collected articles pass through a sequential preprocessing pipeline:

```text
Raw RSS Articles
       |
       v
Merge Multiple Sources
       |
       v
Filter Last 24 Hours
       |
       v
Remove Duplicate Titles
       |
       v
Sort by Publication Date
       |
       v
Limit to 30 Articles
       |
       v
Aggregate into JSON
```

The aggregated dataset contains article titles, links, publication dates, and available content snippets.

Limiting the input to 30 articles helps control the amount of data sent to the language model, reducing unnecessary token consumption.

### 04 — AI Intelligence Generation

Google Gemini processes the aggregated dataset using a structured prompt designed to perform:

- Topic relevance filtering.
- Event-based grouping.
- News categorization.
- Contextual summarization.
- Enterprise relevance scoring.
- Potential business impact analysis.
- Technical interview question generation.

Articles are categorized into:

| Category | Focus |
|---|---|
| AI Models | Model releases and capabilities |
| AI Agents | Agentic systems and intelligent automation |
| Enterprise AI | Business applications of artificial intelligence |
| Research | Scientific and technological developments |
| Tools | Developer platforms and AI frameworks |
| Regulation | AI governance and policy |

The model selects up to five relevant stories and ranks them using an AI-generated relevance score between 0 and 100.

The scoring considers enterprise impact, innovation, and relevance to data analytics.

### 05 — Intelligent Report Delivery

The AI-generated report is delivered as an HTML email newsletter containing:

- Executive summary
- Top AI developments
- News categories
- Relevance scores
- Concise article summaries
- Potential enterprise impact
- Original article links
- Technical interview corner

The enterprise impact section explores potential applications and implications for enterprise analytics organizations such as Teradata.

### 06 — Execution Monitoring

Google Sheets acts as a lightweight execution monitoring system.

| Field | Description |
|---|---|
| Execution_ID | Workflow execution identifier within an n8n instance |
| Date | Execution date |
| Time | Execution time |
| Articles_Analyzed | Number of articles supplied to Gemini |
| Status | SMTP email submission status |

This provides execution traceability without storing the complete HTML report.

### 07 — Error Handling

An Error Trigger branch is configured to send an automated failure notification containing:

- Workflow name
- Execution ID
- Failed node
- Date and time
- Error message
- Failure status

This improves operational visibility and helps identify failed workflow executions.

The notification format and email delivery have been tested using sample error data. Automatic failure-trigger validation remains pending.

---

## 📸 Project Demonstration

The following screenshots demonstrate IntelFlow AI's end-to-end execution, AI-generated intelligence reports, execution monitoring, error notifications, and self-hosted Docker deployment.

### 🔄 End-to-End Automation Workflow

Successfully executed on a self-hosted n8n Docker instance, integrating multiple RSS sources, data preprocessing, Google Gemini, Gmail SMTP, and Google Sheets.

![Automation Workflow](screenshots/workflow.png)

#### Execution Statistics

<div align="center">

| Processing Stage | Article Count |
|---|---:|
| Raw articles collected | 1,589 |
| Articles after 24-hour filtering | 102 |
| Articles after deduplication | 102 |
| Articles supplied to Gemini | 30 |
| Intelligence stories generated | 5 |

</div>

The preprocessing pipeline reduced the number of articles submitted to the LLM by approximately **98.1%** in this execution, helping control input volume and processing costs.

---

### 📰 AI-Generated Intelligence Newsletter

A professionally formatted HTML newsletter containing an executive summary, categorized AI developments, relevance scores, enterprise insights, and original article links.

![Newsletter Overview](screenshots/newsletter-overview.png)

<details>
<summary><b>📖 View Complete Intelligence Report</b></summary>

### 1. AI Regulation

![AI Regulation](screenshots/newsletter-article-1.png)

### 2. AI Agents

![AI Agents](screenshots/newsletter-article-2.png)

### 3. Enterprise AI

![Enterprise AI](screenshots/newsletter-article-3.png)

### 4. AI Research

![AI Research](screenshots/newsletter-article-4.png)

### 5. Real-World AI Deployment

![AI Deployment](screenshots/newsletter-article-5.png)

</details>

---

### 🧠 Technical Interview Corner

Context-aware technical interview questions generated from the latest AI developments, connecting theoretical knowledge with real-world enterprise applications.

![Technical Interview Corner](screenshots/interview-corner.png)

---

### 📊 Execution Monitoring

Google Sheets-based execution tracking records execution identifiers, timestamps, article counts, and SMTP submission status.

<div align="center">

<img src="screenshots/execution-logs.png" alt="Execution Logs" width="850"/>

</div>

The demonstrated execution logs contain six successful email submissions, each processing 30 articles.

The status `Email Accepted` indicates successful SMTP acceptance rather than guaranteed inbox delivery.

---

### 🚨 Error Monitoring

A sample failure notification generated using test execution data, demonstrating the error notification format and troubleshooting information.

![Error Notification](screenshots/error-notification.png)

<details>
<summary><b>🔍 View Detailed Error Information</b></summary>

![Error Details](screenshots/error-details.png)

</details>

---

### 🐳 Self-Hosted Docker Deployment

IntelFlow AI has been successfully migrated from n8n Cloud to a self-hosted Docker environment.

| Configuration | Details |
|---|---|
| Docker Version | 29.7.2 |
| n8n Version | 3.5.6 |
| Container | `intelflow-n8n` |
| Local Port | 5678 |
| Timezone | Asia/Kolkata |
| Persistent Storage | Docker Volume |
| Local Pipeline Execution | Successful |

![Docker Deployment](screenshots/docker-deployment.png)

> **Note:** These screenshots demonstrate actual project outputs and tested functionality. AI-generated news summaries, relevance scores, and enterprise insights may require independent factual verification. The error notification uses sample data.

---

## 📂 Repository Structure

```text
intelflow-ai/
│
├── screenshots/
│   ├── workflow.png
│   ├── newsletter-overview.png
│   ├── newsletter-article-1.png
│   ├── newsletter-article-2.png
│   ├── newsletter-article-3.png
│   ├── newsletter-article-4.png
│   ├── newsletter-article-5.png
│   ├── interview-corner.png
│   ├── execution-logs.png
│   ├── error-notification.png
│   ├── error-details.png
│   └── docker-deployment.png
│
├── intelflow-ai-workflow.json
├── docker-compose.yml
├── .gitignore
├── README.md
└── LICENSE
```

| File / Directory | Purpose |
|---|---|
| `intelflow-ai-workflow.json` | Importable n8n automation workflow |
| `docker-compose.yml` | Self-hosted n8n container configuration |
| `screenshots/` | Project demonstrations and execution evidence |
| `.gitignore` | Excludes local data and sensitive configuration files |
| `README.md` | Project documentation and setup instructions |
| `LICENSE` | MIT open-source license |

---

## 🚀 Installation & Setup

### Prerequisites

- n8n Cloud account or self-hosted n8n instance
- Google Gemini API credentials
- Gmail account with two-step verification and an App Password
- Google Sheets account
- Docker and Docker Compose for self-hosted deployment

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ananya-0711/intelflow-ai.git
cd intelflow-ai
```

### Step 2: Import the Workflow

1. Open n8n.
2. Create a new workflow.
3. Select Import from File.
4. Upload `intelflow-ai-workflow.json`.

### Step 3: Configure Credentials

| Service | Configuration |
|---|---|
| Google Gemini | Gemini API credentials |
| Gmail SMTP | Gmail address and App Password |
| Google Sheets | Google OAuth2 credentials |

Select an available Gemini model supported by your API credentials.

### Step 4: Configure SMTP

| Parameter | Value |
|---|---|
| Host | smtp.gmail.com |
| Port | 465 |
| SSL/TLS | Enabled |
| Username | Your Gmail address |
| Password | Google App Password |

Replace the placeholder sender and recipient addresses in both email nodes.

### Step 5: Configure Google Sheets

Create a spreadsheet with the following column headers:

```text
Execution_ID
Date
Time
Articles_Analyzed
Status
```

Connect the spreadsheet to the Google Sheets node and verify the column mappings.

### Step 6: Configure Error Handling

Open workflow settings and associate the Error Trigger workflow.

If using the same workflow for error handling, select the imported workflow itself once available.

Test the error notification using sample data.

### Step 7: Activate Automation

- Set the timezone to `Asia/Kolkata`.
- Verify the schedule is set to 8 AM.
- Test the complete workflow.
- Publish the workflow.
- Ensure the hosting environment remains running.

---

## 🐳 Docker Deployment

![Docker](https://img.shields.io/badge/Docker-29.7.2-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-3.5.6-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Deployment](https://img.shields.io/badge/Local%20Deployment-Tested-success?style=for-the-badge)

IntelFlow AI supports self-hosted deployment using Docker, reducing dependency on the n8n Cloud subscription.

### Start the Application

```bash
git clone https://github.com/Ananya-0711/intelflow-ai.git
cd intelflow-ai

docker volume create intelflow_n8n_data
docker compose up -d
```

Access n8n at:

```text
http://localhost:5678
```

Import the workflow JSON and configure the required credentials.

If an existing n8n container already uses port 5678 or the same container name, resolve the conflict before starting Docker Compose.

### Verify the Deployment

```bash
docker --version
docker ps --filter "name=intelflow-n8n"
docker exec intelflow-n8n n8n --version
```

### Deployment Features

- Persistent Docker volume
- Automatic container restart
- IST timezone configuration
- Version-pinned n8n image configuration
- Local-only port binding
- Independent credential configuration
- Portable workflow deployment

> Local Docker deployment and end-to-end workflow execution have been tested. The Docker Compose configuration is provided, but its execution validation remains pending.

> Scheduled executions require Docker and the host machine to remain operational. Local deployment does not provide permanent 24/7 cloud availability.

---

## 🔐 Security & Responsible AI

- Public workflow configuration should contain only placeholder account information.
- API keys, passwords, and OAuth credentials must be configured separately.
- Sensitive credentials must never be committed to GitHub.
- Article content is treated as untrusted input.
- The AI prompt instructs Gemini to use only supplied article information.
- Reported facts are distinguished from potential business implications.
- The model is instructed not to fabricate statistics or article URLs.
- Personal email addresses are removed from public demonstration screenshots.
- The local n8n port is bound to localhost.

These prompt-level safeguards reduce risk but do not guarantee factual accuracy or prevent all prompt-injection attacks.

---

## 📊 Project Status

![Release](https://img.shields.io/badge/Release-v1.1-blue?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-LLM%20Automation-purple?style=flat-square)

### Core Features

- [x] Multi-source RSS ingestion
- [x] Data filtering and preprocessing
- [x] Gemini AI integration
- [x] Intelligence report generation
- [x] HTML email delivery
- [x] Google Sheets execution logging
- [x] Sample error notification testing

### Deployment & Infrastructure

- [x] n8n Cloud deployment
- [x] Scheduled workflow publishing
- [x] Self-hosted Docker deployment
- [x] Persistent Docker volume configuration
- [x] End-to-end execution on local n8n
- [x] Docker Compose configuration
- [x] Credential configuration

### Documentation

- [x] System architecture diagram
- [x] Installation and setup instructions
- [x] Docker deployment documentation
- [x] Workflow execution screenshots
- [x] Newsletter demonstration
- [x] Execution monitoring demonstration
- [x] Error notification demonstration

### Pending Validation & Enhancements

- [ ] Live scheduled execution validation
- [ ] Automatic failure-trigger validation
- [ ] Docker Compose execution validation
- [ ] Automatic retry mechanisms
- [ ] Structured AI output validation
- [ ] Permanent 24/7 cloud deployment

---

## ⚠️ Current Limitations

- Analysis is limited to available RSS article information.
- AI-generated summaries and relevance scores may require verification.
- The article limit may exclude important developments.
- Title-based deduplication cannot identify every semantically similar article.
- Direct AI-generated HTML may vary between executions.
- Error notification delivery depends on SMTP availability.
- Gemini API requests may temporarily fail due to service overload, rate limits, or model availability.
- Automatic retry and fallback mechanisms are planned enhancements.
- An empty filtered dataset may prevent downstream report generation.
- Local scheduled execution depends on the availability of the host machine.
- Execution identifiers may overlap across separate n8n instances.
- The current system is an LLM-powered automation workflow, not a fully autonomous AI agent.

---

## 🔮 Future Roadmap

| Version | Planned Enhancement |
|---|---|
| v1.2 | Permanent 24/7 cloud deployment |
| v1.3 | Retry mechanisms and stronger error recovery |
| v1.4 | Additional news sources and configurable categories |
| v1.5 | Structured JSON output and deterministic HTML templates |
| v1.6 | Semantic deduplication using embeddings |
| v1.7 | Historical intelligence and trend analytics |
| v1.8 | Interactive intelligence dashboard |
| v2.0 | RAG and agentic research capabilities |

Additional planned improvements include alternative notification channels, model fallback strategies, and independent output validation.

### Release History

| Version | Description |
|---|---|
| v1.0 | Initial n8n Cloud workflow with AI intelligence generation, email delivery, and execution monitoring |
| v1.1 | Self-hosted Docker deployment, successful local execution, Docker Compose configuration, and visual project documentation |

---

## 💡 Learning Outcomes

This project demonstrates practical experience in:

- End-to-end workflow automation
- External data ingestion
- Data preprocessing pipelines
- Generative AI integration
- Prompt engineering
- Enterprise intelligence generation
- SMTP and OAuth authentication
- Execution monitoring and traceability
- Error handling
- API reliability considerations
- Docker containerization
- Persistent storage management
- Workflow deployment and portability
- Technical documentation
- Responsible AI practices

---

## 👩‍💻 Author

<div align="center">

### Ananya Vadige

**B.Tech — Computer Science & Engineering (AI & ML)**

Passionate about Artificial Intelligence, Data Analytics,
Software Development, and Intelligent Automation.

[![GitHub](https://img.shields.io/badge/GitHub-Ananya--0711-181717?style=for-the-badge&logo=github)](https://github.com/Ananya-0711)

</div>

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

### ⭐ If you find this project useful, consider starring the repository!

**IntelFlow AI**

*Turning information into intelligence.*

Built with n8n, Google Gemini, and Docker.

</div>