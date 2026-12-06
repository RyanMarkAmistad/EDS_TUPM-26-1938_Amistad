# EDS_TUPM-26-1938_Amistad
# AIP-01: Inference Latency Spikes in LLM Serving

Topic ID: `AIP-01` (Pillar 8: AI Model Performance Metrics, Concept 01)  
Repository: `EDS_TUPM-26-1938_Amistad`  
Author: Ryan Mark C. Amistad (`TUPM-26-1938`)  

An engineering data-analytics web application built with Flask, NumPy, Pandas, Matplotlib, and Plotly to evaluate tail latency spikes, time-to-first-token (TTFT) delays, and input prompt token scaling across Large Language Model architectures under the `vLLM` serving runtime.

---

## 1. Dataset Source, Variables, and Unique Filter

Dataset Name: `rbgo/llm-inference-benchmark` (Hugging Face Hub)
Dataset URL: `https://huggingface.co/datasets/rbgo/llm-inference-benchmark`
Provider & License: Published by `rbgo` on Hugging Face (1,143 benchmark telemetry records; open research/educational benchmark telemetry; no dataset card license restriction specified on the repository page—permitted subset and automated acquisition pipeline are included).
Acquisition Mechanism: Loaded programmatically via `datasets` / Hugging Face Parquet endpoint in `analysis/pipeline.py` with local CSV caching under `data/`

Required Variables & Units:
  * `Model_Name` *(categorical)*: Evaluated LLM architecture (`Llama-3.1-8B-Instruct` vs. `gemma-2-9b-it`)
  * `Library` *(categorical)*: Inference serving engine (`vLLM`)[cite: 8]
  * `Latency` *(seconds, `float64`)*: End-to-end request inference latency
  * `TTFT` *(seconds, `float64`)*: Time-to-First-Token prefill latency
  * `Tokens-per-Second` *(tokens/s, `float64`)*: Generation throughput
  * `input_length` *(tokens, `int64`)*: Input prompt context size
  * `output_length` *(tokens, `int64`)*: Generated output sequence length
  * `Token_Count` *(tokens, `int64`)*: Total processed token count

Unique Filter:
  1. Runtime isolation: `Library == 'vLLM'
  2. Architecture comparison pair: `Model_Name` in `['Llama-3.1-8B-Instruct', 'gemma-2-9b-it']`
  3. Data cleaning: Numeric type enforcement, removal of missing/invalid rows and exact duplicates, and Tukey upper-fence outlier, yielding 33 verified observations

---

## 2. Retained Activity 10 Components vs. New Extensions

Backend & Routing (`app.py`): 
RETAINED | Flask app factory, route decorators, flash alerts, and HTTP error handling.
ADDED | `/dashboard`, `/dataset`, `/about`, `/run-analysis`, and `@login_required` protected asset routes (`/protected-static/...`, `/protected-animation/...`).

Database & Models (`models.py`):
RETAINED | `Flask-SQLAlchemy` with SQLite (`users` table) and `Flask-Login` `UserMixin` session management.
ADDED | `full_name`, Werkzeug password hashing (`generate_password_hash` / `check_password_hash`), and automatic empty database initialization on startup.

Forms & Security (`forms.py`):
RETAINED | `Flask-WTF` validated forms (`RegisterForm`, `LoginForm`) with CSRF protection.
ADDED | password confirmation matching, duplicate-email prevention, and CSRF-protected POST logout (`LogoutForm`).

Data Pipeline (`analysis/pipeline.py`):
RETAINED | Modular Python file organization separate from web routes.
ADDED | 5+ analytical functions using NumPy (`mean`, `median`, `std`, `var`, Pearson `r`) and Pandas to clean, filter, compute IQR spikes, and export tables/charts. 

Templates & UI (`templates/`): 
RETAINED | Shared `base.html` Bootstrap 5 layout and navigation bar.
ADDED | CSS keyframe animations on `register.html`, `login.html`, and `logout.html`, plus interactive research views (`home.html`, `about.html`, `dashboard.html`, `students.html`).

---
