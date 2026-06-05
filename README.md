# 🔌 API Security Risk Analysis Report

**Author:** Mokshagna  
**Program:** Future Interns — Cybersecurity Internship Task 3  
**Date:** May 2026  

## 📋 About This Assessment
This repository contains a read-only API Security Risk Analysis performed on public demo APIs (JSONPlaceholder and ReqRes). The objective was to test endpoints for authentication flaws, authorization bypasses, and data exposure, mapping all findings directly to the OWASP API Security Top 10 (2023) framework.

## 🛠️ Tools Used
* Postman v11 (API request testing and response inspection)
* OWASP API Security Top 10 Framework (Risk classification)
* Browser DevTools (Header verification)

## 📊 Key Findings
* **Broken Authentication (API2:2023):** Complete access to endpoints without any API key or token.
* **Broken Object Level Authorization / IDOR (API1:2023):** Ability to access other users' full profiles by simply changing sequential IDs in the URL.
* **Broken Function Level Authorization (API5:2023):** Unauthenticated POST and DELETE access, allowing anonymous data creation and deletion.
* **Excessive Data Exposure (API3:2023):** Endpoints returning sensitive PII (phone numbers, exact GPS coordinates) unnecessarily.

## 📁 Repository Contents
* `report.pdf` — The complete 15-page API Security Risk Analysis report including remediation steps.
* `evidence/` — Postman screenshots documenting GET, POST, and DELETE request vulnerabilities.

## ⚠️ Ethics Statement
Testing was strictly limited to public demo APIs specifically designed for testing and learning purposes. No active production environments or private APIs were targeted.
