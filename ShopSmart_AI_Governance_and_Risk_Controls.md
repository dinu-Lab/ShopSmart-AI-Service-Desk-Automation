# ShopSmart — AI Governance and Risk Controls

**Project:** ShopSmart AI Transformation | **Deliverable:** P1-19  
**Date:** 28 December 2026 | **Scope:** Local, simulated proof of concept (PoC)

## 1. Purpose and boundaries

ShopSmart is a fictional e-commerce business. Its customer support prototype uses n8n, Google Gemini, a FAQ lookup tool and a mock order-management GET API. The AI generates draft responses, while a human approval step demonstrates review before final response. The prototype is not a production deployment, and no real customer records, payments, refunds or shipping transactions are processed. The original classification benchmark and later agent tests are separate evaluations.

Governance means defining who is responsible, what the AI may do, how risks are managed and how results are checked. The following controls distinguish demonstrated behaviour from proposals for a real deployment.

## 2. Responsibility and decision rights

| Role (proposed organisational responsibility) | Accountability |
|---|---|
| Business/process owner | Own support policies, service quality, escalation rules and release decisions. |
| Human support reviewer | Verify facts and policy, approve correct drafts or reject and investigate unsuitable drafts. |
| AI/workflow owner | Maintain prompts, tool settings, versions, test cases and rollback procedures. |
| Security and privacy owner | Review access, data minimisation, vendor processing, credentials and incident handling. |

These roles are conceptual. In the demo the same internal chat represents the customer and reviewer; independent reviewer identity, authorisation and production segregation are not implemented.

## 3. Risk and control register

Risk priority is a qualitative design judgement, not a measured probability or formal compliance rating. A demonstrated control is not proof of effectiveness in every situation.

| ID | Risk | Priority | Control and present status | Evidence / remaining validation |
|---|---|---|---|---|
| R01 | Personal data or sensitive information disclosed to model or logs | High | Synthetic data only in the demo; proposed data minimisation, redaction, retention limits, vendor review and restricted logs. | Synthetic FAQ and order records. Real-data controls not implemented or tested. |
| R02 | Unauthorised API access or credential leakage | High | Local test endpoint, read-only mock lookup; sanitized v3 public export. Proposed authenticated access, least privilege and secure credential storage. | Prior review found no embedded API key in reviewed exports. Mock webhook lacks authentication; v4 publication review pending. |
| R03 | Prompt injection (instructions designed to bypass the agent's rules) | High | Prompt limits tool and action scope; tools only read fictional records. Proposed input/output validation, restricted tool permissions and adversarial regression tests. | Prompt constraints are not a security guarantee. Broader injection testing pending. |
| R04 | Incorrect classification or fabricated answers | High | Policy lookup, order lookup, instructions not to invent information; human review gate demonstrated. | Earlier classification benchmark: AI 11/12 and rules 8/12 both labels correct; one AI priority error. Known-order regression passed separately. |
| R05 | API unavailable or missing order confused with outage | High | v3 distinguishes HTTP failure from a valid missing-order response; recommends human assistance when lookup fails. | Unregistered webhook fallback and SS-12345 regression screenshot-verified on 28 Dec. Network timeout and wider failure tests pending. |
| R06 | Incorrect or unsafe draft released | High | v4 waits for approval and routes approved/rejected decisions through IF node. | Live approval passed; rejection branch passed using pinned test draft; live model-to-rejection test pending because of Gemini quota. Draft visible in internal reviewer chat; no actual external customer delivery. |
| R07 | Misleading expectation of refund, cancellation or order modification | High | Read-only FAQ/order tools; prompt disallows unsupported actions and invented status. | No write-side integration or real payment/refund action. Test unsupported-action requests in final evaluation. |
| R08 | Provider quota or outage interrupts service | Medium–High | Proposed safe workflow-level failure response, bounded retries for transient errors, manual fallback and quota monitoring. | Gemini HTTP 429 daily quota error observed. Complete-model failure currently interrupts execution; graceful workflow-level fallback not demonstrated. |
| R09 | Bias or uneven service quality | Medium–High | Proposed diverse, held-out test cases; assess category, priority, factual accuracy and escalation consistency across language/input styles. | Small synthetic benchmark only; no representative fairness or multilingual validation. |
| R10 | Weak auditability or untracked changes | Medium | n8n execution logs and versioned exports support troubleshooting; proposed structured audit records, restricted storage, approval identity and change review. | Execution timings, tokens, error traces, and approval decision/timestamp observed. Central monitoring, retention and immutable audit trail not demonstrated. |

## 4. Human oversight and escalation

1. Customer question enters the internal chat; agent selects read-only tools when appropriate.
2. Agent drafts a response labelled pending human review.
3. Chat node pauses the workflow for approval or rejection. An IF node routes the returned Boolean (`data.approved`).
4. Approved branch displays the approved response; rejected branch displays a manual-review message rather than the approved response.
5. The proposed real-world process would route rejected drafts, uncertain facts, policy exceptions, access concerns and service failures to an authorised support queue. The demonstrated rejected branch is a notification, not a ticketing system.

The reviewer should check order ID, factual status, policy interpretation, personal data and appropriateness before approving. No model may authorise financial or order modifications. For production, separate customer and reviewer channels, deny release by default when approval is absent, and bind the approval to the specific draft and authenticated reviewer. These are design requirements, not implemented production controls.

## 5. Monitoring and operational controls

| Proposed signal | Purpose / response |
|---|---|
| Tool lookup success, missing-order and error counts separately | Distinguish business result from infrastructure failure; investigate recurring errors. |
| Model quota errors and latency | Detect provider availability issues; pause repeated requests when daily quota is exhausted and use a manual route. |
| Approval and rejection rates, reasons and review waiting time | Identify poor drafts and process bottlenecks; investigate patterns, not punish reviewers for rejection. |
| Factual correctness, unsupported claims and category/priority errors | Review a held-out test set; retest after changes. |
| Access and configuration changes | Review unexpected access or altered permissions and disable affected integration if necessary. |

The demo uses individual n8n execution logs. A production monitoring pipeline, alert thresholds, service-level commitments and incident management integration are proposed, not implemented. Avoid storing secrets or unnecessary message contents in logs. Define thresholds and retention with the relevant owners before deployment.

## 6. Evaluation and evidence traceability

| Evidence | Status | Related risks |
|---|---|---|
| Original 12-ticket classification evaluation: both category and priority correct for 11/12 AI and 8/12 rules; 24 method-ticket records | Completed; small synthetic data only | R04, R09 |
| FAQ tool-use evaluation (five synthetic tests) | Earlier evaluation documented | R03, R04, R07 |
| API integration v3: unregistered-webhook fallback (6.773 s, 1,406 tokens) | Screenshot-verified | R05 |
| API integration v3: SS-12345 shipped, Wireless Headphones, estimated 28 Dec 2026 (3.054 s, 1,387 tokens) | Screenshot-verified | R04, R05 |
| v4 human approval: `approved: true`, true branch, approved-response output | Live workflow screenshot-verified | R06, R10 |
| v4 human rejection: manual-review branch using pinned synthetic AI draft | Branch screenshot-verified; not a live model test | R06 |
| Gemini 429 daily quota error | Observed; evidence of dependency limitation, not successful recovery | R08 |

Source artifacts: `ShopSmart_AI_Evaluation.csv`, `shopsmart-agent-evaluation.md`, `shopsmart-api-integration-evaluation.md`, `shopsmart-ai-agent-workflow-v3-public.json`, private v4 workflow and execution evidence, To-Be BPMN, and the separate enhanced ArchiMate model. The evaluation figures above must not be interpreted as production performance or agent accuracy across all support questions.

## 7. Release and change control

Before public portfolio packaging: remove credentials, private metadata, pinned test content and unnecessary personal information; verify workflow imports and document local setup; complete the planned live rejection and final tests where available; record actual results, unresolved limitations and version history. Retain the original baseline and original enterprise architecture assets unchanged.

Before any real-world deployment: authenticate API and reviewers; enforce least privilege and independent approval; validate input and tool output; establish authorised escalation, monitoring and incident ownership; evaluate representative cases; agree data-handling and provider controls with appropriate organisational owners. If a credible harmful output or data exposure occurs, stop affected processing, preserve necessary restricted evidence, escalate to the responsible owner, correct the root cause and re-test before resuming.

## 8. Conclusion

The prototype demonstrates controlled, read-only AI assistance, explicit API failure handling and a simulated human approval/rejection gate. It illustrates the architecture and governance decisions behind responsible AI-enabled support. It is not a claim of production readiness, regulatory compliance, complete security or guaranteed model accuracy. Remaining live tests and publication activities are tracked in P1-16, P1-20 and P1-21.
