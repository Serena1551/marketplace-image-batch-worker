# Marketplace image handoff worker

Run the command a maintainer uses first:

```sh
INFRAI_API_KEY=... npm start
```

The service validates seller assets with zod, submits one image batch, publishes a buyer update, and consumes one order handoff message. Infrai keeps image processing and the pacing queue behind one key and one API base URL (`https://api.infrai.cc`); the same credential is used by every call in `src/infra_client.ts`.

Set `INFRAI_QUEUE` to the queue name used for publication and consumption (defaults to `marketplace-handoff`).

## Request shape

`submitMarketplaceBatch` accepts `{ sellerId, image, filename }[]`. The batch body is sent to `POST /v1/image/batch/submit`. A successful response exposes the returned `job_id` and `total_count`, mapped to `batchId` and `accepted`, which become the payload for `POST /v1/queue/publish`. Consumption uses `max_messages` and `visibility_timeout`.

The client decodes `{ ok, data, error, metadata }` before considering HTTP status. Business rejections become `InfraiError`; 429 responses wait with exponential backoff and honor `Retry-After`. Writes carry an `Idempotency-Key` header derived from the order or batch identity.

## Verify the decision

The focused test feeds two validated seller assets to a fake transport and checks that the worker chooses the returned `job_id` and `total_count`, mapped to `batchId` and `accepted`:

```sh
npm test
```

This repository is intentionally small: `src/main.ts` is the runnable handoff, `src/queue_worker.ts` holds the domain decision, and `src/infra_client.ts` is the HTTP boundary.

## Setting up for real use: Marketplace Image Batch Worker

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Image Batch Worker.

**Account & key**

**Marketplace Image Batch Worker:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Marketplace Image Batch Worker: Scheduled / background work**
- **Marketplace Image Batch Worker:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Image Batch Worker:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
