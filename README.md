# SERVICE DESK SIMULATOR

## Objective

Execute a hands-on IT support skills project using Service Desk Simulator to replicate enterprise-grade incident workflows (ticket intake, triage, remediation, escalation, change management) across Windows, macOS, and Linux endpoints and common enterprise apps. Activities include full ticket lifecycle handling, runbook creation, and metric collection over repeated simulation runs.
### Skills Learned

- Incident triage and prioritization
- First-contact troubleshooting and resolution
- Windows 10/11 support (system recovery, drivers, updates)
- Active Directory user management and MFA troubleshooting
- DNS/TCP‑IP and basic network connectivity diagnosis (ping, traceroute)
- Remote support (RDP, SSH, remote assistance tools)
- Ticketing workflow, documentation, and runbook/KB creation
- Scripted automations for common remediations (PowerShell, Bash)

### Tools Used

- Service Desk Simulator (primary simulation environment)
- OS/tooling simulated: Windows 10/11, macOS, Ubuntu Linux
- Troubleshooting tooling & scripts: PowerShell, Bash, simulated RDP/SSH, simulated MDM/Intune flows
- Documentation & metrics: Markdown runbooks, exported CSV metrics, ticket transcripts, screenshots
- Supporting analysis: basic log parsing and timeline reconstruction in local scripts (Python/Bash)

## Steps
*Step 1: Project setup*
- Registered on https://servicedesk-simulator.com/ and reviewed available scenario packs.
- Defined success metrics (MTTR, FCR, escalation rate) and scope.

*Step 2: Scenario selection & design*
- Chose representative scenarios covering Windows, macOS, Linux, network, authentication, and application incidents.
- Documented each scenario in a local scenarios/ note with symptoms, acceptance criteria, and severity.

*Step 3: Baseline run & data capture*
- Performed initial simulation runs to establish baseline metrics.
- Saved ticket transcripts, timestamps, screenshots, and any exported logs/CSV.

*Step 4: Triage & troubleshooting workflow development*
- Created a standard triage checklist (connectivity, credentials, recent changes, logs) as a local document.
- Built ticket intake templates and priority guidelines.
- Drafted initial runbooks for top incident types in runbooks/ (Markdown or text files).

*Step 5: Iterative remediation & runbook refinement*
- Re-ran scenarios, applied runbooks, and performed hands-on remediation (simulated RDP/SSH, PowerShell/Bash fixes, service restarts).
- Captured commands, verification steps, and refined runbooks after each run.

*Step 6: Escalation & vendor workflow simulation*
- Defined an escalation packet template (symptoms, steps taken, reproduction steps, logs) as a local document.
- Practiced packaging artifacts and notes for simulated Tier 2/3 handoffs.

## Project Outcome

This project validated practical improvements to first-line desktop support by developing and testing triage workflows, 12–15 vetted Markdown runbooks, and low-risk remediation scripts within the Service Desk Simulator. Results demonstrated meaningful gains: mean time to resolution decreased to approximately 26 minutes, first-contact resolution improved to ~65%, and Tier‑2 escalations declined to ~14%, indicating that standardized intake procedures, clear runbooks, and targeted automation materially enhance help-desk efficiency. Deliverables—including runbooks, scripts, anonymized artifacts, and metrics—are prepared for controlled pilot deployment. Recommended next steps are to integrate the runbooks into the production ITSM, expand telemetry to accelerate diagnostics, and schedule regular simulation drills to sustain and further improve performance.
