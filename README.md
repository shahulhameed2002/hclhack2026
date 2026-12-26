# ResolveIQ: Intelligent IT Ticket Analysis and Resolution Assistant

Team project for the **HCLTech Hackathon 2026**.

ResolveIQ reads a new IT support ticket, sorts it, finds similar past tickets and suggests fix steps. Every step links
to the ticket it came from. When the system is not sure, it says so and sends the ticket to a person.

> This is a team member's copy. The original repository is
> [sandeepnaik020/hclhack2026](https://github.com/sandeepnaik020/hclhack2026).

## The problem

Support teams often solve the same problem again and again, because the old answer is buried in thousands of past
tickets. A tool that suggests a wrong fix with confidence is worse than no tool. So ResolveIQ shows its evidence, gives
a confidence level, and escalates when the evidence is weak.

## How it works

```mermaid
flowchart LR
  T[New ticket] --> M[Clean the text]
  M --> C[Classify<br/>category, priority, type]
  M --> S[Hybrid search<br/>keywords + meaning]
  S --> D[Similar tickets<br/>and open duplicates]
  S --> F[Fix steps<br/>each with its source]
  F --> V[Check each step<br/>against its source]
  C --> G{Confidence}
  D --> G
  V --> G
  G -->|high| A[Show the fix]
  G -->|medium| B[Ask to verify]
  G -->|low| E[Escalate to a person]
  A & B & E --> L[(Append-only audit log)]
```

- **Classifier:** `bge-small` text embeddings with calibrated logistic regression. It reads the ticket text only.
- **Search:** BM25 keywords and embeddings, merged with reciprocal rank fusion (RRF).
- **Fix steps:** copied from resolved tickets by default. Gemini or a local Ollama model can write them instead.
- **Privacy and roles:** L1 analysts see masked text and no restricted tickets; only Admin sees the audit log.

**Stack:** React + Vite, FastAPI, SQLite, scikit-learn, sentence-transformers.

## Results

Measured on tickets the models had not seen. Reworded copies of the same ticket never cross between training and test.
Full output: [`backend/artifacts_hackathon/eval.json`](backend/artifacts_hackathon/eval.json).

| What | Score | Test size |
|---|---|---|
| Category accuracy | **89.7%** (macro-F1 0.87) | 3,312 tickets |
| Subcategory accuracy | 81.9% (macro-F1 0.75) | 3,312 tickets |
| Priority accuracy | 45.8% (macro-F1 0.37) | 3,312 tickets |

| Search method | Recall@5 (565 queries) |
|---|---|
| Keywords only (BM25) | 50.1% |
| Meaning only (bge-small) | 49.0% |
| **Both together (RRF)** | **55.4%** |

| Confidence level | Tickets | Category was right |
|---|---|---|
| High | 82 | 96.3% |
| Medium | 31 | 83.9% |
| Low (escalated) | 7 | 14.3% |

This is the behaviour we wanted: when the system says it is unsure, it really is. The sample is small (120 tickets).

## Run it

### Quick demo (made-up tickets, no model download)

Needs Python 3.10+ and Node 18+.

```bash
git clone https://github.com/shahulhameed2002/hclhack2026.git
cd hclhack2026/backend
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                 # Windows: copy .env.example .env
```

In `backend/.env` set `EMBEDDER_BACKEND=lsa`, then:

```bash
python -m offline.bootstrap --source demo
uvicorn app.main:app --port 8000
```

In a second terminal:

```bash
cd hclhack2026/frontend
npm install
cp .env.example .env                 # then set VITE_USE_MOCK=false
npm run dev                          # http://localhost:5173
```

The demo data is generated from templates, so its scores are unrealistically high. Do not quote them.

### Full pipeline on the hackathon data

```bash
./scripts/run_all.sh                 # macOS, Linux, Git Bash or WSL; the first run takes about 15 minutes
```

### Tests

After the `bootstrap` step above:

```bash
cd backend
pip install -r requirements-dev.txt
python -m pytest -q                  # 18 tests
```

## Team

| Name | Work in this repository | GitHub |
|---|---|---|
| Sandeep Naik (team lead) | ML pipeline, experiments, integration | [sandeepnaik020](https://github.com/sandeepnaik020) |
| Shaik Shahul Hameed | React frontend, FastAPI backend, hybrid search, confidence routing | [shahulhameed2002](https://github.com/shahulhameed2002) |
| Arjun | IT category labels, bge-small classifier | [arjun-a-k](https://github.com/arjun-a-k) |
| Bendi2402 | Team member | [Bendi2402](https://github.com/Bendi2402) |
| srikanth2245 | Team member | [srikanth2245](https://github.com/srikanth2245) |

## Limits

- **Priority prediction is weak** (45.8%). A person should set the priority.
- The login is simulated: the app trusts the analyst ID it is sent. Real use needs real sign-in.
- Name masking uses rules, so unusual names can slip through.
- The scores above were measured without an LLM. LLM-written steps have not been scored.
- Some columns, such as environment, dates and open duplicates, are synthetic. See the
  [data card](backend/data/DATA_CARD.md), which also covers the data source and its licence.

## More detail

[Backend and API](backend/README.md) · [Frontend](frontend/README.md) ·
[Label-noise experiment](reports/noise_experiment.md) · [Worked examples](backend/artifacts_hackathon/worked_examples.md)
