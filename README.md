# Smart Logistics AI — Concept-to-Optimization (CTOp) System

An AI logistics system that combines the Gemini LLM with Google Cloud's Route Optimization API. Describe a delivery request in plain natural language (vehicle starting points, cargo destinations, etc.) and the system parses it, computes the optimal delivery route, and generates a ready-to-open Google Maps link.

## How It Works

1. **Semantic extraction** (`extractor.py`) — LangChain + `ChatGoogleGenerativeAI` (Gemini 2.5 Pro) parses the natural-language delivery request into structured JSON (orders, vehicle info) via `JsonOutputParser`, validated against Pydantic models (`models.py`).
2. **Geocoding** (`geocoder.py`) — converts addresses into latitude/longitude coordinates.
3. **Route optimization** (`optimizer.py`) — calls the Google Cloud Route Optimization API (`routeoptimization_v1`) to solve the Vehicle Routing Problem (VRP), accounting for timezone and departure time.
4. **Output** (`main.py`) — orchestrates the full pipeline and automatically opens a generated multi-stop Google Maps route link in the browser.

## Highlights

- **LLM-structured extraction** — turns free-text delivery requests into strongly-typed Pydantic data via LangChain.
- **VRP optimization** — solves real multi-stop vehicle routing problems using Google's Route Optimization API.
- **Explainable AI (XAI)** — generates natural-language explanations of optimization results, making complex routing decisions understandable to non-technical users.

## Installation

### Prerequisites

- Python 3.10+
- A Google Cloud project with the **Route Optimization API** enabled and billing set up
- A **Gemini API key** (Google AI Studio)

### Setup

```bash
git clone https://github.com/lhy4290/Optimization.git
cd Optimization

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements.txt
