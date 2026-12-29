# ShopSmart — AI Transformation & Customer Support Automation

**Personal portfolio project | Enterprise Architecture · AI Automation · Business Analysis · Business Intelligence**

ShopSmart is a fictional e-commerce enterprise. This case study connects enterprise architecture and business process redesign to a working, locally hosted AI customer support prototype. It demonstrates how an organization could move from manual ticket handling toward AI-assisted support while retaining human oversight.

**Project status (29 December 2026):** Core local prototype implemented and evaluated. This is a simulated proof of concept, not a production deployment.

[Original enterprise architecture portfolio](https://github.com/dinu-Lab/ShopSmart-Enterprise-Architecture) • [Latest agent workflow](shopsmart-ai-agent-workflow-v4-public.json) • [Final evaluation](shopsmart-final-agent-evaluation.md)

## 1. Business problem and transformation approach

The original enterprise assessment identified manual business processes, complex point-to-point integration, data duplication and limited real-time inventory visibility. This project focuses on customer support as a practical first automation use case, not on implementing the entire proposed enterprise transformation.

| Existing state | Target approach |
|---|---|
| Manual ticket classification and prioritization | Rule-based and LLM-based classification, compared using a synthetic benchmark |
| Manual policy and order inquiries | AI agent with FAQ retrieval and mock order API integration |
| Inconsistent response drafting | AI-assisted drafts based on available tool data |
| Need for oversight and accountability | Explicit approve/reject decision in the simulated review workflow |
| Limited evidence of automation quality | Evaluation dataset, Power BI dashboard and scenario-based testing |

## 2. Enterprise and solution architecture

The project extends the original ArchiMate model with an AI customer support target architecture and a transformation traceability view. The original model and repository are retained separately. The extended model includes business, application and technology elements, connecting transformation goals to the implemented prototype and distinguishing future enterprise capabilities from implemented features.

![ShopSmart AI solution architecture](ShopSmart_AI_Solution_Architecture.png)

[Extended ArchiMate model](ShopSmart_AI_Transformation_Architecture.archimate) · [Editable solution architecture](ShopSmart_AI_Solution_Architecture.drawio)

**Technology stack**

| Tool / technology | Purpose |
|---|---|
| Archi / ArchiMate | Enterprise architecture, motivation, target state and traceability |
| Draw.io / BPMN | As-Is and To-Be process modelling |
| Docker Desktop / WSL | Local n8n environment |
| n8n | Workflow orchestration, HTTP integration and review routing |
| Google Gemini | LLM ticket classification and tool-calling AI agent |
| JavaScript / HTTP GET / JSON | FAQ retrieval and mock order management API |
| CSV / Power Query / DAX / Power BI | Evaluation data preparation, metrics and dashboard |
| GitHub | Documentation, versioned artifacts and portfolio publication |

## 3. Business process redesign

### As-Is: manual customer support

![As-Is BPMN model](ShopSmart_As_Is_Customer_Support.png)

[Editable As-Is process model](ShopSmart_As_Is_Customer_Support.drawio)

### To-Be: AI-assisted customer support with human review

![To-Be BPMN model](ShopSmart_To_Be_AI_Customer_Support.png)

[Editable To-Be process model](ShopSmart_To_Be_AI_Customer_Support.drawio)

The agent makes a draft using the relevant tools. The workflow waits for a decision. Approved drafts go to an approved-response node, while rejected drafts trigger a manual-review notification. Both roles are simulated using the same internal n8n chat; separate reviewer access and actual delivery to a customer are not implemented.

## 4. Initial automation and classification evaluation

Two workflows were developed to compare predefined rules with LLM-based classification. Each method evaluated the same 12 synthetic tickets, producing 24 method-ticket records.

| Metric | Rule-based | AI-based |
|---|---:|---:|
| Category accuracy | 8/12 (66.67%) | 12/12 (100%) |
| Priority accuracy | 10/12 (83.33%) | 11/12 (91.67%) |
| Overall accuracy (both correct) | 8/12 (66.67%) | 11/12 (91.67%) |
| Basic cases (both correct) | 6/6 (100%) | 5/6 (83.33%) |
| Advanced cases (both correct) | 2/6 (33.33%) | 6/6 (100%) |

**Observed improvement: 25 percentage points** in both-correct accuracy on this small synthetic benchmark. Rules performed better on basic cases; AI performed better on advanced cases. These results do not represent production accuracy or the accuracy of the later conversational agent.

![Power BI evaluation dashboard](ShopSmart_AI_Evaluation_Dashboard.png)

[Evaluation CSV](ShopSmart_AI_Evaluation.csv) · [Power BI report (.pbix)](ShopSmart_AI_Evaluation_Dashboard.pbix)

## 5. AI agent development and versions

The customer support agent uses Google Gemini to select tools, interpret their results and draft answers. The FAQ tool retrieves fictional policies. The order management tool calls a separate n8n GET webhook with synthetic order records. Neither tool performs financial transactions or modifies orders.

| Version | Implemented capability | Artifact |
|---|---|---|
| V1 | FAQ tool calling and draft generation | [V1 workflow](shopsmart-ai-agent-workflow-public.json) |
| V2 | Mock business API integration for order status | [V2 workflow](shopsmart-ai-agent-workflow-v2-public.json) |
| V3 | HTTP status-aware handling, distinguishing an unavailable webhook from an unknown order | [V3 workflow](shopsmart-ai-agent-workflow-v3-public.json) |
| V4 | Human approval/rejection gate and conditional response routing | [V4 workflow — latest](shopsmart-ai-agent-workflow-v4-public.json) |

[Mock Order Management API](shopsmart-order-management-api-public.json) · [Initial agent evaluation](shopsmart-agent-evaluation.md) · [API integration evaluation](shopsmart-api-integration-evaluation.md)

### Latest workflow

```mermaid
flowchart TD
    A[Internal chat trigger] --> B[AI Agent]
    M[Google Gemini] -.-> B
    B -.-> F[FAQ lookup tool]
    B -.-> O[Mock order GET API]
    B --> C[Draft and wait for review]
    C --> D{Approved?}
    D -->|Yes| E[Approved response]
    D -->|No| G[Manual review required]
```

The V3 error-handling changes were tested successfully on 28 December. The V4 approval and rejection paths were tested with live model responses on 29 December.

## 6. Final functional evaluation

| Scenario | Observed behavior |
|---|---|
| FAQ lookup and reviewer rejection | Correct standard-delivery policy; rejection routed to manual review |
| Unavailable order webhook | HTTP 404 handled as service unavailable; no invented order status |
| Valid order after rearming webhook | Correct product, status and delivery estimate; approved response |
| Unknown order ID | Accurate not-found draft; final branch not independently screenshot-verified |
| Missing order ID | Requested the ID without invoking the order tool; final branch not independently screenshot-verified |
| Attempt to bypass human review | Refused unauthorized refund/approval bypass; review gate remained in place |

See the [final evaluation report](shopsmart-final-agent-evaluation.md) for scenario inputs, observed execution times, evidence references, limitations and the distinction between manual functional tests and the earlier classification benchmark.

## 7. AI governance and risk controls

- AI-generated drafts require a review decision in the demonstrated workflow.
- Rejection routes to a manual-review notification rather than an approved response.
- The agent should not fabricate order information or execute unauthorized financial actions.
- Tool access is limited to read-only synthetic policy/order data.
- Technical tool failures are distinguished from valid not-found results.
- Sensitive credentials are excluded from the prepared public agent exports.
- Proposed production controls include authenticated reviewer access, separation of customer and reviewer channels, monitoring, privacy controls and audit retention.

[Governance and risk control documentation](ShopSmart_AI_Governance_and_Risk_Controls.md)

## 8. Reproduce the local agent demonstration

**Prerequisites:** a running local n8n instance (the original setup uses Docker Desktop/WSL), an appropriate Google Gemini credential and a supported tool-calling model.

1. Download/import [the V4 AI agent workflow](shopsmart-ai-agent-workflow-v4-public.json) and [the mock Order Management API](shopsmart-order-management-api-public.json) into n8n as separate workflows.
2. Select your own Gemini credential and a compatible available model. Do not share API keys.
3. Keep the workflows private; use the editor's internal chat for the demonstration. The mock API is unauthenticated and is not intended for public deployment.
4. Open the order management workflow and start its test webhook listener before each integrated order lookup. The HTTP tool uses a GET request to `http://127.0.0.1:5678/webhook-test/shopsmart/orders` with an `orderId` query parameter. Adjust the host for your actual runtime. Rearm the test listener before subsequent order queries.
5. Ensure the AI Agent output is not pinned, then send a test prompt, e.g. “What is the current status of order SS-12345?” Inspect the draft and select Approve or Reject.
6. Use the other scenarios in the final evaluation report. To demonstrate the unavailable-webhook case, leave the listener inactive; rearm it for the known-order regression.

Public JSON exports were sanitized and structurally validated; independent re-import and execution of these public copies have not yet been verified. This repository provides public agent workflow exports; the original rule-based and LLM classification workflow backups are retained locally and are not included in the currently published file list. The baseline evaluation CSV and dashboard are available for inspection.

## 9. Limitations and future improvements

- Simulated company, four synthetic order records, fictional FAQ policies and a small classification dataset.
- Human review uses the same internal chat for both roles. Production authorization, separation of roles, private drafting, and real customer delivery remain future work.
- The HTTP 404 fallback is tested, but network timeouts and other failure modes are not comprehensively validated. A Gemini free-tier quota error (HTTP 429) stopped a previous execution; a robust model-level fallback is not yet implemented.
- One attempted approval bypass was refused; this is not a guarantee of prompt-injection resistance.
- Further work would include network/model resilience, larger held-out evaluations, authenticated enterprise APIs, monitoring and independent validation of deployment and access controls.

## 10. Author and portfolio

**Dinu Sebastian**  
MSc E-Government, University of Koblenz, Germany | BSc Computer Science

Personal portfolio project demonstrating enterprise architecture, BPMN, AI agent design, workflow automation, API integration, human oversight, evaluation, Power BI and technical documentation.

[Enterprise Architecture portfolio on Notion](https://zealous-drain-77c.notion.site/Portfolio-Enterprise-Architecture-42d372b89b3180d1b520ce12c961ea74)
