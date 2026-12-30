# IT Runbooks

Step-by-step guides for desktop support and field technician work. I write them from my home lab and use them to practice, document and improve how I work.

## Runbooks

| Runbook | Covers | Lab status |
| --- | --- | --- |
| [Windows Autopilot deployment](field-tech/autopilot-deployment.md) | Registering a PC, Intune setup, app deployment, validation and troubleshooting | Core steps tested. Open items are listed at the end of the runbook |

## Labs

**[Intune deployment lab](labs/intune-deployment-lab.pdf):** I took a Windows 11 PC through Autopilot, enrolled it in Intune and deployed an app. The clock was 59 minutes 38 seconds slow, and I deployed the app before fixing it. When the sync failed, I corrected the clock and the next sync worked.

**[Case study: Intune sync failed because the clock was slow](labs/clock-sync-case-study.md):** the symptom, checks, evidence and fix.

![Intune deployment lab summary with circled screenshots](labs/intune-deployment-lab.png)

## Templates

- [PC handoff checklist](templates/pc-handoff-checklist.md)
- [Blank runbook](templates/runbook-template.md)

## About these files

Everything here comes from my own lab, with a fictional company and users. There is no employer or client information. Test any step in your own environment before you use it.

Terrail Hearn | [LinkedIn](https://www.linkedin.com/in/terrailintech)
