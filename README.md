# TechScope Agent

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Firecrawl](https://img.shields.io/badge/Powered%20By-Firecrawl-orange?style=for-the-badge)
![Groq](https://img.shields.io/badge/LLM-Groq-purple?style=for-the-badge)

**AI-powered Research Agent for Developer Tools and Tech Analysis**

**TechScope Agent** (formerly DevIntel Engine) is an intelligent AI workflow that automates the discovery, analysis, and recommendation of developer tools and technology platforms. 

Leveraging web scraping, structured LLM analysis, and workflow orchestration, the agent extracts insights from company websites, evaluates pricing models, tech stacks, and integrations, and generates actionable guidance for developers, product managers, and tech decision-makers.

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Workflow](#-workflow)
- [Examples](#-examples)
- [Contributing](#-contributing)

---

## 🚀 Features

- **Automated Discovery:** Identifies developer tools and platforms based on broad queries.
- **Deep Web Scraping:** Performs structured analysis of company websites using Firecrawl.
- **Intelligent Extraction:** Extracts pricing models, tech stacks, and API integrations automatically.
- **Workflow Orchestration:** Manages the pipeline from research to recommendation generation.
- **Scalable Architecture:** Extensible AI-driven design for broad market analysis.

---

## 🏗 Architecture

TechScope Agent uses a modular workflow architecture:

- **FirecrawlService:** Handles all web scraping and search queries.
- **Workflow Engine:** Orchestrates the pipeline of tool extraction, research, analysis, and recommendations.
- **LLM (ChatGroq):** Provides structured AI analysis for tool and company insights.
- **Prompts:** Custom templates for AI queries regarding extraction, analysis, and recommendations.

---

## 📦 Installation

### 1. Clone the repository
```bash
git clone [https://github.com/YourUsername/TechScope-Agent.git](https://github.com/YourUsername/TechScope-Agent.git)
cd TechScope-Agent
```

### 2. Set up the environment
Create a virtual environment and install dependencies:

```bash
# Create venv
python -m venv .venv

# Activate venv
source .venv/bin/activate       # Linux/macOS
# OR
.venv\Scripts\activate          # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## ⚙️ Configuration

Create a `.env` file in the project root directory to store your API keys.

```bash
touch .env
```

Add your **Firecrawl** and **Groq** keys:

```ini
FIRECRAWL_API_KEY=your_firecrawl_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

---

## ⚡ Usage

Run the main script using `uv` (or standard python) to start the research agent:

```bash
uv run main.py
```

### modifying the Query
To search for a different technology, open `main.py` and modify the `query` variable:

```python
# main.py
query = "firebase"
workflow.run(query)
```

**The agent will perform the following steps:**
1. Extract relevant tools/platforms based on the query.
2. Scrape official websites for data.
3. Analyze pricing, tech stacks, and integrations.
4. Generate a final recommendation report.

---

## 🔄 Workflow

The internal process follows this logic:

1.  **Extract Tools** ➔ Identify developer tools relevant to the initial user query.
2.  **Research** ➔ Scrape websites to collect structured data (pricing, APIs, docs).
3.  **Analyze** ➔ Generate a detailed analysis for each identified tool using the LLM.
4.  **Output** ➔ Compile structured recommendations and insights for the user.

---

## 📊 Examples

Here is an example output when researching **"Firebase"**:

```text
🔍 Finding articles about: firebase
Extracted tools: Firebase, Firebase Authentication, Cloud Firestore, Firebase Hosting

🔬 Researching specific tools: 
   - Firebase
   - Firebase Authentication
   - Cloud Firestore

... Generating recommendations ...

📊 Results for: firebase
---------------------------------------------------
Use Firebase if you need a fully-managed backend spun up in minutes. 
Its real-time Firestore + built-in auth and hosting eliminate most boiler-plate code.

> Pricing Tip: Stay within the free Spark tier (1 GiB storage, 50k reads/day) 
> for MVPs; watch out for Firestore’s $0.18/100k reads after that.

Biggest tech win: Live data sync across clients in ~100 ms with zero WebSocket code.
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a pull request.

---
