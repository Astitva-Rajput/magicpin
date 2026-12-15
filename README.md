# Vera - magicpin AI Challenge

Vera is a Python service that decides when to send a merchant or customer a message and what that message should say. It uses merchant data, category information, customer preferences and triggers supplied through the API.

## How it works

The decision engine checks whether a trigger is relevant, whether it has expired and whether the customer has given consent. It also checks conversation history to avoid repeating messages.

For eligible triggers, the service selects the relevant context and uses Gemini or Groq to write a message. The output is checked against the supplied facts, recipient details and response format. A rule-based composer provides a fallback when the LLM is unavailable or its output fails validation.

SQLite stores context and conversation state between requests. The reply endpoint handles follow-ups, opt-outs and requests for drafts or recommendations.

The main pieces are in:

- `app/routes/`: API endpoints
- `app/services/`: decisions, context selection, message generation and validation
- `app/prompts/`: prompts for composing messages and replies
- `app/database.py`: SQLite storage
- `tests/`: regression tests

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `LLM_PROVIDER`, `LLM_MODEL` and the matching API key in `.env`. The example configuration uses Groq; Gemini is also supported. Judge settings are separate, under `JUDGE_PROVIDER`, `JUDGE_MODEL` and `JUDGE_API_KEY`.

Start the server:

```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8080
```

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/v1/healthz` | Check service health |
| GET | `/v1/metadata` | Read bot and team details |
| POST | `/v1/context` | Add or update context |
| POST | `/v1/tick` | Evaluate triggers and generate messages |
| POST | `/v1/reply` | Handle a conversation reply |
| POST | `/v1/teardown` | Clear stored evaluation state |

## Tests and evaluation

Run the regression tests:

```bash
python -m pytest -q
```

With the server running and judge credentials configured, run the original judge through the configuration wrapper:

```bash
python run_diagnostic_judge.py --official
```

The previously recorded local diagnostic results were:

| Metric | Score |
| --- | ---: |
| Specificity | 8/10 |
| Category fit | 8/10 |
| Merchant fit | 8/10 |
| Decision quality | 8/10 |
| Engagement | 7/10 |
| Simulator-reported score | 78% |
| Arithmetic mean across evaluations | 81.58% |
| LLM-scored evaluations | 19/19 |
| Heuristic evaluations | 0 |

These are local results, not an official challenge score. The diagnostic runner supports structured responses, replaying historical seed data and retries for temporary API failures.

## Docker

```bash
docker build -t vera .
docker run --env-file .env -p 8080:8080 vera
```

## Design choices and limitations

Rules control when a message is sent; the LLM handles the wording. This keeps consent, expiry and suppression checks separate from text generation. LLM calls have time limits, with a fallback to keep requests moving when a provider fails.

SQLite keeps setup simple for the evaluation workload. Better appointment availability data, customer response history and local business benchmarks would help make the messages more useful.

The service returns messages through the API. It does not deliver them to customers or carry out business actions. Credentials are read from environment variables or `.env`, and `/v1/teardown` clears stored evaluation state.

## Author

Satyam Singh  
Netaji Subhas University of Technology
