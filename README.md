# ResearchPilot AI
### Multi-Agent Scientific Research Automation Platform

ResearchPilot AI is a visual AI-powered research automation prototype built with **n8n**. It coordinates a multi-stage workflow that accepts a research request, retrieves literature from configured sources, synthesizes findings, performs quality checks, and generates a structured research intelligence report.

> **Project status:** Prototype — actively developing and testing.

## What it does

A user submits a research topic and optional keywords, research questions, publication date range, report depth, and maximum number of papers to review. The n8n workflow then processes the request through the stages below.

## Workflow stages

1. **Research intake** — collects the topic and research preferences.
2. **Research planning** — routes and plans the research task.
3. **Literature retrieval** — queries configured literature sources.
4. **Specialist agents** — performs focused research tasks.
5. **Research intelligence** — analyses the retrieved material.
6. **Evidence synthesis** — combines findings into a coherent synthesis.
7. **Report components** — assembles the report sections.
8. **Quality assurance** — runs citation, completeness, and unsupported-claim checks.
9. **Delivery and monitoring** — presents the generated report and execution status.

## Current implementation and test

The first end-to-end test used the topic:

**Horizontal Gene Transfer in the Human Gut Microbiome**

The workflow generated a research intelligence report with an executive summary and research objectives. The test execution status was `completed_with_warnings`, while the displayed quality-control status was `passed`.

The test also reported these limitations:
- Crossref and Europe PMC returned partial results for some queries.
- The Research Task Allocation Agent produced invalid JSON.
- Citation integrity, report completeness, and unsupported-claim checks raised non-critical flags.

These are known development tasks, not claims that the prototype is fully validated.

## Technology

- **n8n** — visual workflow automation and orchestration
- **Configured AI/LLM integrations** — planning, analysis, synthesis, and report generation
- **Crossref and Europe PMC** — literature retrieval sources used in the test
- **JSON** — workflow export format

Only list additional models, APIs, vector databases, or tools here after they are actually configured and tested.

## Repository structure

```text
ResearchPilot-AI/
├── README.md
├── ARCHITECTURE.md
├── .gitignore
├── workflows/
│   └── researchpilot-main-workflow.json
└── screenshots/
    ├── workflow-overview.png
    └── sample-report.png
```

The workflow JSON and screenshots are added by the project owner after reviewing them for secrets and personal information.

## Run / inspect the workflow

1. Sign in to your n8n workspace.
2. Import the exported workflow JSON into n8n.
3. Configure the required credentials and environment-specific values in n8n.
4. Test the form trigger and execute the workflow with a research topic.
5. Review the generated report and inspect execution warnings.

**Important:** The exported workflow may require credentials and configuration in the destination n8n workspace. Do not publish credentials, API keys, tokens, private webhook URLs, or sensitive research data.

## Roadmap

- Improve the research planning agent's structured JSON output.
- Improve literature retrieval coverage and retry handling.
- Strengthen citation verification against original sources.
- Improve report completeness and unsupported-claim checks.
- Add repeatable test cases for different research topics.
- Improve report export and delivery options.

## Responsible use

ResearchPilot AI is a research-assistance prototype. AI-generated summaries, interpretations, and citations must be checked against the original publications before academic or professional use. The current prototype has known retrieval and validation limitations.

## Author

**Khushi Kumari**  
GitHub: [DataQUEEN99](https://github.com/DataQUEEN99)
