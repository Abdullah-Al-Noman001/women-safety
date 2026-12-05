# Women Safety

**AI-Based Women Safety Incident Reporting and Classification System**

A web platform where women in Bangladesh can report harassment, stalking and abuse, upload evidence, track their reports, get AI-based guidance and safe-route suggestions, and send an SOS to their emergency contacts. AI classifies each report, and support moderators review it, so final decisions always stay with humans.

This repository holds the clickable prototype built for the SE 231 Software Analysis & Design Capstone Project.

> **Academic prototype.** It runs entirely in the browser with synthetic data. Do not use it to store real incident reports or personal information.

---

## Project information

| | |
|---|---|
| University | Daffodil International University |
| Course | SE 231: Software Analysis & Design Capstone Project |
| Semester | Fall 2026 |
| Batch / Section | 44 / F2 |
| Group | 8 |
| Course teacher | Farah Ulfat Athoi, Lecturer |

### Team

| Name | ID |
|---|---|
| Izaz Mahmud Emon | 251-35-003 |
| Md. Abdullah Al Noman | 251-35-072 |
| Tawhidul Islam | 251-35-422 |

---

## Objectives

- Provide a secure and confidential platform for reporting incidents.
- Support reporting in Bangla and English.
- Classify reports with AI and give reporters guidance and safe routes.
- Help reporters in danger with emergency contacts and SOS alerts.
- Let support moderators review reports and issue warnings.

## User roles

| Role | What they do |
|---|---|
| **Reporter** | Submits and tracks reports, uploads evidence, gets AI guidance and safe routes, manages emergency contacts, sends SOS, receives alerts. |
| **Support Moderator** | Signs up and signs in, receives alerts (including SOS), classifies and reviews reports, updates their status, issues warnings. |
| **System Administrator** | Signs up and signs in, receives alerts, classifies and reviews reports, and issues warnings in the same way as a moderator. |

## Features (14 use cases)

| # | Use case | Role | Where in the prototype |
|---|---|---|---|
| 01 | Sign Up | All | Sign Up tab on the start screen |
| 02 | Sign In | All | Sign In tab on the start screen |
| 03 | Submit Report | Reporter | **Submit Report** |
| 04 | View Reports | Reporter | **View Reports** (only your own reports) |
| 05 | Track Report | Reporter | **Track Report** (enter a report ID) |
| 06 | Get Guidance (AI) | Reporter | **Get Guidance (AI)** |
| 07 | Upload Evidence | Reporter | Optional file on Submit Report, and **Upload Evidence** |
| 08 | Add Emergency Contacts | Reporter | **Add Emergency Contacts** |
| 09 | Send SOS | Reporter | **Send SOS** (confirmation, then alert) |
| 10 | Find Safe-Route (AI) | Reporter | **Find Safe-Route (AI)** |
| 11 | Receive Alerts | Reporter, Moderator, Admin | **Receive Alerts** (reporters see warnings and notices, staff see SOS alerts) |
| 12 | Classify Report (AI) | Moderator, Admin | Runs automatically on submit, and **Classify Report (AI)** in the staff menu |
| 13 | Review Report | Moderator, Admin | **Review Report** |
| 14 | Issue Warning | Moderator, Admin | **Issue Warning** (select a user, write a message) |

Other details:

- **Bangla and English input.** Reports and guidance queries can be written in either language.
- **Soft pink, mobile-style design.** One light pink theme with rounded cards, pill buttons, a bottom navigation bar (with a **More** menu for every feature) and gentle animations. Animations are switched off for people who prefer reduced motion. There is no theme switcher.
- **Keyboard friendly.** Press Enter on the Sign In or Sign Up form to submit it.
- **Responsive layout** for desktop and mobile.

## Out of scope

Emergency dispatch, police investigation, legal judgment, and integration with police or government systems.

---

## Getting started

The prototype is a single HTML file with no build step and no dependencies.

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).

Or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

An internet connection is only needed for the Google Fonts typeface. Without it, the page falls back to the system font.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Reporter | `reporter@demo.com` | `1234` |
| Support Moderator | `mod@demo.com` | `1234` |
| System Administrator | `admin@demo.com` | `1234` |

You can also create your own account on the **Sign Up** tab (password of at least 6 characters).

### Suggested walkthrough

1. Sign in as the **Reporter** and open **Submit Report**. Write an incident in English or Bangla and attach a photo. The report is classified and gets an ID such as `RPT-1003`.
2. Open **Track Report** and enter the ID to see its status.
3. Open **Add Emergency Contacts** and save a contact, then press **Send SOS** and confirm.
4. Try **Get Guidance (AI)** and **Find Safe-Route (AI)**.
5. Click **Sign out**, then sign in as the **Support Moderator** (type the password and press Enter). Open **Receive Alerts** to see the SOS, try **Classify Report (AI)**, then **Review Report** to update a report's status.
6. Open **Issue Warning**, select a user and send a warning. Sign in as that user to see it under **Receive Alerts**.

---

## How the prototype works

| Area | Behaviour in this prototype |
|---|---|
| Classification | Runs automatically when a report is submitted. Moderators and admins can also re-run it from **Classify Report (AI)**. Keyword-based, in English and Bangla. Categories: Harassment, Domestic Violence, Cyber Crime, Theft / Robbery, Physical Assault, Other. It also sets a priority (High or Normal) and a confidence score. Low-confidence reports go to a moderator. |
| Guidance | Rule-based advice for being followed, harassment, online abuse, violence or threats, and theft. Answers come back in Bangla when the question is written in Bangla. |
| Safe route | Three simulated routes with a safety score and travel time. |
| SOS and live location | Simulated. The alert is shown to moderators and the contacts' names are listed, but nothing is sent and the browser location is not used. |
| Data | Held in memory. It resets when the page is reloaded. Nothing is saved in the browser. |

### Known limitations

- The AI parts are simple rules that stand in for the real machine-learning models.
- Passwords are kept in memory as plain text. The full system is designed to store them encrypted.
- The menus and labels are in English. Only report text and AI guidance support Bangla.
- There is no backend, database, real notification delivery, or encrypted storage.

---

## Documentation

The full analysis and design document covers:

- Introduction, objectives and key features
- Scenario writing, stakeholders and user profiles
- Scope and feasibility study
- Project block diagrams
- Software Requirement Specification (FR01 to FR14), use case diagram and 14 use case descriptions
- Activity and state diagrams, sequence diagrams, class diagram and ER diagram
- Prototype

## Tech stack

HTML, CSS and vanilla JavaScript in one file (`index.html`). No frameworks or build tools.

## License

No license has been chosen yet. Add one (for example MIT) before reusing or publishing this work.
