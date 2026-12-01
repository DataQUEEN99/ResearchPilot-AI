# ResearchPilot AI — Architecture

## High-level flow

```mermaid
flowchart LR
    A[Research Request Form] --> B[Intake and Session]
    B --> C[Route and Plan Research]
    C --> D[Literature Retrieval]
    D --> E[Specialist Agents]
    E --> F[Research Intelligence]
    F --> G[Evidence Synthesis]
    G --> H[Report Components]
    H --> I[Quality Assurance]
    I --> J[Delivery and Monitoring]
```

## Workflow responsibilities

| Stage | Responsibility |
|---|---|
| Research intake | Captures topic, keywords, research questions, date range, report depth, and paper limit |
| Planning | Determines how the research request should be handled |
| Literature retrieval | Queries the configured literature sources |
| Specialist agents | Handles focused research subtasks |
| Research intelligence | Analyses the retrieved research material |
| Evidence synthesis | Combines evidence into a structured synthesis |
| Report components | Produces report sections |
| Quality assurance | Checks citation integrity, completeness, and unsupported claims |
| Delivery | Presents the report and execution outcome |

## Observed test behaviour

The first test on *Horizontal Gene Transfer in the Human Gut Microbiome* generated a report and completed with warnings. The run reported partial responses from Crossref and Europe PMC, invalid JSON from the Research Task Allocation Agent, and non-critical flags from citation integrity, report completeness, and unsupported-claim checks.

## Integration boundary

This repository documents the n8n implementation that has been tested. A separate Langflow integration is **not currently documented as implemented**. Add it to this architecture only after a working Langflow flow has been deployed and connected.
