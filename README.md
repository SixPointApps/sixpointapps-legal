# Privacy Policy — Business Continuity Manager

**Vendor:** SixPointApps  
**Product:** Business Continuity Manager for Jira Cloud  
**Live Policy URL:** https://sixpointapps.github.io/sixpointapps-legal/  
**Effective Date:** December 14, 2026  
**Last Updated:** December 14, 2026  

---

## 1. Introduction & Roles (Controller vs. Processor)

This Privacy Policy describes how **SixPointApps** ("we", "us", or "our") handles information processed by **Business Continuity Manager** (the "App") when installed on an Atlassian Jira Cloud site by an organization ("Customer", "you", or "your").

- **Customer as Data Controller:** With respect to Customer Data entered into or retrieved by the App within your Jira Cloud instance, the Customer is the **Data Controller** and determines the purposes and means of processing.
- **SixPointApps as Data Processor:** The App operates on Atlassian's Forge platform and processes Customer Data strictly on the Customer's behalf and in accordance with the Customer's configuration and instructions. SixPointApps does **not** operate independent external application servers or databases to store Customer Data.

---

## 2. Information We Process

Depending on how your Jira Administrators configure and use the App, the App processes the following categories of data:

1. **Jira User Identifiers:** Atlassian `accountId` values and display names for users designated as Department Survey Leads or App Administrators.
2. **Email Addresses (On-Demand Only):** User email addresses are retrieved on demand from the Jira Cloud REST API (`GET /rest/api/3/user`) solely when an authorized Admin explicitly initiates survey notifications (*Start Survey*), survey reminders (*Send Reminder*), outage alerts (*Send Email*), or an *Offline Email CSV* export. Email addresses are **not** stored in bulk user tables inside the App.
3. **JSM Assets (CMDB) Metadata:** Object type names, CMDB object keys, and application labels retrieved from your configured Jira Service Management (JSM) Assets schema (`api.asApp()`).
4. **Survey & Configuration Data:** Department names, application criticality classifications (`Critical`, `Not Critical`, `Not Used`), continuity/fallback plan descriptions, annual survey cycle timestamps and activity logs, JSM Assets AQL filters, and optional Customer-supplied email provider configuration (such as Microsoft Entra ID Tenant ID, Client ID, Client Secret, and Sender Email).

The App does **not** intentionally collect sensitive personal data (special categories under GDPR Art. 9), payment card details, or government-issued identifiers.

---

## 3. Purpose & Legal Basis of Processing

We process data solely to provide, maintain, and execute the App's core functionality as instructed by the Customer:

- Administering annual Business Continuity / Business Impact Analysis (BIA) surveys across departments;
- Tracking department submission status and maintaining audit logs of survey cycles;
- Generating outage impact views and sending admin-triggered email notifications or CSV exports;
- Enforcing role-based access controls within the App.

Under the GDPR and UK GDPR, processing is performed to fulfill our contractual obligations to the Customer and pursuant to the Customer's legitimate interests in operational resilience, disaster recovery, and IT continuity management (GDPR Art. 6(1)(b) and 6(1)(f)).

**No Secondary Use or Monetization:** SixPointApps does **not** sell Personal Data, does **not** use Customer Data for targeted advertising or marketing, and does **not** use Customer Data to train artificial intelligence or machine learning models.

---

## 4. Data Storage, Residency & Retention

- **Hosting & Residency:** All persisted App data is stored inside **Atlassian Forge Key-Value Store** (`@forge/kvs`), hosted within Atlassian's cloud infrastructure and governed by the Atlassian Cloud data residency settings of the Customer's Jira site.
- **Data Isolation:** Storage is logically isolated per Jira Cloud site and environment (`development` vs. `production`).
- **Retention & Deletion:** Data is retained for as long as the App remains installed on the Customer's Jira Cloud site. Administrators can delete departments or overwrite survey configurations directly within the App at any time. Upon uninstallation of the App, access to the App's Forge storage is terminated and data is deleted in accordance with Atlassian Forge's data lifecycle and retention policies.

---

## 5. Security Measures

We implement technical and organizational safeguards aligned with Atlassian Forge security standards:

- **Encryption in Transit:** All communications between the Jira Cloud UI, Forge resolvers, Atlassian REST APIs, and any configured external email provider occur exclusively over **HTTPS (TLS 1.2+)**.
- **Encryption at Rest:** All data stored in Atlassian Forge Key-Value Store is encrypted at rest by Atlassian.
- **Credential Protection:** Sensitive credentials—such as a Customer-provided Microsoft Graph Client Secret—are stored using Forge's encrypted secret storage (`kvs.setSecret`) and are **never** returned to the frontend UI or written to logs.
- **Principle of Least Privilege:** The App declares only the minimum Atlassian scopes required to operate (`read:servicedesk-request`, `read:cmdb-object:jira`, `read:cmdb-schema:jira`, `read:cmdb-type:jira`, `read:jira-user`, `read:jira-work`, `storage:app`).

---

## 6. Subprocessors & Third-Party Transfers

| Subprocessor | Role & Purpose | When Invoked |
| :--- | :--- | :--- |
| **Atlassian Pty Ltd** | Hosts the Forge compute runtime, authentication, and encrypted Key-Value Store. | Always (core platform) |
| **Resend** (`api.resend.com`) | Transmits survey start, reminder, and outage alert emails when Resend is selected as the email provider. | Only when an Admin clicks *Start Survey*, *Send Reminder*, or *Send Email* |
| **Microsoft Corporation** (`login.microsoftonline.com`, `graph.microsoft.com`) | Transmits emails through the Customer's own Microsoft 365 / Entra ID tenant when Microsoft Graph is configured by the Admin. | Only when configured by the Customer and triggered by an Admin |

Where data is transferred internationally (including via Atlassian or an enabled email provider), transfers are governed by Atlassian's Data Processing Addendum (DPA), Standard Contractual Clauses (SCCs), or equivalent lawful transfer mechanisms.

---

## 7. Data Subject Rights (GDPR, UK GDPR, CCPA/CPRA)

Depending on your jurisdiction, individuals may have rights to access, correct, delete, restrict, or export their Personal Data, or object to certain processing.

- **How to Exercise Rights:** Because SixPointApps acts as a Data Processor within your organization's Jira Cloud site, end users should submit privacy requests directly to their organization's **Jira Administrator** (the Data Controller). SixPointApps will cooperate with Customers to fulfill verified requests within applicable statutory timeframes.
- **CCPA / CPRA Notice (California Residents):** SixPointApps does not "sell" or "share" Personal Information as those terms are defined under the California Consumer Privacy Act (CCPA) as amended by the CPRA, nor do we use or disclose Sensitive Personal Information for purposes outside providing the App.

---

## 8. Security Incident Notification

In the event SixPointApps becomes aware of a confirmed unauthorized disclosure or security breach affecting Customer Data within the App, we will notify affected Customers without undue delay (and in accordance with applicable law) and provide reasonable cooperation for remediation.

---

## 9. Children's Privacy

Business Continuity Manager is an enterprise business-to-business software application and is not intended for use by individuals under the age of 16 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect Personal Data from children.

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in the App, legal requirements, or subprocessors. Updates will be posted to this repository and at https://sixpointapps.github.io/sixpointapps-legal/ with an updated **Last Updated** date.

---

## 11. Contact Information

For privacy inquiries, data protection questions, or legal notices, please contact:

- **Vendor:** SixPointApps
- **Email:** [atlassian.credit323@passinbox.com](mailto:atlassian.credit323@passinbox.com)
