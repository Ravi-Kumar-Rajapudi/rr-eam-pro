# rr-eam-pro
RR Enterprise Asset Management Pro (RR-EAM PRO) — Production-ready, AI-augmented Enterprise Asset Management &amp; CMMS web app with predictive RUL analytics, SLA work orders, PM/MRO tracking, CapEx depreciation, and Multi-LLM connectivity (Gemini, Claude, ChatGPT, Copilot)

<div align="center">
  <p><strong>AI-POWERED ENTERPRISE ASSET LIFECYCLE, PREDICTIVE MAINTENANCE &amp; MULTI-LLM SUITE</strong></p>
  <img src="final_pro_imgs/orange_logo.png" alt="RR Enterprise Asset Management Pro Logo" width="210" />
  <h1>RR Enterprise Asset Management Pro (RR-EAM PRO)</h1>
  <p><strong>Comprehensive End-User Manual, AI Maintenance Copilot Guide &amp; Multi-LLM Connector Documentation</strong></p>
  <p>
    <em>Solution Architect &amp; Creator: <strong>Ravi Kumar Rajapudi</strong></em> &bull;
    Direct Support &amp; Inquiries: <a href="mailto:rajapudiravi@gmail.com">rajapudiravi@gmail.com</a> &bull;
    <a href="RR_Enterprise_Asset_Management_PRO_User_Guide.docx">Download Full Word User Guide (.docx)</a>
  </p>
</div>

---

## Document Metadata & Control

| Attribute | Details |
| :--- | :--- |
| **Solution Architect & Creator** | Ravi Kumar Rajapudi |
| **Direct Support & Inquiries** | [rajapudiravi@gmail.com](mailto:rajapudiravi@gmail.com) |
| **Application Edition** | RR-EAM PRO v3.5 (Light & Dark Self-Contained HTML5 Editions) |
| **Supported AI Ecosystems** | Google Gemini, Anthropic Claude, OpenAI ChatGPT, Microsoft Copilot |
| **Release Date** | December 2026 |

---

## Document Contents & Navigation Guide

This comprehensive manual provides step-by-step operational instructions for reliability engineers, maintenance planners, field technicians, data center administrators, and executive stakeholders using **RR Enterprise Asset Management Pro (RR-EAM PRO)**, designed and developed by **Ravi Kumar Rajapudi**.

| Chapter | Module / Topic | Operational Scope |
| :--- | :--- | :--- |
| **[Chapter 01](#chapter-01-platform-overview--pro-architecture)** | Platform Overview & Pro Architecture | Orange-themed light/dark enterprise UI, zero-dependency design, and core Pro capabilities. |
| **[Chapter 02](#chapter-02-deployment-workspace--navigation)** | Deployment, Workspace & Navigation | Local execution, GitHub Pages publishing, 8-module navigation bar, and LocalStorage persistence. |
| **[Chapter 03](#chapter-03-executive-command-dashboard)** | Executive Command Dashboard | Real-time KPI rollups, AI Predictive Failure & RUL Watchlist, and priority maintenance triage. |
| **[Chapter 04](#chapter-04-asset-registry--predictive-health)** | Asset Registry & Predictive Health | Equipment onboarding, OEM serial tracking, health index monitoring, and one-click AI Diagnose. |
| **[Chapter 05](#chapter-05-ai-maintenance-copilot--smart-prompts)** | AI Maintenance Copilot & Smart Prompts | Conversational AI assistant for failure diagnostics, OSHA LOTO SOPs, and 1-click work orders. |
| **[Chapter 06](#chapter-06-multi-llm-connectivity-hub-gemini-claude-chatgpt-copilot)** | Multi-LLM Connectivity Hub | Connecting Google Gemini, Anthropic Claude, OpenAI ChatGPT, and Microsoft Copilot APIs or handoffs. |
| **[Chapter 07](#chapter-07-work-orders-pm-calendar--mro-inventory)** | Work Orders, PM Calendar & MRO Inventory | Closed-loop SLA ticket dispatch (P1–P4), recurring PM schedules, and spare parts restocking. |
| **[Chapter 08](#chapter-08-capex-depreciation-csv-exports--support)** | CapEx Depreciation, CSV Exports & Support | Straight-line financial depreciation modeling, CSV audit exports, troubleshooting, and author contact. |

### Release Evolution & Pro Edition Matrix

| Release | Edition Tier | Key Architectural Milestones |
| :--- | :--- | :--- |
| **v1.0 – v2.4** | RR-EAM Standard | Executive Dashboard, Master Asset Registry, Work Order Lifecycle Tracker, and CSV Export Engine. |
| **v3.0 PRO** | AI & Predictive Engine | Introduced AI Predictive Failure & RUL Watchlist, AI Reliability Copilot, and Orange Enterprise UI. |
| **v3.5 PRO** | Multi-LLM & Light Theme | Added Gemini, Claude, ChatGPT & Copilot Connectors, PM Calendar, MRO Spare Parts, Depreciation Ledger, and Light Enterprise Theme. |

---

## Chapter 01: Platform Overview & Pro Architecture

**RR Enterprise Asset Management Pro (RR-EAM PRO)** is an AI-augmented Enterprise Asset Management and Computerized Maintenance Management System (CMMS) architected by **Ravi Kumar Rajapudi**. Featuring a clean, high-contrast orange-accented light enterprise interface, RR-EAM PRO unites deterministic asset lifecycle tracking, preventive maintenance scheduling, spare parts inventory control, and CapEx depreciation modeling with built-in Artificial Intelligence workflows.

<p align="center">
  <img src="final_pro_imgs/cmd_room.png" alt="RR-EAM PRO AI Operations Command Center" width="750" /><br/>
  <em>Figure 1.1: RR-EAM PRO orange-themed AI operations command center overseeing plant telemetry, work orders, and predictive diagnostics.</em>
</p>

### 1.1 Core Capabilities in RR-EAM PRO

- **AI Predictive Failure & Remaining Useful Life (RUL) Watchlist:** Continuously evaluates equipment health percentages to identify at-risk machines (Health < 80%), estimate remaining operating days, and trigger proactive diagnostics.
- **AI Maintenance Copilot & Smart Prompt Accelerators:** Interactive reliability assistant that injects live fleet telemetry into root-cause diagnostics, OSHA Lockout/Tagout (LOTO) repair procedures, and CapEx repair-vs.-replace evaluations.
- **Multi-LLM Connectivity Hub (Gemini, Claude, ChatGPT, Copilot):** Open AI integration hub allowing teams to store local API keys or launch context-rich fleet prompts directly inside Google Gemini, Anthropic Claude, OpenAI ChatGPT, or Microsoft Copilot.
- **Preventive Maintenance (PM) Calendar & MRO Spare Parts:** Tracks recurring time-based maintenance intervals and monitors critical spare parts stock levels against minimum reorder thresholds.
- **CapEx Valuation & Straight-Line Depreciation Ledger:** Automatically computes annual depreciation expense and current Net Book Value (NBV) across all capitalized equipment.

---

## Chapter 02: Deployment, Workspace & Navigation

### 2.1 Zero-Dependency Single-File Deployment

RR-EAM PRO is packaged as a self-contained HTML5/JavaScript application with embedded visual assets. No Node.js build tools, backend databases, or external web servers are required.

1. **Step 1: Local Desktop or Tablet Launch** — Double-click `RR_Enterprise_Asset_Management_Pro_Light.html` (or `index.html`) to open the workspace immediately in Google Chrome, Microsoft Edge, Mozilla Firefox, or Apple Safari.
2. **Step 2: Cloud Hosting via GitHub Pages** — Rename the HTML file to `index.html`, upload it to the `main` branch of a GitHub repository, navigate to **Settings > Pages**, select **Deploy from a branch** (`main` / `root`), and open your live URL.
3. **Step 3: Verify Creator & Support Attribution** — Click the **Ravi Kumar Rajapudi** profile pill in the top-right header at any time to view creator details, official RR branding, and direct email support (`rajapudiravi@gmail.com`).

> **Browser LocalStorage Persistence & CSV Backup Best Practice**  
> All newly registered assets, dispatched or completed work orders, PM intervals, MRO spare part restocks, and LLM API keys are automatically saved in your browser's `LocalStorage`. Export your CSV reports regularly before clearing browser cache or switching workstations.

### 2.2 Eight-Module Workspace Navigation Bar

| Navigation Tab | Primary Functional Capabilities |
| :--- | :--- |
| **Command Dashboard** | Executive KPI cards, AI Predictive Failure & RUL Watchlist, priority work order feed, and industry overview. |
| **Asset Registry** | Searchable, filterable equipment inventory table with health progress bars and 1-click `AI Diagnose` buttons. |
| **Work Orders** | SLA maintenance dispatch board (P1 Critical to P4 Preventive) with Open, In Progress, and Completed states. |
| **AI Maintenance Copilot** | Live diagnostic chat console with target asset context selector, Smart Prompts, and `+ Convert to Work Order`. |
| **Multi-LLM Connectors** | Configuration cards for Google Gemini, Anthropic Claude, OpenAI ChatGPT, and Microsoft Copilot. |
| **PM & MRO Inventory** | Recurring preventive maintenance schedule with 1-click `Dispatch PM` and spare parts `+2 Restock` controls. |
| **CapEx & Depreciation** | Straight-line financial depreciation table showing Acquisition Cost, Useful Life, Age, Annual Depr., and NBV. |
| **User Guide** | Integrated quick-reference operational guide embedded directly inside the application. |

---

## Chapter 03: Executive Command Dashboard

The Command Dashboard is the default landing screen of RR-EAM PRO. It synthesizes real-time asset health, financial book value, and maintenance backlog telemetry into five executive KPI cards and two live action feeds.

<p align="center">
  <img src="final_pro_imgs/holo_eng.png" alt="Plant Reliability Engineer Reviewing AI Asset Telemetry" width="720" /><br/>
  <em>Figure 3.1: Plant reliability engineer reviewing AI-driven asset telemetry and predictive maintenance indicators.</em>
</p>

### 3.1 Executive KPI Cards & Operational Benchmarks

| KPI Metric Card | Calculation & Operational Decision Use |
| :--- | :--- |
| **Managed Assets** | Total count of serialized physical equipment registered across all sites (100% tracked). |
| **Net Fleet Book Value** | Sum of current Net Book Values across all assets after straight-line depreciation. |
| **Fleet Availability (%)** | Percentage of assets currently in `Operational` status (Enterprise SLA Target: `>= 95.0%`). |
| **AI Risk Watchlist** | Count of assets flagged with Health Score `< 80%` requiring proactive reliability intervention. |
| **Open Work Orders** | Count of active maintenance tickets currently in `Open` or `In Progress` status. |

### 3.2 Using the AI Predictive Failure & RUL Watchlist

- **Remaining Useful Life (RUL) Estimation:** Each asset scoring below 80% health appears automatically in the Watchlist with its site location, current health percentage, and estimated RUL in days.
- **Direct AI Diagnose Trigger:** Click the orange **AI Diagnose** button on any Watchlist card to switch immediately to the AI Maintenance Copilot pre-loaded with that asset's telemetry and OSHA LOTO diagnostic procedure.

---

## Chapter 04: Asset Registry & Predictive Health

The Asset Registry maintains the authoritative system of record for manufacturing robotics, high-voltage power grid equipment, enterprise data center hardware, and HVAC/facility systems.

<p align="center">
  <img src="final_pro_imgs/ai_blueprint.png" alt="AI-Assisted Engineering Blueprint Inspection" width="720" /><br/>
  <em>Figure 4.1: AI-assisted engineering blueprint inspection and digital asset lifecycle management in RR-EAM PRO.</em>
</p>

### 4.1 Registering New Enterprise Equipment

1. **Step 1: Navigate to Asset Registry** — Click the **Asset Registry** tab in the top navigation bar and click **+ Register New Asset**.
2. **Step 2: Enter Technical & Site Metadata** — Input the Asset Name (e.g., `FANUC Welding Robot #9`), OEM Serial Number, Category, and physical Site/Location.
3. **Step 3: Configure Health & CapEx Valuation** — Select Operational Status (`Operational`, `Warning`, `Maintenance`, `Offline`), set Health Score (`0–100%`), and enter Acquisition Cost (`$`) and Useful Life (`Years`).
4. **Step 4: Commit to Registry** — Click **Save Asset**. The new asset is assigned a unique `AST-XXXX` ID, saved to `LocalStorage`, and immediately reflected in Dashboard KPIs and the Depreciation Ledger.

### 4.2 Searching, Filtering & Running Asset Diagnostics

- **Multi-Criteria Filtering:** Filter the master table simultaneously by keyword (`ID`, `Name`, `Serial`, `Site`), Equipment Category, and Lifecycle Status.
- **Row-Level AI Diagnose & Decommissioning:** Click **AI Diagnose** on any equipment row to run an AI root-cause and SOP analysis, or click **Delete** to remove decommissioned equipment.

---

## Chapter 05: AI Maintenance Copilot & Smart Prompts

The AI Maintenance Copilot bridges telemetry monitoring and field execution. By selecting a Target Asset and Active AI Engine on the left panel, engineers generate structured diagnostics and convert them into dispatched work orders with a single click.

<p align="center">
  <img src="final_pro_imgs/prompt_alert.png" alt="Intelligent Prompt-Driven Anomaly Detection" width="700" /><br/>
  <em>Figure 5.1: Intelligent prompt-driven anomaly detection and automated risk alerting inside the RR-EAM PRO AI Copilot.</em>
</p>

### 5.1 Smart Prompt Accelerators

| Smart Prompt Button | Automated Diagnostic Output |
| :--- | :--- |
| **Fleet Failure Risk & RUL Audit** | Scans all assets below 80% health, ranks failure risk, and outputs estimated Remaining Useful Life (RUL) in days. |
| **Generate OSHA LOTO & Repair SOP** | Produces a step-by-step Lockout/Tagout (LOTO) isolation, sensor inspection, and OEM calibration checklist for the selected asset. |
| **Optimize Open Work Order Backlog** | Prioritizes active tickets by safety severity and production downtime exposure. |
| **CapEx Repair vs. Replace Analysis** | Compares current Net Book Value and elapsed service life to recommend preventive overhaul vs. capital replacement. |

### 5.2 Converting AI Recommendations into Work Orders

1. **Step 1: Select Target Asset & AI Engine** — Choose the equipment from the **Target Asset Context** dropdown and pick either the Built-in Reliability Engine or a connected cloud LLM.
2. **Step 2: Run Smart Prompt or Custom Question** — Click any Smart Prompt accelerator or type a custom engineering query into the Live Diagnostic Console and click **Analyze**.
3. **Step 3: One-Click Work Order Dispatch** — Click **+ Convert Recommendation to Work Order** beneath the AI response to automatically create and open a new `P2-High` work order pre-populated with the diagnostic scope.

---

## Chapter 06: Multi-LLM Connectivity Hub (Gemini, Claude, ChatGPT, Copilot)

RR-EAM PRO includes an open Multi-LLM Connectivity Hub supporting **Google Gemini**, **Anthropic Claude**, **OpenAI ChatGPT**, and **Microsoft Copilot**. Teams can configure local API keys or use zero-setup Context Handoff links to launch external AI sessions pre-loaded with live RR-EAM PRO fleet telemetry.

<p align="center">
  <img src="final_pro_imgs/llm_hub.png" alt="Multi-LLM Ecosystem Connectivity" width="750" /><br/>
  <em>Figure 6.1: Multi-LLM ecosystem connectivity supporting OpenAI ChatGPT, Google Gemini, Anthropic Claude, and Microsoft Copilot.</em>
</p>

### 6.1 Supported AI Platforms & Integration Modes

| AI Provider | Configured Model | Capabilities & Handoff Workflow |
| :--- | :--- | :--- |
| **Google Gemini** | `gemini-2.5-pro` | Multimodal & Long-Context analysis; supports local API key storage + 1-click launch to `gemini.google.com`. |
| **Anthropic Claude** | `claude-sonnet-4` | Deep Engineering Root-Cause reasoning; supports local API key storage + 1-click launch to `claude.ai`. |
| **OpenAI ChatGPT** | `gpt-4o` | Reasoning & SOP Synthesis; supports local API key storage + 1-click launch to `chatgpt.com`. |
| **Microsoft Copilot** | `Enterprise M365 / Azure` | Enterprise Workflow Sync; supports local API key storage + 1-click launch to `copilot.microsoft.com`. |

### 6.2 Using 'Copy Fleet Context & Open'

1. **Step 1: Open Multi-LLM Connectors Tab** — Navigate to **Multi-LLM Connectors** to view all four provider cards.
2. **Step 2: Save Optional API Key** — Paste your organization's API key and click **Save**. Keys are stored strictly in your local browser storage and never sent to third-party servers.
3. **Step 3: Launch External AI with Live Context** — Click **Copy Fleet Context & Open [Provider]**. RR-EAM PRO automatically copies a structured summary of your total assets, at-risk equipment, and open work orders to your clipboard and opens the selected AI platform in a new browser tab—ready to paste (`Ctrl+V` / `Cmd+V`).

<p align="center">
  <img src="final_pro_imgs/ai_net.png" alt="Cross-Platform AI Intelligence Network" width="700" /><br/>
  <em>Figure 6.2: Cross-platform AI intelligence network synchronizing enterprise asset telemetry across cloud LLM assistants.</em>
</p>

---

## Chapter 07: Work Orders, PM Calendar & MRO Inventory

### 7.1 Work Order Lifecycle & SLA Dispatch

The Work Orders module tracks maintenance execution across four SLA tiers—**P1 Critical (< 2h)**, **P2 High (< 8h)**, **P3 Medium (48h)**, and **P4 Preventive**—and three workflow stages: `Open`, `In Progress`, and `Completed`. Clicking **Complete** on a ticket automatically restores the linked asset's status to `Operational` and updates its health index.

<p align="center">
  <img src="final_pro_imgs/field_team.png" alt="Field Maintenance Engineers Collaborating On-Site" width="720" /><br/>
  <em>Figure 7.1: Field maintenance engineers collaborating on-site with AR-assisted asset telemetry and mobile work order dispatch.</em>
</p>

### 7.2 Preventive Maintenance Calendar & MRO Spare Parts

- **Preventive Maintenance Calendar:** Displays recurring maintenance intervals (30-day, 60-day, 90-day, 180-day) and next due dates. Click **Dispatch PM** on any schedule item to generate a `P4 Preventive` work order immediately.
- **MRO Critical Spare Parts Inventory:** Tracks SKU stock levels against minimum reorder thresholds. Low-stock items are highlighted in red; click **+2 Restock** when replenishment shipments arrive.

<p align="center">
  <img src="final_pro_imgs/cont_imp.png" alt="AI-Driven Continuous Reliability Improvement Loop" width="720" /><br/>
  <em>Figure 7.2: AI-driven continuous reliability improvement loop linking preventive schedules, spare parts readiness, and uptime optimization.</em>
</p>

---

## Chapter 08: CapEx Depreciation, CSV Exports & Support

### 8.1 CapEx Straight-Line Depreciation & CSV Reporting

- **Straight-Line Depreciation Ledger:** Under the **CapEx & Depreciation** tab, RR-EAM PRO calculates Annual Depreciation (`Acquisition Cost / Useful Life`) and current Net Book Value (`NBV`) for every registered asset.
- **One-Click CSV Audit Exports:** Export both the complete Asset Registry (including `NBV` and `Health %`) and the Work Order Ledger to CSV files for Excel pivot modeling, Power BI dashboards, or financial audits.

### 8.2 Multi-Industry Deployment Gallery

<p align="center">
  <img src="final_pro_imgs/ford_ev.png" alt="EV Manufacturing Robotic Assembly Line" width="700" /><br/>
  <em>Figure 8.1: EV manufacturing robotic assembly line tracked in RR-EAM PRO.</em>
</p>

<p align="center">
  <img src="final_pro_imgs/grid.png" alt="High-Voltage Power Transmission Grid Infrastructure" width="680" /><br/>
  <em>Figure 8.2: High-voltage power transmission grid infrastructure managed via RR-EAM PRO field workflows.</em>
</p>

<p align="center">
  <img src="final_pro_imgs/datacenter.png" alt="Enterprise Data Center Clusters and Cooling Systems" width="700" /><br/>
  <em>Figure 8.3: Mission-critical enterprise data center clusters and cooling systems monitored in RR-EAM PRO.</em>
</p>

### 8.3 About the Creator & Technical Support Contact

**RR Enterprise Asset Management Pro (RR-EAM PRO)** was conceived, architected, and developed by **Ravi Kumar Rajapudi** to deliver modern AI-assisted asset reliability and multi-LLM connectivity in a fast, intuitive web platform.

<table>
  <tr>
    <td width="160" align="center">
      <img src="final_pro_imgs/ravi.png" alt="Ravi Kumar Rajapudi" width="130" />
    </td>
    <td>
      <h3>Ravi Kumar Rajapudi</h3>
      <p><strong>Creator &amp; Principal Architect — RR Enterprise Asset Management Pro (RR-EAM PRO)</strong></p>
      <p>For technical support, AI connector setup assistance, enterprise customization inquiries, or product feedback, please contact the creator directly:</p>
      <p><strong>Direct Email Support:</strong> <a href="mailto:rajapudiravi@gmail.com">rajapudiravi@gmail.com</a></p>
      <img src="final_pro_imgs/orange_logo.png" alt="RR Enterprise Asset Management" width="90" />
    </td>
  </tr>
</table>
