# ShopSmart — Business API integration (P1-15)

**Checkpoint:** 28 December 2026 (initial tests 24 December)  
**Status:** Implemented; API-unavailability and known-order regression tests passed on 28 December. Updated public export prepared; GitHub upload pending.

## Architecture and scope

ShopSmart is a simulated e-commerce business. A local n8n AI Agent receives chat input, uses Google Gemini to select tools, and drafts a response. The FAQ Code Tool retrieves fictional policy text. The HTTP Request Tool calls a separate n8n GET webhook workflow that returns synthetic order data from an in-memory JavaScript object. It is not a real order database, live shipment tracking system or production API. Both tools are read-only.

## Reproduce the demonstration

1. Run n8n locally (the original setup uses Docker, port 5678).
2. Import `shopsmart-order-management-api-public.json` and `shopsmart-ai-agent-workflow-v3-public.json` as separate workflows. Version 3 adds tested HTTP response handling; preserve the earlier FAQ-only and version 2 exports for history.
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
| 5 | Order SS-12347 with test webhook not listening | Explain lookup is unavailable and recommend human support | Passed on 28 Dec after two earlier partial attempts and an HTTP response configuration fix. Agent explicitly stated lookup temporarily unavailable, did not invent details, recommended human support, and labelled draft. 6.773 s, 1,406 tokens. |
| Regression | SS-12345 with test listener restarted | Correct order, status and delivery estimate after fix | Passed on 28 Dec; Wireless Headphones, Shipped, 2026-12-28; draft label. 3.054 s, 1,387 tokens. |

The standalone webhook successfully executed in the user's n8n screenshot. Direct valid, unknown and missing-ID tests were user-confirmed. Eight additional offline JavaScript assertions against the exported lookup code passed (four known orders, normalized ID, unknown ID, missing ID, and inherited-property input); these are not live workflow tests.

## 28 December error-handling checkpoint

- Initial 24 Dec attempts were blocked by Gemini rate limits. On 28 Dec the model recovered, but two attempts incorrectly confused an unregistered webhook with a missing order.
- Appended explicit distinction between transport/HTTP errors and successful order-not-found responses to the system prompt. Updated HTTP Request tool: Include Response Headers and Status ON, Never Error ON, Response Format JSON. The uploaded export confirms both changes.
- Test 5 and known-order regression are screenshot-verified. Evidence files: image(20261228-122424).webp and image(20261228-122709).webp. The earlier order tests 2–4 remain user-confirmed rather than independently trace-verified; they were not repeated after the change.

## Limitations and safeguards

- Only four synthetic order records, four fictional FAQ topics, no real customer data.
- The API returns JSON success/error fields; custom HTTP error status codes are not implemented.
- The model is instructed not to invent information, cancel orders or approve refunds. This prompt is not a guaranteed security control.
- Responses are labelled as drafts pending human review; no enforced approval/rejection gate is implemented yet.
- Tested fallback covers an unregistered webhook returning an HTTP error. Connection failures, timeouts, Gemini quota handling and broader end-to-end testing remain unverified. Never Error does not by itself catch all network failures.
- The public exports remove local credential references and instance/workflow metadata, regenerate webhook identifiers, and preserve node parameters and connections. No embedded API key was found in the original exports or the 28 Dec agent export. Version 3 preserves the tested parameters and connections. Re-import and live execution of these public copies have not yet been verified.
- Keep the original synthetic classification benchmark separate: Gemini-based classification 11/12 versus rules 8/12 (both category and priority correct). Those results do not measure this agent's API accuracy.

## Next action

Upload the sanitized version 3 and updated evaluation to the existing GitHub repository, retaining previous versions. Then implement and test P1-16 (actual human approval/rejection or escalation). Repeat remaining integration cases during P1-20 end-to-end testing. Do not mark the overall project complete.
