# Medical VA Automation Toolkit

Small, HIPAA-aware admin tools for clinics, built on Google Sheets, Forms and Apps Script. Each one installs inside the clinic's own Google Workspace and ships with a one-page "Data and access" note.

By James Mbari, HIPAA-certified medical virtual assistant.

## Tools
| # | Tool | Status |
|---|---|---|
| 1 | [VA Daily Dashboard and EOD Report](01-va-daily-dashboard/) | Tested in Google Sheets (Nov 24, 2026) |
| 2 | [Insurance Verification Toolkit](02-insurance-verification/) | Tested in Google Sheets (Nov 25, 2026) |
| 3 | [Prior Authorization Tracker](03-prior-auth-tracker/) | Tested in Google Sheets (Dec 1, 2026) |
| 4 | [Referral Tracker](04-referral-tracker/) | Tested in Google Sheets (Dec 1, 2026) |
| 5 | [Patient Intake Pipeline](05-patient-intake/) | Built, needs testing in Google Sheets |
| 6 | [Appointment Reminder and No-Show Reducer](06-appointment-reminders/) | Built, needs testing in Google Sheets |
| 7 | [Clinic HIPAA Security Checklist](07-hipaa-security-checklist/) | Built and checked in a browser |

## About the Google warning
The Sheets tools show "Google hasn't verified this app" the first time they run. That's normal for private scripts. See [GOOGLE-WARNING.md](GOOGLE-WARNING.md) for what it means, why it's safe to continue, and how a clinic's admin can approve the tools.

## If a menu item does nothing
If you click a tool's menu item and nothing happens, with no pop-up and no entry under **Executions** in Apps Script, you are probably signed in to more than one Google account in that browser. This is a known Google bug. Open the sheet in an Incognito window, sign in with only the account that owns it, and the menu will work. Running the function from the Apps Script editor (pick it in the dropdown, then **Run**) works either way.

## Ground rules for every tool
1. No real patient data in demos or templates. Made-up data only.
2. Client data stays in the client's own systems, under the clinic's BAA with Google.
3. No patient data goes to an AI tool unless the clinic has a BAA with that vendor.
4. Collect only the fields the task needs.
5. Every tool includes a "Data and access" note.
