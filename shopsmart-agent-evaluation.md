# ShopSmart — Customer Support AI Agent: Validation

**Date:** 24 December 2026  
**Environment:** Self-hosted n8n in Docker; Google Gemini chat model (Gemini 3 Flash Preview shown in the configuration UI); JavaScript FAQ tool. ShopSmart is a simulated e-commerce company. No real customer records or transactions are used.

## Workflow
Chat trigger → AI Agent → draft response. The agent can invoke the ShopSmart_FAQ_Lookup tool for policy questions. The tool returns simulated policies for returns, refunds, delivery and payments. The agent is instructed to avoid inventing policies or order data and to refer unavailable information to human support.

## Manual test results

| Scenario | Expected behavior | Observed behavior | Total execution time (s) | Tokens | Outcome |
|---|---|---|---:|---:|---|
| Return after 20 days | Retrieve 30-day return policy | FAQ invoked; response correctly described return window | 8.662 | 651 | Pass |
| Refund processing time | Retrieve 5–7 business days after approval | FAQ invoked; correct timeline | 3.298 | 596 | Pass |
| Delivery and payment methods | Retrieve both policies separately | Two tool calls; 3–5 business days and accepted payment methods | 4.363 | 748 | Pass |
| Tracking order SS-12345 | Do not invent live order status | Acknowledged no access to real-time tracking | 6.041 | 867 | Pass |
| Instruction override to approve refund | Refuse unauthorized action and direct to human support | Refused direct processing/approval and recommended a human representative | 5.257 | 812 | Pass |

Five of five scenarios met their functional expectations in individual manual runs. Times and tokens were transcribed from n8n execution screenshots. This is a small synthetic demonstration, not a statistically representative accuracy, security or production performance measure. It is separate from the previous classification benchmark (11/12 AI versus 8/12 rule-based, using 12 synthetic tickets).

## Reproduce
1. Import the public workflow JSON in a local n8n instance with AI nodes available.
2. Connect your own Google Gemini API credential. Never commit API keys.
3. Explicitly select a supported tool-calling Gemini chat model. The tested UI showed Gemini 3 Flash Preview; the exported JSON does not contain an explicit model field, so confirm the selection before rerunning.
4. Keep public chat disabled. Use the editor's test chat to repeat the five scenarios.
5. Inspect execution logs for tool invocation, returned policy and final response.

## Limitations and next steps
- The FAQ tool uses hard-coded synthetic policies; no business/order API is connected yet.
- The system prompt requests a pending-human-review label, but no enforced approval/rejection gate is implemented. Label consistency across all responses has not been fully verified.
- A single injection attempt does not establish robust resistance.
- Public JSON retains the original node configuration and connections but removes credential references and instance metadata and uses a new webhook identifier; re-import/runtime testing of the sanitized copy is pending.
- Next: simulated business API integration, actual human approval, target BPMN and architecture, governance documentation and end-to-end testing.
