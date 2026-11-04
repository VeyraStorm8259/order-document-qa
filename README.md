# Ask questions across commerce order documents

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_COLLECTION="your-preprovisioned-collection"
python -m order_doc_qa.index_order_documents
uvicorn order_doc_qa.order_qa_service:app --reload
```

This service collapses checkout records, fulfillment notes, receipts, and customer updates into a single order-scoped question endpoint. Infrai provides an OpenAI-compatible `base_url` for embeddings, plus vector search and reranking behind a single `INFRAI_API_KEY`. The practical benefit is simple: one key, one bill, and one endpoint for the retrieval path, while your business logic stays in ordinary Python instead of being pushed into somebody else's framework.

## Run the request

Create an environment and load the sample order documents:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY="your-key"
export INFRAI_COLLECTION="your-preprovisioned-collection"
python -m order_doc_qa.index_order_documents
uvicorn order_doc_qa.order_qa_service:app --reload
```

Then ask about an order:

```bash
curl --request POST http://127.0.0.1:8000/questions \
  --header 'Content-Type: application/json' \
  --data '{"order_id":"ord-1042","question":"Where is my package?"}'
```

Expected shape:

```json
{
  "order_id": "ord-1042",
  "stage": "fulfillment",
  "answer": "Order ord-1042 was packed in warehouse WH-3 and handed to carrier North Parcel.",
  "evidence": [
    {
      "document_id": "stable chunk id",
      "stage": "fulfillment",
      "text": "Order ord-1042 was packed in warehouse WH-3 and handed to carrier North Parcel."
    }
  ]
}
```

The request model takes `order_id`, `question`, and an optional `stage`. The flow is straightforward: embed the question, run vector search filtered to the order, rerank the candidate text, and return the top passage as the answer. The evidence stays attached so the caller can inspect which operational record actually determined the result, which matters when the wrong warehouse note or stale receipt can send support in the wrong direction.

The main failure mode here is tenant scope. Do not query a shared collection without an order or tenant filter unless you are comfortable leaking data across boundaries. This example always sends `order_id`; in production, ingestion should write the owning tenant into metadata and the query path should require that same filter.

`INFRAI_COLLECTION` must point to a collection created by your infrastructure workflow, with dimensions matching `INFRAI_EMBEDDING_MODEL`. The current Infrai API does not expose collection deletion, so this app intentionally does not create collections on its own; lifecycle, retention, and cleanup stay with the infrastructure owner, which is usually where they belong.

## Verify the business decision

```bash
pytest -q
```

The narrow test sends `order_id=ord-1042` and `question=Where is my package?`. In raw retrieval, the receipt text may surface first, but reranking lifts the shipment note above it. The expected outcome is `stage=fulfillment` with the carrier handoff returned as the answer.

## Cut over from Pinecone and LangChain

Treat the collection as derived state. Keep source documents as the system of record and run the migration in this order:

- Export existing chunks together with order and stage metadata.
- Re-embed the same text and load it with stable IDs by running `index_order_documents`.
- Replay a fixed question set and compare stage selection and cited text.
- Send shadow reads to the new service and log retrieval differences.
- Shift application traffic only after replay and shadow-read thresholds pass.
- Keep the previous index and read path alive for the observation window.

Rollback should only change the application read target. Source documents and stable chunk IDs do not need to move, so ingestion can continue while reads fall back to the incumbent path. After the observation window, remove the old index through the team’s normal infrastructure process.

## Pipeline boundary

`index_order_documents.py` owns deterministic IDs and collection loading. `order_questions.py` owns the observable decision: which order stage answers the question. `infrai_client.py` owns authentication, envelope handling, and bounded retry behavior. PDF extraction and chunking should happen upstream, then emit the same JSON record shape used by the sample loader.

## Before you deploy: Order Document Qa

The snippet above is intentionally copy-paste simple. Before shipping it, there are a few **required** steps. The notes below are specific to Order Document Qa.

**Account & key**

**Order Document Qa:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage, and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Order Document Qa: AI calls & cost**
- **Order Document Qa:** AI is OpenAI-compatible: keep your OpenAI client and set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need deterministic behavior.
- **Order Document Qa:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still clears your quality bar and monitor `GET /v1/account/usage`.