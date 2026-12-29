# Autonomous AI Data Analyst & Executive Report Agent (n8n)

An end-to-end, Telegram-controlled **AI Data Analyst Agent** built with **n8n**, **Google Gemini**, **Google Drive**, **QuickChart.io**, and **Browserless**. Upload massive CSV/Excel datasets (100k+ rows) and get instant KPI summaries, natural-language Q&A with visual charts, and executive-ready A4 PDF reports directly in Telegram.

---

## Workflow Architecture

![n8n Workflow Architecture](./demo.png)

### How It Works
1. **Data Ingestion (`CSV_Upload` / `Excel_Upload`):** Triggered via Telegram when a user uploads a `.csv` or `.xlsx` file. The agent extracts the data, computes dataset KPIs, missing values, and summary statistics in JavaScript, stores a persistent summary JSON in **Google Drive** (replacing older copies to avoid duplicates), and replies with an instant overview card.
2. **Conversational Q&A (`Normal_Mode`):** Downloads and parses the user's summary JSON from Google Drive (`Extract from JSON`), answers business questions in natural language (including Hinglish) using **Google Gemini**, and dynamically generates **QuickChart.io** PNG visual proofs when a graph adds clarity.
3. **Executive PDF Reports (`Report_Mode`):** Triggered by requests like `/report` or `report banakr do`. Reads the extracted JSON metrics, builds a clean, styled HTML report with dark charcoal headers (`#1f2937`), lime accents (`#84cc16`), KPI cards, and CSS Flexbox bar charts, converts it to an A4 PDF using **Browserless** (Headless Chrome), and delivers the document back via Telegram.

---

## Live Demo & Execution Screenshots

### 1. Instant Dataset Upload & KPI Overview (`100k rows`)
Upload a CSV/Excel file (e.g., `ecommerce_sales_100k.csv`, 13.0 MB) and receive an immediate structural overview, missing-value alerts, and key metrics.

![Dataset Upload & Overview](./exe_1.png)

### 2. Business Q&A & Unit Economics Analysis
Ask complex business questions (e.g., Profit Margin %, discount impact, unit economics) and get grounded calculations and actionable reasoning directly from the stored summary JSON.

![Business Q&A Analysis](./exe_2.png)

### 3. On-Demand Visual Proofs (QuickChart.io)
Request visual breakdowns (e.g., regional and payment mode dependency) and receive auto-generated bar charts as image proofs alongside concise takeaways.

![Visual Proof Chart](./exe_3.png)

### 4. Automated Executive PDF Report Generation (Browserless)
Send a list of business questions with `report banakr do` to generate and receive a polished, multi-section A4 PDF report (`Executive_Data_Report.pdf`).

![Executive PDF Report Delivery](./exe_4.png)

---

## Tech Stack
- **Orchestration:** n8n Cloud
- **Interface:** Telegram Bot API
- **LLM:** Google Gemini (Basic LLM Chain)
- **Storage & Memory:** Google Drive (`{chat_id}_summary.json`)
- **Chat Charts:** QuickChart.io
- **PDF Rendering:** Browserless (Headless Chrome HTML-to-PDF API)
- **Data Processing:** n8n Code (JavaScript) & `Extract from File` (CSV / XLSX / JSON)

---

## Key Features
- **Large Dataset Ready:** Summarizes 100,000+ rows into compact JSON before sending to the LLM—preventing token limit errors and hallucinations.
- **Persistent Memory:** Automatically manages per-user summary files in Google Drive with overwrite logic.
- **Zero-Placeholder KPIs:** Uses `Extract from JSON` directly before the LLM chains so every metric and chart is grounded in actual dataset figures.
- **Crisp Print-Ready PDFs:** Uses pure HTML/CSS Flexbox bar charts and `printBackground: true` in Browserless for reliable, overlap-free A4 PDF reports.

---

## Setup Instructions
1. **Import Workflow:** Import the workflow JSON into your n8n instance.
2. **Configure Credentials:**
   - **Telegram Bot API** (for trigger, file download, messages, photos, and documents)
   - **Google Drive OAuth2** (for storing and retrieving `{chat_id}_summary.json`)
   - **Google Gemini API** (connected to the three `Basic LLM Chain` nodes)
3. **Add Browserless API Key:** In the `Generate PDF` HTTP Request node, update the URL with your Browserless token:
   `https://production-sfo.browserless.io/pdf?token=YOUR_BROWSERLESS_API_KEY`
4. **Activate & Test:** Turn on the workflow, send `/start` to your bot, upload a `.csv` or `.xlsx` file, ask questions, or send `report banakr do` for a full PDF report.

---

## Author
**Nitesh Joshi**
- GitHub: [@niteshjoshii](https://github.com/niteshjoshii)
