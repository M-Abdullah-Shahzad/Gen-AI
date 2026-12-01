# Gen-AI Chatbot

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python) ![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit) ![Groq](https://img.shields.io/badge/Inference-Groq-black)

A lightweight conversational AI web app built with **Python**, **Streamlit** and the **Groq API**. Users submit prompts through a browser interface and receive model-generated text responses.

## Features
- Streamlit chat-style interface.
- Groq-hosted LLM inference.
- Prompt submission and response display.
- Simple local setup for experimentation.

## Architecture

```mermaid
flowchart TD
 U[User prompt] --> UI[Streamlit interface]
 UI --> REQ[Build chat request]
 REQ --> API[Groq API]
 API --> MODEL[Configured LLM]
 MODEL --> OUT[Generated response]
 OUT --> UI
 UI --> U
```

## Stack
Python, Streamlit, Groq API and dependencies listed in `requirements.txt`.

## Prerequisites
- Python 3.9+.
- Groq API key.
- Internet connection.

## Installation
```bash
git clone https://github.com/M-Abdullah-Shahzad/Gen-AI.git
cd Gen-AI
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Configure and run
Set the key expected by `app.py`. The example below assumes the variable is named `GROQ_API_KEY`; verify the exact name in the source:

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

```bash
export GROQ_API_KEY="your_groq_api_key"
```

Never hard-code or commit API credentials.

Start:

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`).

## Validation / test cases
No automated test suite is documented. Suggested manual checks:

| Test | Expected behaviour |
|---|---|
| Launch | Streamlit UI opens |
| Empty prompt | No malformed API request is sent |
| Valid prompt | Response appears when credentials/service are available |
| Missing key | Clear configuration error; secret is not exposed |
| API/network failure | Useful error message; app remains usable |
| Long response | Text renders without breaking the UI |

These are proposed checks, not test results.

## Limitations and improvements
LLM output can be inaccurate; verify important answers. API quotas and model identifiers can change. Add conversation persistence, explicit error handling, secret redaction and unit tests. This repository documents a chatbot; do not describe it as RAG or multi-agent unless implemented.

## License
No license is declared.
