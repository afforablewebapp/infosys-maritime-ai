# Agentic AI for Maritime Freight Pricing and Route Optimization

**FreightQuote AI** is an AI-assisted maritime freight quotation and route-optimization platform. It brings together shipment quoting, route and weather risk analysis, carrier intelligence, customs-document checks, margin analysis, operational simulations, and an AI Copilot in one web application.

---

## Project Overview

Maritime freight decisions depend on several connected factors: route distance, port congestion, weather conditions, carrier performance, freight costs, customs requirements, documentation, and target margins. Reviewing these factors separately can make quotation and operational decisions slower and harder to coordinate.

FreightQuote AI provides a unified workflow that uses a set of specialized agents and supporting retrieval/AI components to assist with these tasks. Users can review operational information, generate freight quotes, inspect risks, and simulate selected disruption scenarios.

## Key Features

- **Freight quotation:** Generate shipment quotes using origin, destination, cargo, weight, HS code, customer, and submitted-document details.
- **Route intelligence:** Review maritime routes, port congestion, vessel activity, and route-related risk.
- **Weather risk:** View weather conditions associated with ports and vessels, including wind, waves, rain, and storm-related risk.
- **Carrier intelligence:** Review carrier scores, on-time performance, cost index, and risk indicators.
- **Customs and tariff checks:** Check shipment documentation against customs requirements associated with HS codes and identify missing documents or holds.
- **Margin analysis:** Support quote review using operating costs and target-margin considerations.
- **Operational simulators:** Explore route disruption, storm, and customs/document scenarios using adjustable assumptions.
- **Data Feed Center:** Upload CSV, XLSX, or JSON data for validation and ingestion; the interface also provides tabs for live API push, URL feeds, folder inbox, and quality/rejection review.
- **Approvals and notifications:** Provide an approval workflow and notification area for operational follow-up.
- **User profile and preferences:** Manage profile details and preferred application language.
- **Role-based access:** The interface provides Admin, Operations Manager, Freight Broker, Auditor, and Customer roles.

## Application Modules

| Module | Purpose |
|---|---|
| AI Copilot | Conversational assistance using supported taught answers, retrieval, and data-query capabilities |
| Approvals | Review items requiring approval |
| Route AI | Route planning, congestion review, and lane intelligence |
| Spot Quotes | Create and process freight quotations |
| Carriers | Carrier ranking and risk review |
| Weather Risk | Weather and storm-risk monitoring |
| Margin | Review shipment and quote margin information |
| Customs | Customs rules, tariffs, shipment holds, and document checks |
| Digital Twin | Operational insight and scenario-oriented views |
| Reports | Reporting and operational summaries |
| Notifications | Alerts and notifications |
| Data Feed Center | Import and manage operational data feeds |
| Admin | Runtime, models, access control, decisions, audit log, Copilot insights, and data governance |
| My Profile | User profile and language preferences |
| Command Center | Central application navigation and operational access |

## AI Agent Workflow

The Spot Quotes interface describes a coordinated seven-agent quote pipeline:

1. Route assessment
2. Weather assessment
3. Re-planning when required
4. Pricing
5. Customs validation
6. Margin assessment
7. Document and alert processing

The application screens identify specialized capabilities for routing, spot quotes, carrier intelligence, weather risk, margin, and customs/tariff checks. The exact execution and approval behavior may depend on the selected runtime configuration and application data.

## AI Copilot and Knowledge Support

The project includes an AI Copilot intended to help users work with maritime freight information. The project design includes:

- Taught answers for domain-specific questions.
- Retrieval-based answers using the knowledge base.
- SQL/data-query assistance for supported application data.
- Language-model assistance when the selected runtime enables it.

The project knowledge topics include Incoterms, customs and HS codes, shipping documents, container and cargo concepts, freight rates and surcharges, demurrage and detention, ports and congestion, weather and route risk, marine insurance, trade finance, and application/KPI definitions.

> Add the verified knowledge-base question count and measured answer-rate results here when the final evaluation figures are available. Do not treat target question counts as measured results.

## Technology Stack

The project instructions and application configuration identify the following technologies and components:

| Area | Technologies / Components |
|---|---|
| API/backend | FastAPI, Python |
| Data storage | SQLite |
| Agent orchestration | LangGraph |
| Retrieval | FAISS, BM25 |
| Language model | Qwen2.5 family |
| Translation | NLLB-200 |
| Containerization | Docker, Docker Compose |
| Runtime acceleration | NVIDIA CUDA where compatible; CPU runtime is also supported |
| Application interface | Web-based user interface |

Optional embedding and reranking components may be disabled in some runtime configurations.

## Architecture Overview

```mermaid
flowchart TD
    U[Role-based Web Application] --> API[FastAPI Backend]
    API --> AG[Agent Workflow]
    API --> COP[AI Copilot]
    API --> DB[(SQLite Database)]
    API --> FEED[Data Feed Center]

    AG --> ROUTE[Route and Congestion]
    AG --> WEATHER[Weather Risk]
    AG --> PRICE[Spot Quote and Pricing]
    AG --> CUSTOMS[Customs and Tariff]
    AG --> MARGIN[Margin Assessment]
    AG --> DOCS[Documents and Alerts]
    AG --> CARRIER[Carrier Intelligence]

    COP --> TA[Taught Answers]
    COP --> RET[FAISS and BM25 Retrieval]
    COP --> SQL[SQL/Data Query]
    COP --> LLM[Qwen2.5 Model]
    COP --> NLLB[NLLB-200 Translation]

    FEED --> DB
    AG --> DB
    COP --> DB
```

## Runtime Modes

The project supports three runtime configurations described in the project instructions:

| Mode | Intended environment | Behavior |
|---|---|---|
| **FULL** | Compatible NVIDIA GPU with sufficient VRAM | Enables the configured language and translation models using the full-precision setup described in the project instructions |
| **LITE** | Smaller GPU or CPU environment | Uses a lighter/quantized model configuration where supported |
| **OFF** | Environments where local models are disabled | Keeps SQL, taught-answer, and lexical retrieval functionality available without the local language models |

The supplied application screenshot shows a **LITE / CPU-only** run with Qwen2.5-0.5B-Instruct and `facebook/nllb-200-distilled-600M` marked ready. Actual model availability and speed depend on the hardware and runtime.

### Docker Configuration

The repository's application directory has been configured with Docker Compose variants:

- `app/docker-compose.yml`
- `app/docker-compose.cpu-lite.yml`
- `app/docker-compose.gpu.yml`

Example commands from the repository root:

```bash
# CPU / LITE configuration
docker compose -f app/docker-compose.cpu-lite.yml up --build

# Default configuration
docker compose -f app/docker-compose.yml up --build

# GPU configuration (requires compatible NVIDIA setup)
docker compose -f app/docker-compose.gpu.yml up --build
```

If the application requires environment configuration, start from `app/.env.example` and create the local environment file expected by the application. Keep credentials and private values out of Git.

## Google Colab

The project has also been run through Google Colab using the notebook:

`FreightQuote_AI_T4_Colab_Fixed.ipynb`

The notebook is available in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1uD3b2H7GG8i9rn1gNWn4W2WkJ-6RJDci)

**Colab notebook:** [https://colab.research.google.com/drive/1uD3b2H7GG8i9rn1gNWn4W2WkJ-6RJDci](https://colab.research.google.com/drive/1uD3b2H7GG8i9rn1gNWn4W2WkJ-6RJDci)

## Screenshots

The following screenshots illustrate the main application workflows. Each image is followed by a caption, what the screenshot should show, and a short explanation suitable for a project demonstration.

### Login and Account Management

![FreightQuote AI login](screenshots/01-login.png)

**Caption:** Login page

**What to capture:** Show the login form, available sign-in options, and a successful sign-in flow without exposing the password or other credentials.

**How to explain it:** This screen demonstrates the authentication entry point. A registered user enters their credentials, and access is granted after the details are validated.

![Create account](screenshots/02-register.png)

**Caption:** User registration page

**What to capture:** Show the registration form and the available account-role selection. Use sample information and avoid displaying real personal details.

**How to explain it:** This screen allows a new user to create an account by entering the required details and selecting an appropriate role. It demonstrates the onboarding process for users who need access to FreightQuote AI.

![User profile](screenshots/03-profile.png)

**Caption:** User profile and preferences

**What to capture:** Show the profile details and available preferences, such as the selected application language. Use demonstration data rather than private user information.

**How to explain it:** This screen allows a signed-in user to view or manage profile information and application preferences. It demonstrates how the platform provides a personalized workspace.

### Freight Operations

![Spot quote desk](screenshots/04-quote-desk.png)

**Caption:** Freight quotation workspace

**What to capture:** Show the quote creation interface, shipment input fields, quote details, and any visible pricing or status information. Use sample shipment data.

**How to explain it:** This screen demonstrates the freight quotation workflow. Users can enter shipment information and review the resulting quote details to support freight-pricing decisions.

![Route AI](screenshots/05-route.png)

**Caption:** Route AI and maritime route analysis

**What to capture:** Show the selected origin and destination, route options, map or route visualization, and any available distance, congestion, or risk indicators.

**How to explain it:** This screen demonstrates the route-planning capability. Route AI helps users review maritime route options and relevant factors such as distance, port congestion, and route-related risks.

![Weather risk](screenshots/06-weather.png)

**Caption:** Weather risk monitoring

**What to capture:** Show the weather information, affected ports or vessels, and visible risk indicators such as wind, waves, rainfall, or storm conditions.

**How to explain it:** This screen presents weather-related information that may affect maritime transportation. It helps users identify potential weather risks and consider them when reviewing routes and shipment plans.

![Customs and tariff](screenshots/07-customs.png)

**Caption:** Customs and tariff information

**What to capture:** Show the customs or tariff lookup area, HS-code or shipment details, document requirements, and any visible validation results or alerts. Use sample data.

**How to explain it:** This screen demonstrates customs-related support. Users can review tariff and documentation information associated with a shipment and identify missing requirements or potential compliance issues.

![Carrier intelligence](screenshots/08-carriers.png)

**Caption:** Carrier intelligence dashboard

**What to capture:** Show the carrier list or comparison view, including available performance indicators such as carrier score, on-time performance, cost index, or risk status.

**How to explain it:** This screen helps users compare carrier information using the indicators available in the application. It supports more informed carrier selection and freight-planning decisions.

![Data Feed Center](screenshots/09-data-feeder.png)

**Caption:** Data Feed Center

**What to capture:** Show the supported data-ingestion options, upload area, accepted file types, and any visible validation or import status. Do not include confidential source data.

**How to explain it:** This screen demonstrates how operational data can be brought into the platform. Users can submit supported data files and review the available ingestion and data-quality workflow.

### Operational Simulators

![Route simulator](screenshots/10-route-simulator.png)

**Caption:** Route disruption simulator

**What to capture:** Show the route simulation controls, selected scenario or assumptions, and the resulting route or operational impact displayed by the application.

**How to explain it:** This simulator allows users to explore how a route-related change or disruption could affect a shipment plan. It provides a controlled way to examine alternative outcomes before making an operational decision.

![Weather simulator](screenshots/11-weather-simulator.png)

**Caption:** Weather scenario simulator

**What to capture:** Show the weather scenario inputs, adjustable conditions, and the resulting risk or route impact shown in the interface.

**How to explain it:** This simulator demonstrates how changing weather conditions may influence maritime operations. Users can explore a scenario and review the potential impact on route risk and planning.

![Customs simulator](screenshots/12-customs-simulator.png)

**Caption:** Customs and documentation simulator

**What to capture:** Show the selected customs or documentation scenario, relevant shipment inputs, and the resulting validation status, warning, or hold information.

**How to explain it:** This simulator helps users examine how customs or documentation conditions may affect a shipment. It demonstrates how missing or invalid requirements can be identified during the planning process.

### Runtime and Model Configuration

![Docker LITE CPU runtime and model configuration](screenshots/13-docker-lite.png)

**Caption:** Admin dashboard — CPU LITE runtime and AI model status

**What to capture:** Show the selected LITE mode, CPU-only device status, VRAM usage, model readiness, and the available model configuration table. Keep credentials and private system information out of the screenshot.

**How to explain it:** This screen demonstrates the platform's runtime and model administration view. The captured configuration shows a CPU-based LITE setup, with the language and translation models reported as ready. It also shows model loading information and indicates that optional embedding and reranking models are disabled in this configuration.


### Additional Screenshots

The following screenshots show the remaining modules, admin views, simulators, and role-based views.

### Assistant, Approvals and Operations

![AI Copilot](screenshots/14-ai-copilot.png)

**Caption:** AI Copilot. Mira assistant home with suggested prompts.

![Approvals queue](screenshots/15-approvals.png)

**Caption:** Approvals queue. Quote anomalies awaiting human approval, with approval chain and actions.

![Margin and approvals](screenshots/16-margin.png)

**Caption:** Margin and approvals. Average margin, quotes below threshold, and price-versus-cost chart.

![Digital Twin scenario lab](screenshots/17-digital-twin.png)

**Caption:** Digital Twin scenario lab. Stacked what-if controls on a private copy of the data.

![Reports](screenshots/18-reports.png)

**Caption:** Reports. Downloadable PDF reports built from current data.

![Notifications](screenshots/19-notifications.png)

**Caption:** Notifications. Alert feed with severity, target shipment, and reroute messages.

### Admin Console

![Admin runtime](screenshots/20-admin-runtime.png)

**Caption:** Admin runtime. Ticks, cycles, agent performance, and recent agent latency.

![Teach Copilot](screenshots/21-admin-teach-copilot.png)

**Caption:** Teach Copilot. Taught-question progress and the teaching workflow.

![Decisions log](screenshots/22-admin-decisions.png)

**Caption:** Decisions log. Fleet-health decisions with trigger source, score, and risk.

![Users and access](screenshots/23-admin-users-access.png)

**Caption:** Users and access. Account list with roles, status, and failed-login counts.

![Audit log](screenshots/24-admin-audit-log.png)

**Caption:** Audit log. Recorded admin actions such as imports, profile changes, and retention purges.

![Copilot insights](screenshots/25-admin-copilot-insights.png)

**Caption:** Copilot insights. Question routing statistics and top unanswered questions.

![System check](screenshots/26-admin-system-check.png)

**Caption:** System check. Automated health checks on the server clock, tables, and agents.

![Data governance](screenshots/27-admin-data-governance.png)

**Caption:** Data governance. Retention policy by table and the last purge.

![Database](screenshots/28-admin-database.png)

**Caption:** Database. Database size, table count, and row counts per table.

### Command Center

![Operations overview](screenshots/29-command-center-operations.png)

**Caption:** Operations overview. Fleet health, vessels tracked, open tickets, and executive briefing.

![Agents](screenshots/30-command-center-agents.png)

**Caption:** Agents. Live agent timeline and effectiveness by agent.

![Anomalies](screenshots/31-command-center-anomalies.png)

**Caption:** Anomalies. Price-to-cost versus margin chart with flagged quotes.

![Knowledge graph](screenshots/32-command-center-knowledge-graph.png)

**Caption:** Knowledge graph. Agents linked to ticket types and entities.

![Entity explorer](screenshots/33-command-center-entity-explorer.png)

**Caption:** Entity explorer. Facts and related tickets for a selected port.

### Simulators

![Margin simulator](screenshots/34-margin-simulator.png)

**Caption:** Margin simulator. Discount and price-sensitivity what-if on quote margins.

![Carrier outage simulator](screenshots/35-carrier-simulator.png)

**Caption:** Carrier outage simulator. Capacity loss for a carrier and its shipment cost impact.

![Quote cost simulator](screenshots/36-quote-cost-simulator.png)

**Caption:** Quote cost simulator. Fuel, carrier-rate, and currency moves on quote margins.

### Profile, Appearance and Account Recovery

![Workspace background](screenshots/37-profile-appearance.png)

**Caption:** Workspace background. Upload and manage the signed-in workspace background.

![Security](screenshots/38-profile-security.png)

**Caption:** Security. Password change and the account lockout policy.

![Profile photo crop](screenshots/39-crop-profile-photo.png)

**Caption:** Profile photo crop. Cropping a profile photo before saving.

![Profile cover crop](screenshots/40-crop-profile-cover.png)

**Caption:** Profile cover crop. Cropping a cover image before saving.

![Workspace background crop](screenshots/41-crop-workspace-background.png)

**Caption:** Workspace background crop. Cropping the workspace background before saving.

![Reset password](screenshots/42-reset-password.png)

**Caption:** Reset password. Account recovery using the security question.

### Role-Based AI Copilot Views

![Copilot as Admin](screenshots/43-copilot-admin-role.png)

**Caption:** Copilot as Admin. Sidebar and Copilot view for the Admin role.

![Copilot as Freight Broker](screenshots/44-copilot-broker-role.png)

**Caption:** Copilot as Freight Broker. Sidebar and Copilot view for the Freight Broker role.

![Copilot as Auditor](screenshots/45-copilot-auditor-role.png)

**Caption:** Copilot as Auditor. Sidebar and Copilot view for the Auditor role.

![Copilot as Customer](screenshots/46-copilot-customer-role.png)

**Caption:** Copilot as Customer. Reduced sidebar for the Customer role.

## User Roles

The registration and sign-in screens show the following application roles:

- Admin
- Operations Manager
- Freight Broker
- Auditor
- Customer

Demo-account controls are visible on the login screen. For security, do not publish real passwords, security-question answers, tokens, or private credentials in this repository. If demo credentials are required for evaluation, share them through the approved private channel.

## Mentor

**Project Mentor:** Mohamadsipli M.

## Setup and Security Notes

- Review the project requirements and environment configuration before running the application.
- Use the appropriate Docker Compose file for the available hardware.
- NVIDIA GPU mode requires compatible NVIDIA hardware, drivers, and container runtime support.
- Do not commit `.env` files containing secrets, access tokens, passwords, private keys, or local database files.
- Keep `app/.env.example` limited to placeholder configuration values.
- Verify that any sample or demonstration data is clearly identified as sample data.

## Current Evidence and Evaluation Metrics

Use measured results from the final project run when documenting performance. The screenshots currently supplied show a CPU/LITE configuration and application module views, but they do not establish benchmark results across all runtime modes.

| Metric | Result |
|---|---|
| FULL-mode load time | Add measured result |
| LITE-mode load time | Add measured result |
| OFF-mode load time | Add measured result |
| Average response time | Add measured result |
| Memory usage | Add measured result |
| Taught-answer question count | Add verified count |
| Answer rate before tuning | Add measured result |
| Answer rate after tuning | Add measured result |

## Future Enhancements

Potential areas for continued development include:

- Expanding and periodically updating the maritime knowledge base.
- Improving the evaluation of Copilot answer quality.
- Extending live data integrations for ports, carriers, and shipment events.
- Improving model performance across CPU and GPU configurations.
- Adding further reporting and operational analytics.

## Acknowledgement

This project was developed as part of the Infosys Springboard Internship programme.

## License

This project is licensed under the MIT License. See the `LICENSE` file in the repository for the full text.

---
