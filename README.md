# SKYJACK Financial Intelligence

Financial intelligence, operational visibility and executive decision-making.

[**Explore the live application →**](https://skyjack-portfolio-demo.vercel.app)

[![Executive overview using independent fictional demonstration data](assets/showcase/overview.png)](https://skyjack-portfolio-demo.vercel.app)

**2nd Place — 2026 Prompt to Pitch Competition · $1,000 Team Prize**

## Project overview

SKYJACK Financial Intelligence is an AI-enabled financial intelligence prototype developed for the 2026 Prompt to Pitch competition.

The platform brings financial analysis, operational data, trade intelligence, data validation and executive reporting into a unified application. It was designed to help decision-makers identify financial irregularities, investigate underlying evidence and evaluate potential opportunities.

The original competition prototype integrates generative AI with structured financial analysis and governed decision-making workflows.

## Explore the platform

### Financial intelligence

Explore financial statements, operating performance, earnings bridges, regional sales, irregular costs and supporting evidence through an interactive financial workspace.

### Trade and tariff analysis

Analyze shipments, customs records and tariff exposure. Simulate hypothetical tariff scenarios and evaluate their financial implications.

### Data Gateway

Validate, classify and review financial records through a structured ingestion pipeline. Identify anomalous records and quarantine exceptions before incorporating data into the workspace.

### Investigations and governance

Investigate financial irregularities, trace supporting evidence and simulate role-based review, approval and correction workflows.

### Ask SKYJACK

Explore financial questions through a grounded analysis interface. The original prototype integrates Gemini, while the public demonstration uses deterministic local analysis.

### Report Studio

Generate executive financial briefings and export structured reports as PowerPoint presentations, Excel spreadsheets and CSV files.


<table>
  <tr>
    <td width="50%"><strong>Financial intelligence</strong><br><a href="assets/showcase/financials.png"><img src="assets/showcase/financials.png" alt="Financial intelligence dashboard with fictional financial data"></a></td>
    <td width="50%"><strong>Tariff simulator</strong><br><a href="assets/showcase/tariff-simulator.png"><img src="assets/showcase/tariff-simulator.png" alt="Tariff scenario simulation with fictional shipments"></a></td>
  </tr>
  <tr>
    <td width="50%"><strong>Data Gateway</strong><br><a href="assets/showcase/data-gateway.png"><img src="assets/showcase/data-gateway.png" alt="Validation of fictional sample ledger records"></a></td>
    <td width="50%"><strong>Report Studio</strong><br><a href="assets/showcase/report-studio.png"><img src="assets/showcase/report-studio.png" alt="Executive report preview generated using fictional data"></a></td>
  </tr>
</table>

## Engineering highlights

**Financial domain engines**

Dedicated logic supports financial reconciliation, anomaly detection, tariff simulation, opportunity analysis and report generation.

**Grounded AI integration**

The original application combines structured financial context with server-side generative AI integration, maintaining a distinction between calculated financial results and generated explanations.

**Data validation and governance**

Structured ingestion, evidence references, role-based workflows and audit history support accountable financial decision-making.

**Interactive reporting**

Financial information can be transformed into downloadable executive presentations and structured spreadsheet reports.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Visualization | D3, TopoJSON, custom financial charts |
| Backend — original prototype | Express |
| AI — original prototype | Google Gemini |
| Authentication — original prototype | Supabase |
| Data processing | Papa Parse, SheetJS |
| Reporting | PptxGenJS, XLSX |
| Public demonstration hosting | Vercel |

## Public demonstration

The publicly accessible portfolio edition preserves the original financial workspace while using independently authored fictional data, simulated user roles and browser-local persistence.

No account is required. The demonstration operates without live generative AI, external database access or production financial records.

[**Launch the public demonstration →**](https://skyjack-portfolio-demo.vercel.app)

## Competition recognition

Developed as part of a four-person team for the 2026 Prompt to Pitch competition, earning second place overall and a $1,000 team prize.

Koen Kirschner contributed as lead developer and demonstration contributor.

## Disclaimer

This application is a student competition prototype and independent portfolio demonstration. It is not an officially deployed SKYJACK product and is not connected to SKYJACK systems.

All financial records in the public demonstration are fictional.

<details>
<summary>Run the original authenticated competition prototype locally</summary>

The separately hosted portfolio demonstration does not require these setup steps. The source repository contains the original authenticated prototype; the public demonstration is a separate reviewed static build.

The repository has a Bun lockfile.

```bash
bun install --frozen-lockfile
cp .env.example .env
bun run dev
```

Open [http://localhost:3000](http://localhost:3000). To go past sign-in, use a dedicated Supabase demo project, apply the checked-in [migrations](supabase/migrations/), set the URL and publishable-key variables in `.env`, and provision the demo roles with `bun run scripts/provision-demo-users.ts` using that project's server-side provisioning variables. See [`.env.example`](.env.example) for the list. Gemini is optional, and its key belongs on the server only.

```bash
bun run lint
bun run check:opportunity-scope
bun run check:auth-access
bun run build
```

There is no production ERP or customs integration. Review state and approvals demonstrate the experience; they are not a production-grade audit trail.

</details>

[GitHub profile](https://github.com/koenkirschner21-oss) · [LinkedIn](https://www.linkedin.com/in/koenkirschner)
