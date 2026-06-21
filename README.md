# signal-triage

A design-stage reference architecture for cross-platform message triage, with a thin runnable slice. It ingests one Slack channel, scores each message for relevance and urgency through a cheap-rules-then-LLM pipeline, dedups forwards, and serves a ranked priority digest. Read-only and privacy-first, tuned so a missed message always costs more than a noisy one.

> Built for the Build at Damco challenge (Tech Lead track). The full thinking lives in the [interactive design doc](#); the architecture below is the short version.

- **Design doc (interactive):** _add your GitHub Pages link_
- **Walkthrough video:** _add your YouTube (unlisted) link_

## The problem

Across 30+ WhatsApp and Slack groups, the messages that matter (a payment deadline, a "call me now", a doc due by end of day) get buried under forwards and chatter, so they surface too late. Muting is all or nothing. The real need is triage: read across the noise, decide per message what needs action, awareness, or nothing, and surface only that.

## Architecture

![Signal architecture](docs/architecture.svg)

Two choices define the system:

1. **Cheap before expensive.** A deterministic pre-filter settles the obvious cases (mostly noise) for almost nothing, so the LLM only ever sees the genuinely ambiguous fraction. This ratio is the main cost lever, and the service reports it on every ingest.
2. **Fail toward showing.** The two errors are not equal. A noisy digest is recoverable; a missed message is the exact failure being solved for. Borderline cases are nudged up into the digest rather than dropped, and nothing is ever deleted.

Each message is scored on two axes, relevance and urgency, which gives four outcomes:

| | low relevance | high relevance |
|---|---|---|
| **high urgency** | skip (not mine) | act now (top of digest) |
| **low urgency** | noise | be aware |

## Quickstart

Runs with zero credentials. With no Slack token it reads a bundled fixture, and with no LLM key it scores with a local heuristic, so the whole pipeline works offline.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # optional: add Slack / LLM creds
uvicorn app.main:app --reload
```

Then:

```bash
curl localhost:8000/health
curl -X POST localhost:8000/ingest
curl localhost:8000/digest
```

Run the tests:

```bash
pytest -q
```

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Liveness, plus whether Slack and the classifier are live or stubbed |
| `POST` | `/ingest` | Read the channel, run the pipeline, return ingest stats (dedup count, rules-vs-LLM split, per-category counts) |
| `GET` | `/digest` | The ranked digest from the last ingest: `act_now`, `be_aware`, and suppressed counts |
| `POST` | `/score` | Score a single ad-hoc message. Useful for demos and debugging |

Example ingest stats:

```json
{
  "duplicates_removed": 1,
  "settled_by_rules": 3,
  "sent_to_classifier": 6,
  "llm_call_ratio": 0.6,
  "counts": { "act_now": 2, "be_aware": 2, "skip": 1, "noise": 4 }
}
```

## How scoring works

- **Ingest** (`app/slack.py`) reads one channel via the Slack Web API, or a fixture when no token is set, and normalizes to a common schema.
- **Dedup** (`app/dedup.py`) collapses repeated forwards by normalized text so they are neither re-scored nor shown twice.
- **Pre-filter** (`app/prefilter.py`) cheaply settles obvious noise (broadcast greetings, forwards, emoji-only) when there is no relevance signal.
- **Classifier** (`app/classifier.py`) scores the rest. With `LLM_API_KEY` set it calls an OpenAI-compatible endpoint and asks for JSON `{relevance, urgency, rationale}`; otherwise a deterministic heuristic stands in. Any LLM error degrades to the heuristic rather than dropping the message.
- **Pipeline + digest** (`app/pipeline.py`, `app/digest.py`) categorize, apply the fail-safe, and rank.

## Configuration

Set in `.env` (see `.env.example`). All optional.

| Variable | Purpose |
|---|---|
| `SIGNAL_ME_ID` | Whose mentions and replies raise relevance |
| `SIGNAL_IMPORTANT_SENDERS` | Sender ids that always matter |
| `SLACK_BOT_TOKEN`, `SLACK_CHANNEL_ID` | Read a live channel instead of the fixture |
| `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL` | Use a real model instead of the heuristic |

## Layout

```
app/
  main.py        FastAPI app and endpoints
  config.py      env-backed settings
  models.py      schemas + the relevance/urgency to category map
  slack.py       channel ingestion (live or fixture)
  dedup.py       forward collapsing
  prefilter.py   cheap rules (stage one)
  classifier.py  LLM scorer with heuristic fallback (stage two)
  pipeline.py    orchestration + ingest stats
  digest.py      ranked digest
data/sample_channel.json   offline fixture
docs/architecture.svg      diagram above
tests/test_pipeline.py     quadrant + dedup assertions
```

## Scope and limitations

This is a deliberately thin slice of the design, not a finished product.

- One Slack channel, in-memory state, no persistence.
- WhatsApp is in the design but not here: personal WhatsApp has no official read API, and the only bridges break its terms and risk a ban. Source isolation keeps it swappable, but it is intentionally left out of the runnable slice.
- The heuristic classifier is a stand-in for evaluation; there is no labelled set yet to measure the false-negative rate, which is the metric that matters most.
- Cold start (learning who matters) and the real-time escalation path are described in the design doc but not implemented here.
