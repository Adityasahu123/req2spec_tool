# Req2Spec Tool (High-Level Requirement → Low-Level Specs)

This is a small prototype that converts a **single-line business requirement** into **low-level technical specifications** using a local LLM via **Ollama**.

It generates:
- Summary
- Assumptions
- Modules (responsibility, inputs/outputs, dependencies)
- Data models (schemas)
- API endpoints
- Pseudocode flow
- A terminal “PREVIEW (for evaluator)” output

---

## Tech Stack
- Python 3.10+
- Ollama (local LLM)
- Model used: `llama3.2:1b` (can be changed)

---

## Project Files
- `main.py` → main script (calls Ollama, saves JSON, prints preview)
- `prompt.txt` → prompt template used for consistent JSON output
- `output.json` → generated low-level specification (validated JSON)
- `raw_output.txt` → raw model output (debug / reference)

---

## Setup (Windows)
### 1) Install Python
Confirm:
```powershell
python --version
2) Install Ollama
Download & install Ollama, then confirm:

ollama --version
3) Pull the model
ollama pull llama3.2:1b
Run
In the project folder:

python main.py
Paste a single-line requirement when asked, for example:

Build a simple hotel booking app where users can search rooms, book, cancel bookings, and admins can manage hotels and rooms.
Outputs created:

raw_output.txt

output.json

The script also prints a PREVIEW (for evaluator) in the terminal.

Verify output.json (JSON validation)
python -c "import json; json.load(open('output.json')); print('JSON OK')"
Check key sections exist:

python -c "import json; d=json.load(open('output.json')); print('models',len(d['data_models']),'apis',len(d['api_endpoints']),'pseudo',len(d['pseudocode']))"
Expected (example):

models 4

apis 6

pseudo 1

Notes / Limitations
This is a prototype focused on automation + structure (not a full production system).

The model output can vary; the tool saves raw_output.txt for debugging.

If output.json is finalized, it can be locked to prevent overwrite:

attrib +R output.json
To unlock later:

attrib -R output.json
Example Output Sections
output.json contains:

modules: list of system modules

data_models: schemas for core entities

api_endpoints: suggested REST endpoints

pseudocode: 1 flow describing the core business process
