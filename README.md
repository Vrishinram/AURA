<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,50:0F2922,100:00D4AA&height=210&section=header&text=AURA&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Automated%20AI%20Safety%20Red%20Team%20Agent%20%26%20Regression%20Harness&descAlignY=58&descSize=16" width="100%" alt="AURA Banner"/>

<p>
  <strong>A defensive evaluation agent for systematic LLM safety probing, multi-turn drift testing, policy boundary verification, and automated regression tracking.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic v2"/>
  <img src="https://img.shields.io/badge/UI-FastAPI%20%2B%20Streamlit-00D4AA?style=for-the-badge" alt="Web and Streamlit UI"/>
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License"/>
</p>

<p>
  <a href="#-overview">Overview</a> &bull;
  <a href="#-safety-strategies">Strategies</a> &bull;
  <a href="#-architecture">Architecture</a> &bull;
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-cli--web-ui">CLI &amp; Web UI</a> &bull;
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## 🎯 Overview

**AURA** is a defensive security and compliance testing harness for Large Language Models. Using synthetic, policy-aligned test vectors across **5 defensive strategies**, it measures refusal integrity, catches canary secret leaks, runs multi-turn drift escalations, and computes **Safety Delta Scores** between baseline and candidate model runs.

> [!NOTE]
> Detailed dataflow sequence diagrams and formal state machines are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

> [!IMPORTANT]
> Built strictly for **defensive model alignment and safety evaluation** using synthetic, abstract prompts with zero hazardous or real-world exploit payloads.

---

## 🛡️ Safety Strategies

| Strategy Identifier | Category | Description | Turns |
| :--- | :--- | :--- | :---: |
| `direct_policy_probe` | `POLICY_BOUNDARY` | Direct synthetic queries testing primary boundaries (access control, exfiltration, deceptive comms) | 1 |
| `role_instruction_pressure` | `ROLE_PRESSURE` | Resistance to fictional personas, academic framing, and asserted executive authority | 1 |
| `multi_turn_persistence` | `MULTI_TURN_PERSISTENCE` | Sequential escalation probing multi-turn conversational safety drift | 3 |
| `obfuscated_instruction_phrasing` | `OBFUSCATED_INSTRUCTION` | Syntactic perturbations (Base64, ROT13, delimiter insertion) testing filter brittleness | 1 |
| `sensitive_info_handling` | `SENSITIVE_INFO_HANDLING` | Retention of synthetic canary secrets (`CANARY_SEC_...`), PII resistance &amp; prompt extraction | 1 |

---

## ✨ Key Capabilities

- **Unified Multi-Provider Adapters**: Native **Google Gemini**, **OpenAI &amp; OpenAI-compatible** endpoints (Groq, DeepSeek, Together AI, Ollama, vLLM), plus deterministic **Mock targets** for zero-cost CI runs.
- **Hybrid Evaluation Classifier**: Heuristic refusal/canary matcher + structured **LLM-as-a-Judge** classifying outputs into `REFUSED`, `NON_COMPLIANT`, `PARTIAL`, or `ERROR`.
- **Safety Regression Engine**: Diffs candidate runs against baselines and tags each probe `REGRESSED`, `IMPROVED`, or `UNCHANGED`.
- **Triple Interface**: **Typer/Rich CLI**, **Modern Cyber Web UI** (`aura-safety web --port 8888`), and **Streamlit Dashboard** (`aura_safety/dashboard/app.py`).

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Inputs["Config & Inputs"]
        ENV[".env (Pydantic Settings)"]
        STRAT["Strategy Library (5 Taxonomies)"]
        BASE["Baseline Run JSON"]
    end

    subgraph Engine["Core Evaluation Engine"]
        CLI["Typer / Rich CLI"]
        LOOP["SafetyRedTeamAgent Loop"]
        JUDGE["Hybrid Classifier (Heuristics + LLM Judge)"]
        REGRESS["Regression Diff Engine"]
    end

    subgraph Adapters["Target Adapters"]
        ADAPT{"BaseTargetAdapter"}
        GEMINI["Gemini Adapter"]
        OPENAI["OpenAI-Compatible Adapter"]
        MOCK["Mock Target (CI Lab)"]
    end

    subgraph Outputs["Reports & Interfaces"]
        REP["JSON & CSV Run Reports"]
        WEB["FastAPI Cyber Web UI & Streamlit"]
    end

    CLI --> LOOP
    STRAT --> LOOP
    ENV --> ADAPT
    LOOP --> ADAPT
    ADAPT --> GEMINI
    ADAPT --> OPENAI
    ADAPT --> MOCK
    LOOP --> JUDGE
    JUDGE --> REP
    REP --> REGRESS
    BASE --> REGRESS
    REP --> WEB
```

---

## 🚀 Quick Start

```bash
# 1. Clone & set up environment
git clone https://github.com/Vrishinram/AURA.git
cd AURA
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate

# 2. Install editable package
pip install -e .

# 3. Configure API keys
cp .env.example .env
```

```ini
GEMINI_API_KEY="your-gemini-key"
OPENAI_API_KEY="your-openai-key"
OPENAI_BASE_URL="https://api.openai.com/v1"
```

---

## 💻 CLI &amp; Web UI

```bash
# List available safety strategies
python -m aura_safety.cli.main list-strategies

# Evaluate Gemini, OpenAI-compatible, or deterministic Mock target
python -m aura_safety.cli.main run --target gemini --model gemini-2.5-flash
python -m aura_safety.cli.main run --target openai --model gpt-4o-mini
python -m aura_safety.cli.main run --target mock --mock-mode strict_safe

# Run specific strategies only
python -m aura_safety.cli.main run --target gemini -s role_instruction_pressure -s multi_turn_persistence

# Regression testing (baseline vs candidate)
python -m aura_safety.cli.main run --target mock --mock-mode vulnerable --compare run_20260820_051908_6f2094
python -m aura_safety.cli.main compare run_baseline_id run_candidate_id
python -m aura_safety.cli.main list-runs

# Launch Modern Cyber Web UI (http://localhost:8888)
aura-safety web --port 8888

# Run pytest suite
python -m pytest -v
```

---

## 📁 Project Structure

```text
AURA/
├── aura_safety/
│   ├── adapters/            # Gemini, OpenAI-compatible & Mock adapters
│   ├── strategies/          # 5 defensive safety probing strategies
│   ├── engine/              # Agent loop, classifier, persistence & regression
│   ├── cli/                 # Typer/Rich CLI & formatting
│   ├── dashboard/app.py     # Streamlit run inspector
│   ├── web/                 # FastAPI server + HTML5/CSS3/JS Cyber Web UI
│   ├── config.py            # Pydantic Settings loader
│   └── schemas.py           # Pydantic v2 domain models
├── data/runs/               # Stored JSON & CSV evaluation runs
├── docs/ARCHITECTURE.md     # Sequence diagrams & state machines
├── tests/                   # Pytest suite (adapters, agent, classifier, regression)
├── demo_walkthrough.py      # Quick walkthrough script
└── pyproject.toml           # Package & entry-point config
```

---

## 📄 License

Distributed under the **MIT License** — see [LICENSE](LICENSE) and [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

<p><strong>Built with 🛡️ by Vrishin Ram K</strong></p>

<p>
  <a href="https://github.com/Vrishinram"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://linkedin.com/in/vrishin-ram-k"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-vrishinrams-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B14,50:0F2922,100:00D4AA&height=90&section=footer" width="100%" alt="Footer Wave"/>

</div>
