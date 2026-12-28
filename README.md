# Werkslage

Web application for companies with several sites: records and deadlines, tasks per department, staff and invoices in one place. The interface is available in German and English.

Personal project by Mehmet Emir Zeyrek, as of December 2026, in development. This repository presents the project; the source code is not public. All images show made-up demo data.

![Werkslage at a glance](bilder/uebersicht.png)

## What the application does

- **Records and deadlines:** inspections, certificates and permits per site, with expiry date, responsible person and reminder
- **Documents:** reads details from uploaded files; nothing is saved until a person confirms the suggestion
- **E-invoices:** imports XRechnung and ZUGFeRD, issues XRechnung 3.0, checked with the official KoSIT validator
- **Payments:** imports bank statements (CAMT, MT940), matches them to open items and exports DATEV booking batches
- **AI assistant I built myself:** my own trained model (text classification) recognises the topic of a question in German or English. The answer is calculated from the company's data, without an external AI service, and never shows more than the person asking is allowed to see
- **Security:** roles and permissions, two-step login, encryption of documents and salaries, audit log

## Technologies

| Area | Used |
|---|---|
| Server | Node.js 24, without a framework |
| Database | SQLite |
| AI assistant | Text classification with softmax regression, written in JavaScript without external packages |
| Interface | HTML, CSS and JavaScript without a build step |
| Operation | Docker, HTTPS, daily backup with verification |
| Tests | automated with `node --test`: workflows, permissions per role, attacks on every route, interface in the browser |

## Still open

SAP export and bank files have not been tested with real customer systems. A review by independent security experts is still to come.

## Development

Developed with AI assistance.
