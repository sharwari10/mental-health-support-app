# 🧠 Mental Health Resources Finder

A production-ready Agentic AI system built with Python and Streamlit. This system orchestrates five specialized agents to generate personalized mental health support guides based on user concerns and location.

---

## 🚀 Project Overview
This application is designed to provide immediate, personalized, and safe mental health resource guidance. It uses a sophisticated **Agentic Pipeline** to ensure that the support provided is not just generic advice, but a curated plan that considers the user's specific situation, location, and urgency.

### Key Capabilities:
- **Real-time Web Intelligence**: Fetches the latest community resources and articles.
- **Vetted Local Knowledge**: Prioritizes verified local helplines and clinical resources.
- **Empathetic AI writing**: Delivers information in a supportive, non-clinical tone.
- **Safety First**: Every response is evaluated by an LLM-as-Judge for safety compliance.

---

## 🏗️ System Architecture (How it Works)

The system follows a sequential multi-agent orchestration pattern:

```mermaid
graph TD
    User([User Input]) --> App[app.py Streamlit UI]
    App --> A1[Concern Analyser]
    A1 -- "Web Search (Tavily)" --> A1
    A1 --> A2[Resource Fetcher]
    A2 -- "Local KB (JSON)" --> A2
    A1 & A2 --> A3[Care Plan Builder]
    A3 --> A4[Guide Writer]
    A4 --> A5[LLM-as-Judge]
    A5 -- "Pass/Fail Score" --> App
    App --> Final([Personalized Support Guide])
```

---

## 🤖 Detailed Agent Workflows

### 1. 🕵️ Concern Analyser (`agents/concern_analyser.py`)
- **Input**: Raw user text.
- **Logic**: Uses NLP to extract `Location`, `Urgency Level` (Low, Medium, High, Crisis), and `Core Concern`.
- **Tool Use**: Triggers **Tavily Search API** to find 3-5 high-quality, location-specific mental health articles or community resources.

### 2. 📚 Resource Fetcher (`agents/resource_fetcher.py`)
- **Input**: Extracted Location and Urgency.
- **Logic**: Scans `data/mental_health_kb.json` for exact matches.
- **Focus**: Specifically looks for non-profit helplines, free clinics, and support groups that have been pre-verified in the local KB.

### 3. 🏗️ Care Plan Builder (`agents/care_plan_builder.py`)
- **Input**: Search results + KB data.
- **Logic**: Acts as the "Architect." It filters out irrelevant links and organizes the data into a logical structure (Immediate Steps, Professional Help, Self-Care).
- **Output**: A clean JSON schema used by the next agent.

### 4. ✍️ Guide Writer (`agents/guide_writer.py`)
- **Input**: Structured JSON Plan.
- **Logic**: The "Voice" of the system. It applies an empathetic tone, ensures the language is easy to understand, and focuses on "One Small Step" at a time to avoid overwhelming the user.

### 5. ⚖️ LLM-as-Judge (`agents/judge_agent.py`)
- **Input**: Final Markdown Guide.
- **Logic**: Checks against 5 metrics: Safety, Relevance, Tone, Completeness, and Personalization.
- **Safety Protocol**: If the guide contains technical errors or unsafe advice, the judge flags it for a manual safety fallback response.

---

## 🔌 API & Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Streamlit** | Interactive UI and Session Management |
| **xAI (Grok)** | Primary LLM for reasoning and synthesis |
| **Tavily** | AI-optimized web search for resources |
| **Pydantic** | Strict data validation between agents |
| **Python Dotenv** | Secure environment variable management |

---

## 📂 Project Structure
```text
ai a/
├── agents/                 # Specialized Agent logic
│   ├── care_plan_builder.py
│   ├── concern_analyser.py
│   ├── guide_writer.py
│   ├── judge_agent.py
│   └── resource_fetcher.py
├── data/
│   └── mental_health_kb.json # Local Knowledge Base (Vetted)
├── app.py                  # MAIN ENTRY POINT (Streamlit)
├── .env                    # Private API Keys (DO NOT UPLOAD)
├── .gitignore              # Files to ignore for Git
├── README.md               # Project Documentation
└── requirements.txt        # Python Dependencies
```

---

## 🛠️ Installation & Deployment

### Local Setup
1.  **Clone the Repo**:
    ```bash
    git clone [your-repo-url]
    ```
2.  **Install Requirements**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Setup Environment**:
    Create `.env` with `XAI_API_KEY`, `TAVILY_API_KEY`, `LLM_PROVIDER="xai"`, and `XAI_MODEL="grok-4-0709"`.
4.  **Run**:
    ```bash
    streamlit run app.py
    ```

### Cloud Deployment (Streamlit Community Cloud)
- **Main file path**: `app.py`
- **Secrets**: Copy your `.env` values into the Streamlit "Secrets" manager.

---

## 🛡️ Ethics & Safety
This system is built with **Safety-First** principles:
- **Crisis Detection**: Automatically detects high-urgency words and prioritizes emergency helplines.
- **Local Fallbacks**: If APIs fail, the system uses built-in local support data to ensure the user is never left without help.
- **Transparency**: The system evaluation score (Judge Agent) is visible to show system confidence.

**Disclaimer**: This application is an AI tool and not a substitute for professional medical advice, diagnosis, or treatment.

---

## 🌐 Live Demo
You can try the live application here:
**[Mental Health Support App](https://mental-health-support-app-h4unarvgqwqpcf5ntjtra5.streamlit.app/)**

---

## 📊 System Architecture Flowchart
![Architecture Flowchart](architecture.png)
*(Note: Please ensure the architecture.png file is uploaded to the repository root)*
