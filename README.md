# Employee Shortlisting Workflow (LangGraph + Groq)

A lightweight HR screening workflow built with **LangGraph** and **Groq LLM**.  
It categorizes a candidate’s experience level, assesses Python skill match, and then routes the application to one of:

- ✅ **Schedule HR Interview**
- 📌 **Escalate to Recruiter**
- ❌ **Reject Application**

---

## Installations

### 1. Install uv:  pip install uv  (https://docs.astral.sh/uv/getting-started/installation/#standalone-installer)
### 2. Initialize uv: uv init
### 3. Create virtual environment: uv venv
#####  Activate  venv: .venv\Scripts\activate
### 4. Add dependancies in the requirements.txt
### 5. Install dependancies: uv add -r requirements.txt
### 6. Install ipykernel for jupyter notebook: uv add ipykernel

## Workflow

**Flow:**

`START → categorize_application → assess_skillset → (schedule_interview | escalate_to_recruiter | reject_application) → END`

**Routing rules:**
1. If the application mentions **Python** → `schedule_interview`
2. Else if **Senior-level** (but not a match) → `escalate_to_recruiter`
3. Otherwise → `reject_application`

> Why the keyword rule?  
> LLMs can be inconsistent for very short inputs like “I have experience in Python”.  
> A deterministic keyword guardrail ensures stable results.

---

## Tech Stack

- **Python 3.10+**
- **Groq** (LLM inference)
- **LangChain** (LLM wrappers, prompts)
- **LangGraph** (workflow graph + routing)
- **python-dotenv** (env variables)

---