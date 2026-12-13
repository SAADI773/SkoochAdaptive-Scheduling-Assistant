# Skooch

An adaptive scheduling assistant that learns how you work and builds a personalized weekly schedule around your energy, focus, and priorities.

---

## Overview

Most digital calendars store events and send reminders. They do not understand how a person actually works. A student who focuses best in the morning gets the same calendar layout as someone who is a night owl. Fixed commitments are easy to place, but flexible tasks such as study sessions and assignments get dropped into random empty slots, often landing in low-energy windows or creating unrealistic back-to-back schedules.

Skooch addresses this gap. It learns the user's work style through a short onboarding questionnaire, then uses a scoring-based optimization algorithm to place flexible tasks into the slots that best match the user's energy and priorities. A conversational layer lets users give natural-language instructions, which the system translates into scheduled tasks that respect their constraints.

---

## Problem

- Calendars treat all users the same, ignoring individual energy patterns and focus windows.
- Flexible tasks are scheduled arbitrarily, leading to low-quality study time and unrealistic days.
- Users must manually rearrange schedules when priorities change.
- Existing tools offer no natural-language interface for planning.

---

## Solution

Skooch combines three components:

1. **Personal profile** — a short onboarding questionnaire captures focus windows, energy patterns, buffer preferences, and task priorities.
2. **Scoring-based scheduler** — every possible time slot is scored on energy alignment, focus quality, urgency, day balance, and category priority. Flexible tasks are placed into the highest-scoring available slots around fixed commitments.
3. **Conversational planner** — an LLM layer interprets natural-language requests such as "I have an exam Thursday, build me a study plan" and converts them into scheduled tasks that respect the user's profile and constraints.

---

## Features

- Onboarding questionnaire to build a personalized work-style profile
- Scoring algorithm for placing flexible tasks into optimal time slots
- Respect for fixed commitments and user-defined buffer time
- Conversational interface for natural-language scheduling requests
- Day balance and category priority controls
- Simple web interface for viewing and adjusting the weekly schedule

---

## Architecture

```
┌──────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  Web Frontend    │────▶│  FastAPI Backend     │────▶│  Scheduler Engine   │
│  (Streamlit/     │     │  - profile store     │     │  - slot scoring     │
│   React)         │◀────│  - task store        │◀────│  - placement logic  │
└──────────────────┘     └──────────┬───────────┘     └─────────────────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │  LLM Conversational  │
                         │  Layer               │
                         └──────────────────────┘
```

**Components:**

- **Frontend** — onboarding form, weekly calendar view, chat input for natural-language requests
- **Backend** — FastAPI service managing user profiles, tasks, and schedule state (SQLite)
- **Scheduler Engine** — scoring function and placement algorithm
- **Conversational Layer** — LLM API that parses user intent and produces structured scheduling instructions

---

## Scoring Model

Each candidate time slot is scored on five dimensions:

| Dimension | Description |
|-----------|-------------|
| Energy alignment | How well the slot matches the user's reported energy level |
| Focus quality | Whether the slot falls within the user's preferred focus windows |
| Urgency | Proximity to the task deadline |
| Day balance | Penalty for overloading a single day |
| Category priority | Weight assigned to the task category by the user |

The final score is a weighted sum. Weights are configurable and can be tuned per user.

---

## Quick Start

```bash
git clone https://github.com/<your-username>/skooch.git
cd skooch
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Add your LLM API key to `.env`, then run:

```bash
uvicorn app.main:app --reload
```

In a separate terminal:

```bash
streamlit run frontend/app.py
```

---

## Project Structure

```
skooch/
├── app/
│   ├── main.py              # FastAPI entrypoint
│   ├── models.py            # Data models (profile, task, schedule)
│   ├── scheduler.py         # Scoring and placement algorithm
│   └── llm.py               # Conversational layer
├── frontend/
│   └── app.py               # Streamlit interface
├── data/
│   └── schema.sql           # SQLite schema
├── tests/
│   └── test_scheduler.py
├── requirements.txt
├── .env.example
└── README.md
```

---

## Roadmap

- [x] v0.1 — onboarding questionnaire and profile storage
- [x] v0.2 — scoring-based scheduler for flexible tasks
- [ ] v0.3 — conversational LLM layer for natural-language planning
- [ ] v0.4 — calendar export (ICS)
- [ ] v0.5 — weekly review and schedule adjustment suggestions
- [ ] v1.0 — multi-user support and shared scheduling

---

## Testing

```bash
pytest tests/ -v
```

---

## License

MIT License. See `LICENSE` for details.

---

## Acknowledgements

Developed as a student project exploring personalized scheduling and conversational interfaces.
