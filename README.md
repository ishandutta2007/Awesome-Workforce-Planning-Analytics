# Awesome-Workforce-Planning-Analytics

# Top Workforce Planning & Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Strategic Headcount Modeling, Org Design & People Analytics*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Planning & Analytics**. These tools help HR, finance, and operations teams model headcount scenarios, align talent strategy with budgets, analyze attrition and retention drivers, and design organizational structures—moving workforce decisions from reactive spreadsheets to continuous, data-driven planning.

**Examples** include Oracle Strategic Workforce Planning, Anaplan, Workday Adaptive Planning, Visier, ChartHop, Pigment, Planful, SAP SuccessFactors, OrgVue, OneStream, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting HRMS foundations, constraint-based scheduling, org chart visualization, and headcount modeling—ideal for HR teams, people analysts, and developers building vendor-neutral workforce planning infrastructure without per-seat SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Strategic Workforce Planning](https://www.oracle.com/)**  
  EPM module for long-term strategic headcount planning with demand drivers (revenue, units produced, claims processed), supply planning via attrition drivers, skills assessment, and average compensation modeling .

- **[Anaplan](https://www.anaplan.com/)**  
  Connected planning platform with Operational Workforce Planning (OWP) that closes the loop between position planning and HCM systems; supports hiring freezes, reduction-in-force modeling with custom severance rules, and plan-to-hire reconciliation .

- **[Workday Adaptive Planning](https://www.workday.com/)**  
  Collaborative workforce planning for HR, finance, and operations with driver-based what-if scenarios, predictive forecasting powered by Workday AI/ML, and organizational design modeling .

- **[Visier](https://www.visier.com/)**  
  People analytics platform with AI-enhanced insights into attrition risk, hiring funnel effectiveness, hybrid work impact, and DEIB progress; customers report an average 293% ROI .

- **[ChartHop](https://www.charthop.com/)**  
  People analytics and headcount planning platform with ChartHop AI for instant insights (e.g., top performers likely to churn, headcount vs. revenue alignment), scenario modeling, and compensation analytics .

- **[Pigment](https://www.pigment.com/)**  
  Multidimensional planning platform with AI Agents for autonomous workforce planning; natively integrates with 30+ business applications and supports simultaneous model imports and end-user changes without locking .

- **[Planful (Workforce Pro)](https://planful.com/)**  
  Financial performance management with Workforce Pro enhancements for granular compensation cost transparency, plan-vs-actuals at the compensation level, custom compensation logic, and live headcount tracking .

- **[SAP SuccessFactors](https://www.sap.com/)**  
  HCM suite with operational headcount and FTE forecasting, position creation, annual salary and merit percentage planning, and plan-vs-actual analytics via SAP Analytics Cloud .

- **[OrgVue (Concentra)](https://www.orgvue.com/)**  
  Organizational design and modeling SaaS on AWS; supports scenario modeling, impact analysis, talent selection, transition management, and multiple org chart visualizations (aligned tree, sunburst, icicle, tree map) .

- **[OneStream (Workforce Planning Express)](https://www.onestream.com/)**  
  Packaged workforce planning solution for headcount and position adjustments (new hires, transfers, terminations) with compensation, benefits, and cost tracking; requires Line Item Modeling and SQL Server 2017+ .

## Open-Source GitHub Projects

- **[Frappe HRMS](https://github.com/frappe/hrms)**  
  Leading open-source HRMS covering full employee lifecycle, attendance, leaves, shifts, recruitment, and organizational hierarchy; serves as the employee data foundation for building custom workforce planning algorithms .

- **[Ever Gauzy](https://github.com/ever-co/ever-gauzy)**  
  Enterprise business management and HRM suite with employee time tracking, shift scheduling, project capacity planning, department budgeting, and workforce cost analytics .

- **[Timefold Solver](https://github.com/TimefoldAI/timefold-solver)**  
  Open-source AI constraint solver (active evolution of OptaPlanner) specialized in employee shift rostering, nurse scheduling, capacity planning, and labor law compliance optimization .

- **[PyWorkforce](https://github.com/rodrigo-arenas/pyworkforce)**  
  Python library for workforce management implementing Erlang C queuing simulation, capacity planning, and multi-skill shift scheduling using Mixed Integer Linear Programming (MILP) .

- **[Staffjoy v2](https://github.com/Staffjoy/v2)**  
  Production-grade microservices application for small-to-midsize workforce management, with shift scheduling, time tracking, and automated schedule notifications .

- **[Horilla HR](https://github.com/horilla/horilla-hr)**  
  Modern open-source HR software with employee directory, shift assignment, leave tracking, performance appraisals, and onboarding workflows; Docker deployment available .

- **[OrangeHRM](https://github.com/orangehrm/orangehrm)**  
  Comprehensive open-source HRM with employee information management, leave management, attendance tracking, recruitment workflows, and organizational structure mapping .

### Additional Strong Open-Source Options

- **dabeng/OrgChart** — JavaScript organization chart plugin for visualizing reporting structures and department headcounts .
- **bumbeishvili/org-chart** — Highly customizable D3.js org chart component with expand/collapse animations and custom HTML templates .
- **cognis-digital/orgchart** — CLI utility for generating org charts and headcount models from CSV/HRIS exports; calculates span of control and validates reporting cycles .
- **Farik** — Lightweight open-source HRMS with people directory, recruitment pipeline, attendance, and Pro-tier AI attrition prediction; MIT licensed and deployable on Vercel .
- **PeopleOps Data Project** — Python/SQL pipeline for transforming raw HR data into an analytics-ready warehouse with attendance, overtime, payroll, and recruitment queries .

**Frameworks for building custom systems**: Combine **Frappe HRMS** or **OrangeHRM** as the employee data foundation, **Timefold Solver** or **PyWorkforce** for constraint-based scheduling and capacity optimization, **dabeng/OrgChart** or **bumbeishvili/org-chart** for organizational visualization, and **PeopleOps Data Project** patterns for HR analytics pipelines. Use **Ever Gauzy** if you need integrated project capacity planning alongside workforce cost analytics.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workforce planning tools handle sensitive employee data; self-hosted solutions require proper access controls, encryption, and compliance with local privacy regulations (GDPR, CCPA, etc.).
- Open-source HRMS platforms provide the data foundation and scheduling optimization, but true strategic workforce planning (long-range headcount modeling, scenario comparison against financial plans) typically requires custom development or integration with BI/planning tools.
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- This list does not constitute HR, legal, or financial advice; evaluate tools against your organization's specific regulatory and operational requirements.

---

**Made for HR leaders, people analytics teams, finance partners, and developers building transparent, self-hostable workforce planning systems.**  
Let's make workforce planning and analytics more open, auditable, and accessible.
