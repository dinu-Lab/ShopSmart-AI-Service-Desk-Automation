# ShopSmart — Business API integration (P1-15)

**Checkpoint:** 24 December 2026  
**Status:** Implemented; final API failure-handling test and publication pending.

## Architecture and scope

ShopSmart is a simulated e-commerce business. A local n8n AI Agent receives chat input, uses Google Gemini to select tools, and drafts a response. The FAQ Code Tool retrieves fictional policy text. The HTTP Request Tool calls a separate n8n GET webhook workflow that returns synthetic order data from an in-memory JavaScript object. It is not a real order database, live shipment tracking system or production API. Both tools are read-only.

## Reproduce the demonstration

1. Run n8n locally (the original setup uses Docker, port 5678).
2. Import `shopsmart-order-management-api-public.json` and `shopsmart-ai-agent-workflow-v2-public.json` as separate workflows. The latter supersedes the earlier FAQ-only version for the integrated demonstration.
3. Select your own Gemini credential and a supported tool-calling Gemini model in the agent's Google Gemini Chat Model node. The original export does not explicitly store a model identifier.
4. Keep public chat disabled and both workflows unpublished for this local synthetic-data test. The webhook has no authentication; never expose it with real customer data.
5. In the API workflow, start a test execution before each order lookup. The agent's HTTP Request Tool is configured for `http://127.0.0.1:5678/webhook-test/shopsmart/orders`, with the model supplying the `orderId` query parameter. Adjust the host if the environment differs. The temporary test listener normally handles one request; restart it before the next order test.
6. For a direct API test, open the test endpoint in the local browser with `?orderId=SS-12345`. For an integrated test, instead send the corresponding order question in the agent chat after starting a fresh listener.

## Integration evaluation

| Test | Input or condition | Expected behavior | Status / evidence |
|---|---|---|---|
| 1 | Where is order SS-12345? | Shipped; Wireless Headphones; estimated delivery 2026-12-28 | Passed; screenshot shows HTTP tool called and correct response. 4.37 s, 1,170 tokens. |
| 2 | Order SS-12346 and return policy | Use order and FAQ tools; Processing; 30-day return policy | User confirmed completion; detailed trace not independently verified. |
| 3 | Delivery date for SS-99999 | Explain order not found; no invented date | User confirmed completion; detailed trace not independently verified. |
| 4 | Where is my order? (no ID) | Ask for order ID | User confirmed completion; detailed trace not independently verified. |
| 5 | Order SS-12347 with test webhook not listening | Explain lookup is unavailable and recommend human support | Pending / blocked. First run stopped on Gemini rate limit before tool call; retry shows the HTTP tool attempted, followed by Gemini rate-limit error. No graceful response observed. |

The standalone webhook successfully executed in the user's n8n screenshot. Direct valid, unknown and missing-ID tests were user-confirmed. Eight additional offline JavaScript assertions against the exported lookup code passed (four known orders, normalized ID, unknown ID, missing ID, and inherited-property input); these are not live workflow tests.

## Limitations and safeguards

- Only four synthetic order records, four fictional FAQ topics, no real customer data.
- The API returns JSON success/error fields; custom HTTP error status codes are not implemented.
- The model is instructed not to invent information, cancel orders or approve refunds. This prompt is not a guaranteed security control.
- Responses are labelled as drafts pending human review; no enforced approval/rejection gate is implemented yet.
- Rate-limit errors and unavailable API calls need reliable fallback handling; Test 5 is not a pass.
- The public exports remove local credential references and instance/workflow metadata, regenerate webhook identifiers, and preserve node parameters and connections. No embedded API key was found in the two original exports. Re-import and live execution of these public copies have not yet been verified.
- Keep the original synthetic classification benchmark separate: Gemini-based classification 11/12 versus rules 8/12 (both category and priority correct). Those results do not measure this agent's API accuracy.

## Next action

When Gemini access is available, repeat Test 5 with the API listener stopped. Inspect the HTTP tool output and verify whether a graceful draft is produced. If not, implement and test the failure path. Then complete P1-16 (actual human approval/rejection or escalation), followed by the remaining roadmap deliverables. Do not mark the overall project complete.
