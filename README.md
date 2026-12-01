# 🤖 Multi-Agent Research System

An AI-powered research application designed to automate topic-based research and generate structured research outputs using multiple AI agents, LangChain, LangGraph, and Groq LLMs.

The system uses an agent-based architecture in which specialized agents collaborate to process research topics and execute an orchestrated research workflow. A Streamlit interface provides an interactive way for users to submit research queries and view results.

---

## 🚀 Project Overview

Researching a topic manually often requires searching multiple sources, analyzing information, organizing findings, and preparing a meaningful report.

The **Multi-Agent Research System** aims to simplify this process through AI-powered agents that collaborate to perform research tasks.

Users can enter a research topic, and the system initiates an automated workflow using LangGraph to coordinate the agents.

### Example Research Query

```text
What is the impact of war on the stock market?
```

The system processes the research topic through its agent workflow and generates research results.

---

## ✨ Key Features

- **Multi-Agent Architecture:** Uses specialized AI agents to divide research responsibilities.
- **Automated Research Workflow:** Processes user-provided research topics through an orchestrated workflow.
- **LLM Integration:** Uses Groq-hosted language models for AI-powered reasoning and text generation.
- **Agent Orchestration:** Uses LangGraph to manage agent execution and workflow transitions.
- **Custom Tools:** Integrates custom tools to support agent operations.
- **Interactive Interface:** Provides a Streamlit-based interface for user interaction.
- **Environment Configuration:** Uses environment variables to manage API credentials securely.

---

## 🏗️ System Architecture

The application follows a multi-agent architecture in which agents are coordinated through a research pipeline.

```mermaid
flowchart TD
    A[User Research Topic] --> B[Streamlit Interface]
    B --> C[Research Pipeline]
    C --> D[Search Agent]
    D --> E[Research Processing]
    E --> F[Agent Workflow]
    F --> G[Research Output]
    G --> H[Streamlit Results Interface]
```

### Workflow Explanation

1. **User Input:** The user enters a research topic through the Streamlit application.
2. **Pipeline Initialization:** The research pipeline receives the topic and starts the workflow.
3. **Search Agent:** The search agent initiates the research process.
4. **Research Processing:** The agent workflow processes the information using the configured LLM and tools.
5. **Result Generation:** The pipeline prepares the research output.
6. **Display Results:** The Streamlit application presents the generated results.

*Note: The diagram represents the high-level workflow. Individual agent responsibilities and transitions depend on the implementation in the source code.*

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and agent development |
| LangGraph | Multi-agent workflow orchestration |
| Groq | LLM inference |
| Streamlit | Interactive web application |
| Python-dotenv | Environment variable management |
| Git & GitHub | Version control and source code management |

---

## 📁 Project Structure

```text
Multi-Agent-Research-System/
│
├── agents.py           # Agent initialization and configuration
│
├── tools.py            # Custom tools for agents
│
├── pipeline.py         # Research pipeline and workflow execution
│
├── app.py              # Streamlit application
│
├── requirements.txt    # Project dependencies
│
├── .env                # API credentials (not committed)
│
├── .gitignore          # Files excluded from Git
│
└── README.md           # Project documentation
```

---

### 3. Create a Virtual Environment

Using Python:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from:

https://console.groq.com/keys

**Important:** Never upload your `.env` file or expose your API key on GitHub.

### 6. Run the Application

Start the Streamlit application:

```bash
python -m streamlit run app.py
```

Alternatively, run the research pipeline directly:

```bash
python pipeline.py
```

---

## 🔑 API Configuration

This project uses Groq for LLM inference through the LangChain integration.

Example LLM configuration:

```python
from langchain_groq import ChatGroq
from dotenv import load_dotenv

load_dotenv()

llm = ChatGroq(
    model="YOUR_AVAILABLE_GROQ_MODEL",
    temperature=0
)
```

Replace the model identifier with a model currently available to your Groq API account.

---

## ☁️ Deployment

The application is intended to be deployed using Streamlit Community Cloud.

### Deployment Steps

1. Push the project to a GitHub repository.
2. Visit https://share.streamlit.io/
3. Sign in using your GitHub account.
4. Select the Multi-Agent Research System repository.
5. Choose the `main` branch.
6. Set the main file path to `app.py`.
7. Configure `GROQ_API_KEY` under Streamlit Cloud Secrets.
8. Click Deploy.

Example Streamlit secrets configuration:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

Keep API credentials outside your source code and Git repository.

---

## 🔮 Future Improvements

Potential enhancements for the system include:

- Implementing additional specialized research agents.
- Integrating external search APIs for broader research coverage.
- Adding source citation and evidence verification.
- Implementing report summarization and structured report generation.
- Adding agent execution monitoring and error handling.
- Introducing human-in-the-loop review.
- Adding research history and report downloads.
- Improving workflow evaluation and agent performance.

---

## 🔒 Security

- API keys are stored in environment variables.
- `.env` files are excluded through `.gitignore`.
- Virtual environments and Python cache files are excluded from version control.
- Deployment credentials are configured through Streamlit Secrets.

---

## 👩‍💻 Author

**Vidhi Gupta**

- GitHub: https://github.com/vidhigupta04
- LinkedIn: https://www.linkedin.com/in/vidhi-gupta-3904752bb/

---

## 📌 Project Status

**Development and deployment in progress.**

This project is being developed to explore practical applications of Generative AI, LLM-powered agents, and multi-agent workflow orchestration.

---

⭐ If you find this project interesting, consider giving the repository a star!
