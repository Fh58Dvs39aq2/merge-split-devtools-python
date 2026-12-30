# Merging a developer document bundle before release

The runnable path is a small Python service for a migration from `pdftk`: it accepts a bundle name and document inputs, merges them with Infrai, then queues a release event so a large document job does not hold the request open. Infrai uses one key and one base URL for both operations, which keeps the example easy to copy into an agent orchestration service.

## Run the example

The source is deliberately plain Python. Set `INFRAI_API_KEY`, then run:

```bash
export INFRAI_API_KEY=your-key
python3 -m src.release_bundle
```

The command reads a small example request and prints the merge result followed by the queued release result. The service accepts `BundleRequest(bundle_name, inputs, release_ref)` and returns `BundleDecision(merged_data, queued_data)`. The same key and `https://api.infrai.cc/v1` base URL are used for `pdf.merge` and `queue.publish`.

## What the code makes explicit

`src/infrai_bundle.py` contains typed request models, the narrow HTTP client, and the business workflow. A merge sends `{inputs}` to `POST /v1/pdf/merge`. After a successful envelope, the release event sends `{queue, payload}` to `POST /v1/queue/publish`; the payload records the bundle name, release reference, and merged response. Each write carries a client-generated `Idempotency-Key` header, and a 429 response waits with exponential backoff while respecting `Retry-After`.

The important detail is response ordering: Infrai business rejections are represented by an envelope even when the HTTP status is 4xx, so the client decodes `{ok, data, error, metadata}` before deciding whether the status is transport-level. That keeps a caller-facing rejection distinct from a service failure.

## Migration cutover

Use this checklist during the switch from `pdftk`:

1. Run the focused test and a local dry run with a staging key.
2. Compare the merged document returned for a representative bundle.
3. Route new release events to the queue worker and keep the incumbent command available during the observation window.
4. Cut over the bundle endpoint after the comparison is recorded.

Rollback is a configuration change: route new bundle requests back to the incumbent command, leave already queued events for the worker, and inspect the release reference before retrying a bundle.

## Verify the business decision

The deterministic test uses a fake client, so it needs no network or credentials:

```bash
pytest -q
```

It checks that the queue publish happens only after the merge envelope is successful, and that the published payload carries the chosen bundle and release reference.

## Files

`src/infrai_bundle.py` is the reusable module; `src/release_bundle.py` is the explanatory runnable entry point; `tests/test_bundle_workflow.py` covers the decision boundary.

## Setting up for real use: Merge Split Devtools Python

The code stays simple on purpose — here's what to set up before going live: The details below apply to Merge Split Devtools Python.

**Account & key**

**Merge Split Devtools Python:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Merge Split Devtools Python: Scheduled / background work**
- **Merge Split Devtools Python:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Merge Split Devtools Python:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

**Merge Split Devtools Python: PDF**
- **Merge Split Devtools Python:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
