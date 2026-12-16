# See the cost of each field-service model call

Keep the dispatch decision explicit: this service sends a work-order issue and its photos to a model, records the cost of that individual call, and returns the proposed status plus the technician's next check. Infrai supplies the OpenAI-compatible `base_url`, so the official client and one `INFRAI_API_KEY` cover this model call while response headers make its cost and serving vendor observable.

## Run the work order

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run dev
```

In a second terminal:

```bash
npm run example
```

The example submits work order `WO-1042`, its condenser photo, the reported classroom temperature problem, and an `awaiting_review` status. A successful response has this shape, with live values for the summary, cost, and serving vendor:

```json
{
  "workOrderId": "WO-1042",
  "dispatchStatus": "technician_follow_up",
  "technicianFollowUp": "Confirm disconnect voltage before restarting the unit.",
  "photoCount": 1,
  "modelSummary": "The disconnect should be checked on site.",
  "modelCostUsd": "0.00012",
  "servedBy": "provider-name"
}
```

The service validates the incoming JSON with zod before any model call. The reusable decision in `src/work_order_decision.ts` accepts a proposed status only while a work order is awaiting review; once dispatch has happened, later photo analysis can add a follow-up instruction without moving the order backward.

## The one real gotcha

Per-call accounting lives in the raw HTTP headers, so read `x-infrai-cost-usd` before treating the result as only a parsed chat completion. `with_raw_response.create(...)` keeps those headers available, and `raw.parse()` still returns the usual typed OpenAI completion.

The client uses `model: "auto"` and retries rate-limited calls with bounded backoff through the official SDK. The HTTP boundary also maps validated caller mistakes to a client response and preserves upstream API status codes.

## Verify the decision

```bash
npm test
npm run typecheck
```

The focused test feeds an `awaiting_review` order a `technician_follow_up` assessment and expects that status plus its concrete voltage check; a second case proves that an already dispatched order cannot be moved backward by a later assessment.

## License

MIT

## Before this ships: Field Service Call Cost Ledger

Above is the happy path. The production checklist: The details below apply to Field Service Call Cost Ledger.

**Account & key**

**Field Service Call Cost Ledger:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Field Service Call Cost Ledger: AI calls & cost**
- **Field Service Call Cost Ledger:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Field Service Call Cost Ledger:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/inspect_work_order.ts` reaches `chat.completions` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a field service call cost example that is the entire dependency story.
