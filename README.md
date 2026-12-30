# StartWise — Multi-Agent Startup Advisor

StartWise turns a raw business idea into a structured file that a founder can present to investors: strategy, finance, investment, legal, risks and go-to-market. Instead of a single chatbot, several specialised AI agents work on the project, coordinated by an orchestrator.

🎬 **[Demo video](https://youtu.be/KqEeI5pATDQ)** (final version of the platform)

> **Fork of the team repository** ([fattoumAchref/StartWise-ai-project](https://github.com/fattoumAchref/StartWise-ai-project)), an academic project at ESPRIT (2026).

## My contribution — [Gniné Diarra](https://gninediarra.dev)
- **Marketing agent:** I designed its scope and logic: brand identity, positioning strategy, logo and visual generation, and reports sent via Telegram.
- **End-to-end testing:** I tested the agents and the adaptive questions on very different cases, such as a luxury perfume brand and a biotech start-up.
- **Pitch and documentation:** I prepared the presentation of the agents for the jury, the demo video and the system documentation.

## What this repository contains
This repository holds an early version of the agent back end:
- `orchestrateur/`: the orchestrator that parses the project and dispatches it to the agents (Llama 3.1 70B)
- `agents/finance`, `agents/marketing`, `agents/investment`: specialised agents (valuation, dilution, benchmarks, scenarios)
- `scraperagent/`: data collection
- `app.py`: Streamlit interface, with a PDF report

**Stack:** Python · CrewAI · LangChain · Llama 3.1 70B · Streamlit · pandas · ReportLab

## Run it
```bash
pip install -r requirements.txt
streamlit run app.py
```
