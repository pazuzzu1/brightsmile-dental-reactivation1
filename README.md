# BrightSmile Dental Reactivation Automation

An **n8n-based demonstration project** that coordinates patient reactivation campaigns, follow-up outreach, inbound email handling, and booking confirmations for a fictional dental clinic.

> **Portfolio demo:** This project uses fictional patient data. It is not presented as a production deployment or as evidence of measured clinical/business outcomes.

## The problem

Dental clinics may need to identify patients who are overdue for an appointment, contact them consistently, handle responses, and keep their records updated. Managing these tasks manually can create repetitive administrative work and missed follow-ups.

## The solution

BrightSmile brings these tasks into a connected workflow:

1. **Patient eligibility and campaign creation:** A daily scheduled trigger reads patient records, filters eligible patients, and creates campaign records.
2. **Outbound outreach:** A scheduled campaign flow retrieves ready campaigns, prepares messages using Google Gemini, sends email through Gmail, and records communications and campaign updates.
3. **Follow-up management:** An hourly schedule identifies campaigns due for follow-up, checks attempt limits, and updates or closes campaigns.
4. **Inbound response handling:** A Gmail trigger retrieves incoming messages; JavaScript and Gemini nodes help interpret and route responses, including opt-out, booking, and staff-handling paths.
5. **Booking confirmation:** A POST webhook (`brightsmile/booking-confirmed`) initiates booking-confirmation handling, including patient/campaign record updates and a confirmation email.

These are **workflow capabilities visible in the exported design**, not independently verified end-to-end production results.

## Technology stack

- **n8n:** workflow orchestration, schedules, webhooks, and routing
- **Google Sheets:** demonstration patient, campaign, and communication records
- **Gmail:** outbound email, inbound message monitoring, and confirmations
- **Google Gemini:** AI-assisted message generation and response interpretation
- **JavaScript:** eligibility logic, matching, transformations, and classification parsing

## Workflow architecture

```text
Patient records (Google Sheets)
    |
Daily schedule -> Eligibility filtering -> Campaign creation
    |
Campaign schedule -> Ready campaigns -> AI-assisted outreach -> Gmail
    |                                                   |
    |                                          Communication log / updates
    |
Hourly schedule -> Due follow-ups -> Attempt check -> Update / close

Incoming Gmail -> Interpret response -> Route action
                                    |-> Opt-out handling
                                    |-> Booking request handling
                                    |-> Staff handling

Booking confirmation POST webhook
    -> Find patient / campaign -> Update records -> Confirmation email
```

## Repository contents

```text
brightsmile-dental-reactivation1/
├── README.md
├── screenshots/
│   ├── workflow overview.png
│   ├── patient identification.png
│   ├── outreach.jpg
│   ├── booking confirmation.jpg
│   └── daily report.jpg
└── workflows/
    └── BrightSmile_GitHub_Safe_Workflow.json
```

## Import and setup

1. Install or access a compatible n8n instance.
2. Import `workflows/BrightSmile_GitHub_Safe_Workflow.json` into n8n.
3. Configure your own Google Sheets, Gmail, and Google Gemini credentials.
4. Replace placeholder spreadsheet references and review node-specific sheet names, column mappings, and other environment settings.
5. Prepare **fictional test records** with the columns expected by the workflow.
6. Configure and test the scheduled triggers, Gmail trigger, and booking-confirmation webhook in a safe test environment before enabling the workflow.

**Note:** The public JSON is sanitized for portfolio use. It is not plug-and-play; reconnecting services and validating mappings are required.

## Screenshots

### Workflow overview
![Workflow overview](screenshots/workflow%20overview.png)

### Patient identification
![Patient identification](screenshots/patient%20identification.png)

### Outreach
![Outreach](screenshots/outreach.jpg)

### Booking confirmation
![Booking confirmation](screenshots/booking%20confirmation.jpg)

### Daily report
![Daily report](screenshots/daily%20report.jpg)

All screenshots show the fictional demonstration data described above.

## Security and privacy

- Do not commit `.env` files, API keys, authentication tokens, or real patient records.
- Use fictional records for demonstrations.
- Review imported nodes and exported JSON for any environment-specific identifiers before publishing.
- Do not use this demonstration with real patient data without appropriate privacy, access-control, consent, and operational safeguards.

## Project status

**Demonstration / portfolio project.** The repository illustrates the designed automation and its components; no quantified results or production uptime are claimed.
