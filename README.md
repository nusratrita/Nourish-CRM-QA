# Nourish — CRM & KPI System QA Showcase

QA, requirements, and UX work on the **Nourish CRM & KPI system**, built for **Nourish Bangladesh** at **Right Brain Solution Ltd**.

**Engagement:** February 2023 – Present (ongoing, 3+ years)

> The product is proprietary client software. This repo is a public summary of the QA scope, methodology, and broader contributions.

---

## About the Product

A custom **CRM and KPI tracking system** for Nourish Bangladesh, used internally by their staff to manage field operations, monitor agent performance, and consolidate reporting across the organisation.

The product is **already live** and continues to evolve — the client adds new requirements over time, and each new module gets designed, built, tested, and shipped iteratively.

### Platforms
- **Web** — full CRM & KPI experience for system users and employees
- **Mobile app** — employee-only, mirrors the web's role-based data visibility

### User Hierarchy

The system splits users into two broad types, with role-based data access throughout:

**1. System Users**
- See data across employees according to assigned **permissions**
- Used by HQ / management roles who need cross-team visibility

**2. Employees**
- View what they see based on **designation / role**
- A regular employee sees only their own data
- A **line manager** sees data of every employee under them
- Hierarchy-aware visibility cascades through the org structure

### Core Modules Tested

- **CRM** — employee profiles, farmer records (Nourish agents work directly with farmers), interaction history, and field reports
- **Reports** — employee activity reports, farmer-facing reports, filterable by team / region / time
- **Expense module** — employees log daily expenses; system aggregates totals per employee, team, and time period
- **KPI module** — monthly performance tracking for Nourish agents selling Nourish products
- **Permission system** — fine-grained controls for what each system user / designation can see and do
- **Mobile app** — employee-only, with the same designation-based data scoping as the web

---

## My Role

Manual QA + requirements + light design + UX — acted as a bridge between the client and the development team across the entire engagement.

### What I cover
- **Requirements gathering** — direct conversations with the Nourish client over multiple iterations to understand each new module / change request, surface unclear edge cases, and finalize scope before development
- **Rough designs & wireframes** — translate finalized requirements into rough screen layouts and flow sketches so the dev team has a concrete reference
- **Acceptance criteria for developers** — write clear conditions, business rules, and edge cases for every feature so developers know what "done" looks like
- **Functional QA** — test every release across web and mobile against the agreed criteria
- **UX improvements through testing** — flag usability issues found during testing, propose fixes, and follow them through implementation
- **Permission-matrix testing** — verify role-based visibility on every module so users only see what they should
- **Cross-platform consistency** — make sure mobile and web stay in sync as new features roll out
- **Post-release support** — reproduce client-reported issues, gather follow-up requirements, verify hotfixes, and sign off

---

## Testing Toolkit

| Area | Tools |
|------|-------|
| Bug tracking & task management | Trello |
| Test case management | TestRail, Excel |
| API testing | Postman |
| Real-device testing | Physical Android & iOS devices |
| Communication | Direct client meetings, email |

---

## Testing Types Performed

- **Functional testing** — every new module, change request, and bug fix
- **Regression testing** — full pass before each release to catch side-effects across the live system
- **Smoke testing** — quick health checks on production builds
- **Permission / role-based access testing** — verifying system users vs. employees vs. line managers see exactly what they should
- **Cross-platform testing** — web ↔ mobile parity on shared modules
- **UAT** — final sign-off before pushing changes to production
- **Post-release support testing** — validating client-reported issues and verifying hotfixes

---

## Sample Areas of Focus

- **Hierarchy-aware data visibility** — ensuring a line manager sees their team's data but not peers' data
- **Permission edge cases** — partially permissioned system users, conflicting permission sets, role changes mid-session
- **Expense reporting accuracy** — daily entries rolling up correctly into employee/team/period totals
- **KPI calculation** — monthly agent performance numbers matching source data
- **Farmer / employee report integrity** — making sure filters, date ranges, and aggregations return correct results
- **Mobile app role parity** — employee-only mobile experience reflects the same designation rules as web
- **Iteration safety** — new modules don't break existing live functionality

---

## Contact

**Nusrat Rita** — QA / SDET
- Email: nusratrita00@gmail.com
- GitHub: [@nusratrita](https://github.com/nusratrita)

---

*Nourish CRM & KPI System is proprietary client software built by Right Brain Solution Ltd for Nourish Bangladesh. This repository is a personal portfolio summary and contains no source code or confidential client data.*
