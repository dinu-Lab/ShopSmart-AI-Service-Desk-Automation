# ShopSmart – AI Service Desk Automation

## Project Overview

ShopSmart is a fictional e-commerce enterprise used to
demonstrate how traditional business processes can be
transformed through enterprise architecture, workflow
automation, artificial intelligence and data analytics.

This project focuses on automating customer support
ticket classification and priority assignment.

**Project status:** In development

## Business Problem

The traditional customer support process relies on
manual ticket classification, prioritization and routing.

This approach can lead to:

- Increased manual workload
- Inconsistent ticket classification
- Delayed identification of urgent issues
- Operational inefficiencies

## Project Objectives

- Model the existing customer support process using BPMN.
- Implement rule-based workflow automation.
- Implement LLM-based ticket classification.
- Compare rule-based and AI-based performance.
- Visualize evaluation results using Power BI.
- Extend automation through AI agents and business APIs.
- Incorporate human oversight and AI governance.

## As-Is Business Process

The following BPMN model represents the existing
customer support process before AI transformation.

![As-Is BPMN Model](ShopSmart_As_Is_Customer_Support.png)

[View editable process model](ShopSmart_As_Is_Customer_Support.drawio)

## Technologies Used

| Technology | Purpose |
|---|---|
| Draw.io | BPMN process modelling |
| n8n | Workflow automation |
| Docker | Local workflow hosting |
| LLM | AI-based ticket classification |
| CSV | Evaluation dataset |
| Power Query | Data preparation |
| DAX | Performance calculations |
| Power BI | Business intelligence and visualization |
| GitHub | Version control and documentation |

## Implemented Automation

### Rule-Based Automation

A workflow that uses predefined rules to classify
customer support tickets and assign priorities.

### AI-Based Automation

An LLM-powered workflow that interprets customer
messages and predicts ticket categories and priorities.

## AI Performance Evaluation

Both automation methods were evaluated using the
same 12 synthetic customer support tickets.

### Evaluation Results

| Metric | Rule-Based | AI-Based |
|---|---:|---:|
| Category Accuracy | 66.67% | 100% |
| Priority Accuracy | 83.33% | 91.67% |
| Overall Accuracy | 66.67% | 91.67% |
| Basic Test Accuracy | 100% | 83.33% |
| Advanced Test Accuracy | 33.33% | 100% |

The AI-based approach achieved an overall accuracy
improvement of **25 percentage points**.

Overall accuracy requires both the predicted category
and predicted priority to match the expected values.

## Power BI Dashboard

![AI Performance Dashboard](ShopSmart_AI_Evaluation_Dashboard.png)

### Key Findings

- AI performed better overall in this benchmark.
- Rule-based automation performed better on basic
  test cases.
- AI performed substantially better on advanced
  test cases.
- Incorrect predictions demonstrate the importance
  of validation and human oversight.

### Evaluation Limitations

This evaluation is based on a small synthetic dataset
of 12 tickets. The results are preliminary and should
not be generalized to production environments without
further testing.

## Project Artifacts

- [Evaluation Dataset](ShopSmart_AI_Evaluation.csv)
- [Power BI Report](ShopSmart_AI_Evaluation_Dashboard.pbix)
- [Dashboard Preview](ShopSmart_AI_Evaluation_Dashboard.png)
- [As-Is BPMN Model](ShopSmart_As_Is_Customer_Support.drawio)

Workflow exports will be added after security review.

## Development Roadmap

- [x] As-Is business process modelling
- [x] Local n8n and Docker environment
- [x] Rule-based automation
- [x] LLM-based automation
- [x] AI performance evaluation
- [x] Power BI dashboard
- [ ] AI agents and tool calling
- [ ] Business API integration
- [ ] Complete human-in-the-loop implementation
- [ ] To-Be BPMN process
- [ ] Target enterprise and AI solution architecture
- [ ] AI governance and risk assessment
- [ ] Final testing and documentation

## Related Enterprise Architecture Project

This project extends the ShopSmart Enterprise
Architecture portfolio developed using ArchiMate
and Archi.

[View ShopSmart Enterprise Architecture](https://github.com/dinu-Lab/ShopSmart-Enterprise-Architecture)

## Skills Demonstrated

- Enterprise Architecture
- Business Process Modelling
- Workflow Automation
- Artificial Intelligence
- AI Performance Evaluation
- Business Intelligence
- Power BI and DAX
- Data Analysis
- Technical Documentation

## Author

Dinu Sebastian

MSc E-Government | University of Koblenz, Germany

Personal portfolio project for practical learning
and professional development.


## AI Agent with Tool Calling

The ShopSmart project extends LLM-based customer support automation with a tool-calling AI agent.

### Implementation
- Self-hosted n8n using Docker
- Google Gemini language model
- JavaScript-based FAQ lookup tool
- Multiple tool calls for complex customer queries
- Draft response generation
- Basic prompt injection testing

### Evaluation Results
The agent successfully passed 5 out of 5 synthetic test scenarios covering return policies, refund policies, multiple tool calls, unavailable order information and unauthorized refund requests.

### Project Artifacts
- [AI Agent Workflow](shopsmart-ai-agent-workflow-public.json)
- [Agent Evaluation Report](shopsmart-agent-evaluation.md)

### Current Limitations
- FAQ policies use simulated data.
- Business API integration is pending.
- Human review labelling is implemented, but an enforced approval workflow is pending.
- Results represent a limited manual evaluation, not production accuracy.


## AI Agent V2 – Business API Integration

The ShopSmart AI agent has been extended to retrieve order
information through a simulated Order Management API.

### Implemented Features

- Google Gemini-powered AI agent in self-hosted n8n
- Dynamic tool selection and execution
- FAQ and customer policy lookup
- HTTP GET API integration
- Order ID extraction and validation
- Synthetic order status retrieval
- Draft responses labelled for human review

### Project Artifacts

- [AI Agent V2](shopsmart-ai-agent-workflow-v2-public.json)
- [Order Management API](shopsmart-order-management-api-public.json)
- [API Integration Evaluation](shopsmart-api-integration-evaluation.md)

### Current Limitations

- Uses synthetic customer and order data.
- API failure-handling test remains pending due to Gemini rate limits.
- Human approval workflow is not yet fully implemented.
- Public workflow exports exclude private credential references.

