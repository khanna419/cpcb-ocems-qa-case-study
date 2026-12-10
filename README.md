# CPCB Internship Case Study

**Akshat Khanna · Data Analytics Intern · 14 July–13 August 2026**

During my internship at the Central Pollution Control Board (CPCB), I built a Python tool for repeatable testing of industrial emissions and effluent reporting. I also reviewed the monitoring system documentation and redesigned the front page of a separate industry registration portal.

## The problem

CPCB’s Online Continuous Emission and Effluent Monitoring System (OCEMS) relies on readings arriving with the correct timestamps, units, and monitoring station and device associations. Manual submissions in Postman helped me understand the workflow, but repeating them across reporting windows and test scenarios took manual work.

## What I built and tested

- **Python QA automation.** I built a configuration-driven tool that supported one-off checks and scheduled test submissions at 15-minute intervals across multiple stations, devices, and parameters. It recorded API responses so I could review outcomes per device.
- **API validation.** I used Postman and Python to test authenticated, encrypted JSON submissions. I confirmed that a valid test submission was accepted and investigated rejected requests involving parameter registration and reporting windows.
- **Alert scenarios.** I exercised selected above- and below-threshold cases with synthetic readings to study alert behavior. I kept submission acceptance and alert delivery as separate checks.
- **Documentation.** I compared the ODAMS API guide and user manual with the workflows I tested, drafted corrections and FAQs, and prepared annotated copies that made the proposed changes easy to review.
- **APCD portal redesign.** I designed a revised login and registration front page for the Air Pollution Control Device portal, giving compliance documents, key dates, registration, and helpdesk details clearer placement.

## What the results showed

One test returned HTTP 200 alongside an application-level timestamp rejection. Checking both layers made it possible to distinguish a request that reached the server from a reading that passed validation. I also explored how request logs and station-to-device mapping could help reviewers investigate unusual submission patterns.

## Why it matters

Repeatable checks give QA teams a way to spot reporting problems before they affect how monitoring data is interpreted. Clearer documentation helps industry operators configure submissions and diagnose errors. Over time, reliable and traceable monitoring data can support regulatory follow-up on potential exceedances and better-informed decisions about the air and water communities depend on. This case study reports internship QA outcomes. Production adoption and public-health outcomes were outside the scope of my evaluation.

**Tools and concepts** · Python, Postman, REST APIs, JSON, scheduled jobs, response analysis, technical writing, and frontend design.

*Personal portfolio case study. This repository contains the project write-up only.*
