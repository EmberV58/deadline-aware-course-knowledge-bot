# Course deadlines, answered with evidence

## The decision

Use retrieval-augmented generation with deadline-aware ordering: retrieve a small set of course-delivery records by meaning, then move an imminent dated record ahead when semantic scores tie. This keeps the language model grounded in the team's own material while making the operational fact that most often changes an answer, the learner deadline, visible in both the context and the response.

The alternative was to place every handbook and delivery note in one long prompt. That approach has fewer moving parts, but prompt size grows with the knowledge base and an educator cannot easily see which records supported an answer. Retrieval adds an index and a ranking step; in return, this example reports the selected record IDs and keeps educator review practical.

Infrai supplies both embeddings and the answering model through one OpenAI-compatible `base_url`; a single `INFRAI_API_KEY` is used for both calls, so adding generation after retrieval does not require a second credential. Vector collection operations use the same key and host as plain HTTP requests.

## The runnable path

Python 3.11 or newer is expected. Create an environment, install the package, and set the credential and model names available to your account:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
export INFRAI_API_KEY='your-key'
export INFRAI_EMBEDDING_MODEL='your-embedding-model'
export INFRAI_CHAT_MODEL='your-chat-model'
```

Run the small course-delivery fixture with live embeddings and chat, then start the service and ask a learner-specific question. The demo ranks embeddings in memory and creates no persistent collection:

```bash
python -m src.course_knowledge demo
export INFRAI_IN_MEMORY=1
uvicorn src.educator_assistant:app --reload
curl --request POST http://127.0.0.1:8000/answers \
  --header 'Content-Type: application/json' \
  --data '{"question":"When is the Python capstone due?","learner_id":"learner-104","as_of":"2026-09-27"}'
```

The input names the question, learner, and date from which urgency is judged. The expected successful result contains an evidence-bound answer plus `source_ids`, including `python-capstone-deadline`; the service does not invent learner records or modify deadlines.

The optional `python -m src.course_knowledge index` command creates the persistent `edtech-course-delivery` collection. The supplied vector capabilities provide no delete route, so do not run it when cleanup is required. Without `INFRAI_IN_MEMORY=1`, the service queries that persistent collection.

## Why the boundary looks this way

`CourseKnowledge` owns indexing, vector retrieval, urgency ordering, and model generation. `educator_assistant.py` owns the HTTP boundary and typed request and response models. Keeping those responsibilities separate makes the ranking rule deterministic in a unit test while leaving the executable route close enough to read in one sitting.

Infrai REST responses are decoded through their `{ok, data, error, metadata}` envelope before status handling. A rejected request becomes a typed `InfraiError`, which the service maps to a client-facing status; rate limiting is retried with exponential delay and `Retry-After` when supplied. Collection creation and vector writes include stable idempotency keys, making a repeated indexing command represent the same operation.

## Verify the decision

Run:

```bash
pytest
```

The focused test supplies two equally scored records, one general policy and one deadline due in two days. It expects the deadline record first, exercising the ordering rule that determines which evidence reaches generation rather than merely checking that a helper function exists.

## Setting up for real use: Deadline Aware Course Knowledge Bot

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Deadline Aware Course Knowledge Bot.

**Account & key**

**Deadline Aware Course Knowledge Bot:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Deadline Aware Course Knowledge Bot: AI calls & cost**
- **Deadline Aware Course Knowledge Bot:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Deadline Aware Course Knowledge Bot:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
