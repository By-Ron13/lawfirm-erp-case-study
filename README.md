# Law Firm Management System (Frappe / ERPNext Case Study)

> **Note:** Source code is hosted in a private repository due to client confidentiality. This public repository documents the architecture, modules, and engineering work delivered.

## Overview
A custom **Frappe / ERPNext (v15)** application (`lawfirm_custom v0.0.1`) engineered for a legal practice to automate matter intake, court scheduling, e-filing integration, client billing, and compliance with the **Kenya Data Protection Act (2019)**.

## Key Engineering Highlights

* **Kenya Judiciary E-Filing / CTS Integration:** Integrated with the Kenya Judiciary e-filing / Case Tracking System (CTS) API.
* **Automated Court & Deadline Reminders:** Built scheduled email notifications that send immediately upon event creation, followed by automated **7-, 5-, 3-, and 1-day** reminders plus configurable **custom reminder intervals**.
* **Case, Briefing & Document Tracking:** Implemented custom DocTypes and reports including **File Opening Card**, **General Register**, **Court Date**, **Original Document**, and custom legal approval workflows.
* **Lead & Client Conversion:** Built end-to-end lead briefing tracking and conversion workflows into active client matters.
* **Financial & Arrears Modules:** Implemented **Quotations/Billing**, an **Arrears Tracker**, and **Budget Rollover** automation.
* **Kenya Data Protection Act (2019) Compliance:** Enforced **Role-Based Access Control (RBAC)**, full **audit trails**, **encryption**, and automated off-server backups to an external **NAS** drive.

## Tech Stack
* **ERPNext:** `15.115.0`
* **Frappe Framework:** `15.113.4`
* **Custom App:** `lawfirm_custom` (`0.0.1`)
* **Backend:** Python
* **Database:** MariaDB
* **Frontend:** Frappe Desk, JavaScript, HTML/CSS
