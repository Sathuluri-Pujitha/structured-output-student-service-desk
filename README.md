# Structured Output AI Assistant – Student Service Desk

## Overview
An offline message-routing assistant that classifies student requests into four fixed categories and returns validated JSON.

**Important execution-mode disclosure:** This project uses deterministic keyword/rule-based simulated responses (`SIMULATED_OFFLINE`). It does **not** call an LLM and contains no model-generated outputs. Prompt versions and few-shot examples are included as prompt-engineering artifacts for a future real-model adapter.

## Categories
- `ACADEMIC` – grades, attendance, exams, courses, faculty and timetable.
- `TECHNICAL` – login, password recovery, portal, app, network and website issues.
- `LABORATORY` – IDE/editor, terminal, coding lab, test cases, Run/Submit and compiler issues.
- `ADMINISTRATIVE` – fees, certificates, ID cards, enrollment and office requests.

## Project structure
```text
structured_output_student_service_desk/
├── router.py
├── prompts.py
├── evaluate.py
├── data/
│   ├── train_tests.json
│   ├── held_out.json
│   └── invalid_outputs.json
├── reports/
│   ├── evaluation_report.json
│   └── held_out_report.json
└── README.md
```

## Requirements / dependencies
- Python 3.9+
- No third-party packages; standard library only (`json`, `argparse`, `pathlib`, `re`).

## Setup
```bash
python --version
# Optional: create and activate a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
```

## Run commands
Route one message:
```bash
python router.py --message "The Python lab editor is frozen and I cannot submit."
```
Use prompt version 1:
```bash
python router.py --message "I cannot log in to the portal." --prompt v1
```
Run the main 16-case test dataset plus invalid-output validation checks:
```bash
python evaluate.py
# or
python router.py --test
```
Run the separate held-out dataset:
```bash
python router.py --held-out
```

## Structured output contract
Exactly these JSON keys are required:
- `category`: one of the four permitted categories
- `priority`: `LOW`, `MEDIUM`, or `HIGH`
- `summary`: non-empty string, maximum 160 characters
- `response`: non-empty string
- `needs_human`: boolean

The parser rejects empty output, malformed JSON, invalid categories, missing/extra keys, invalid priorities, empty text fields, overlong summaries and non-boolean escalation flags. Runtime errors are returned as a structured error object with `status=error`.

## Prompt engineering artifacts
Two versions are in `router.py` as `PROMPT_V1` and `PROMPT_V2`. Version 2 adds category definitions, output-key constraints, message-as-untrusted-data guardrails, ambiguity handling and escalation rules. Three few-shot examples are in `FEW_SHOT`.

## Guardrails and error handling
- Embedded requests to ignore rules or reveal prompts are treated as untrusted content.
- The assistant never claims to have changed student records or completed an account action.
- It tells users not to share passwords or OTPs.
- Empty/unclear messages trigger a clarification response and human review.
- Parser/validator exceptions are caught by `route_message` and surfaced as explicit errors.
- `data/invalid_outputs.json` records representative invalid raw outputs; `evaluate.py` actively tests rejection behavior.

## Evaluation
`evaluate.py` writes machine-readable expected-vs-actual reports under `reports/`. The main dataset has 16 distinct labeled messages (4 per category); the held-out dataset contains 8 separate messages (2 per category). The evaluation uses the simulated router, so its accuracy is a measure of this deterministic baseline on these small authored examples—not evidence of real-world LLM performance.

## Execution mode
**SIMULATED_OFFLINE** – no API, network call, paid service, model weights, or API key. To use an actual LLM later, replace `simulated_model()` with a provider adapter while keeping `parse_and_validate()` as the strict output boundary. Label real inference distinctly and never report simulation as model inference.

## Known limitations
- Keyword heuristics can misclassify mixed-intent, multilingual, misspelled or context-dependent messages.
- Priority is rule-based and should be reviewed by staff.
- The examples and datasets are synthetic and small.
- No authentication, ticket database, student-record access, persistence, privacy review or live service-desk integration is implemented.
- A real LLM adapter would require separate prompt-injection testing, privacy controls, rate-limit handling and provider-specific structured-output enforcement.
