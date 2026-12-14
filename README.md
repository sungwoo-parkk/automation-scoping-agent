# Automation Scoping Agent

An MS Teams + Anthropic discovery and planning toolkit built around the [Automation Planning Checklist](./checklists/automation-planning-checklist.md).

## Architecture Overview

1. **End-User Interviewer (`interviewer-agent/`)**
   - Deployed as **one** Copilot Studio agent in MS Teams (backed by Anthropic Claude) for teams of ~10–30+ people.
   - Conducts a ~8-minute async interview per team member, avoids technical jargon, normalizes *"I don't know why"* for newer hires, and optionally collects masked Teams/Clipchamp screen-recording links.
   - Outputs a structured JSON dossier logged via Power Automate to a private SharePoint List.
2. **Builder Synthesis Skill (`.agents/skills/automation-planning-synthesis/`)**
   - Aggregates all respondent JSON dossiers + optional walkthrough transcripts into a unified process map, baseline metrics, a **Why Audit** for SMEs/leads, and a pre-filled `Deep / Light / N/A` Automation Planning Checklist.

## Repo Layout

```text
automation-scoping-agent/
├── README.md
├── checklists/
│   ├── automation-planning-checklist.docx
│   └── automation-planning-checklist.md
├── interviewer-agent/
│   ├── system-prompt.md
│   ├── dossier-schema.json
│   └── sharepoint-list-schema.md
└── .agents/
    └── skills/
        └── automation-planning-synthesis/
            ├── SKILL.md
            └── references/
                └── checklist.md
```

## Section 2 Minimums (For This Scoping Tool)

- **Named owner:** `TODO: Add primary owner` (Backup: `TODO: Add backup owner`)
- **Defined failure path:** If Power Automate fails to log a submission to SharePoint, the agent displays the 4-bullet summary in Teams chat for manual forwarding and sends a failure alert to the owner.
- **Known data footprint:** Reads user Teams chat responses (Entra ID display name/email + text); writes structured JSON dossiers to one private SharePoint List; uses Anthropic Claude under approved enterprise data/retention terms; raw transcripts/recordings deleted after scoping closes.
- **Off-switch documentation:** Unpublish or disable the agent in Copilot Studio (or remove the security group assignment in Teams Admin Center) and revoke the Anthropic API key/connection if using a custom connector.
