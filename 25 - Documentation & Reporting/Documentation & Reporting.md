# Documentation and Reporting

## Introduction to Documentation and Reporting

Report should state the testing period and include a snapshot-in-time disclaimer, since changes to in-scope systems after testing are not captured.

```text
All testing activities were performed between <START_DATE> and <END_DATE>.
This report represents a snapshot in time during the aforementioned testing period, and <COMPANY> cannot attest to the state of any client-owned information assets outside of this testing window.
```

## Notetaking & Organization

Notes plus tool/log output are the raw input to the draft report. Keep organized and repeatable for client questions or network issues during testing.

### Notetaking Sample Structure

- Attack Path - foothold-to-compromise path, screenshots/output for later report reuse
- Credentials - centralized compromised creds/secrets
- Findings - subfolder per finding with narrative + evidence
- Vulnerability Scan Research - avoid redoing already-tried research
- Service Enumeration Research - services investigated, failed attempts, promising leads
- Web Application Research - interesting apps from subdomain brute-forcing, default creds tried
- AD Enumeration Research - step-by-step AD enum performed, areas to follow up
- OSINT - interesting info collected, if in scope
- Administrative Information - PM/POC contacts, RoE objectives, running to-do list
- Scoping Information - in-scope IPs/CIDRs, URLs, provided creds
- Activity Log - high-level activity tracking for event correlation
- Payload Log - payloads used + file hash for anything uploaded

### Notetaking Tools

Local vs cloud matters once handling client data - check company policy before choosing.

`Obsidian` local storage, Markdown export | `Outline` cloud (also self-hosted), Markdown export  
Other options: CherryTree, Notion, GitBook, Notepad++, OneNote, Cryptpad, Standard Notes, VS Code, Sublime Text, Evernote.

### Logging

Log all scanning/attack attempts and keep raw tool output as fallback evidence.

#### Exploitation Attempts

Tmux logging saves everything typed in a pane to a log file.

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
touch .tmux.conf
tmux source ~/.tmux.conf
```

.tmux.conf contents:

```text
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'
set -g @plugin 'tmux-plugins/tmux-logging'
run '~/.tmux/plugins/tpm/tpm'
set -g history-limit 50000
```

Low history-limit loses data on retroactive logging. Keep it high.

`prefix+Shift+I` install plugins | `prefix+Shift+P` start/stop logging | `prefix+Alt+Shift+P` retroactive log (saves scrollback, limited by history-limit) | `prefix+Alt+P` screen capture current pane to file | `prefix+Shift+%` split vertical | `prefix+Shift+"` split horizontal | `prefix+O` switch pane | `prefix+Alt+C` clear pane history

Useful plugins: tmux-sessionist, tmux-pain-control, tmux-resurrect (restores sessions/panes/running programs after restart).

#### Artifacts Left Behind

Track payload used, host, file path on target, file hash, and cleanup status, even for deleted web shells/payloads.

#### Account Creation/System Modifications

Get written client approval before creating accounts or changing settings. Track:

- Host IP/hostname where change was made
- Timestamp of change
- Description of change
- Location on host
- Application/service affected
- Account name created (and password if required to surrender)

## Evidence

Client pays for the report; evidence must let technical teams validate and reproduce issues.

### What to Capture

Tmux logs can be poorly formatted evidence. Capture terminal output separately for significant steps; screenshot everything else.

### Storage

```bash
mkdir -p ACME-IPT/{Admin,Deliverables,Evidence/{Findings,Scans/{Vuln,Service,Web,'AD Enumeration'},Notes,OSINT,Wireless,'Logging output','Misc Files'},Retest}
```

Findings subfolder per finding (e.g. `H1 - Kerberoasting.md`), Notes numbered sequentially (1. Administrative Information ... 12. Findings).

## Formatting and Redaction

Redact credentials and PII in screenshots. Add annotations/borders/cropping (not in MS Word itself), and include the browser address bar to show the connected host.

### Screenshots

Prefer terminal text over screenshots: easier to redact/highlight, neater, smaller file. OK to shorten output with `<SNIP>` but never alter real output or add content not in the original. Strip formatting before pasting into Word or non-UTF-8 characters (smart quotes) can break commands on reproduction.

Avoid pixelation/blur redaction (reversible with tools like Unredacter). Use solid black bars edited directly into the image, not a Word shape. Never use CSS/HTML color tricks to hide text on a published page.

### Terminal

Redact credentials and hashes. For hashes, strip the middle, keep first/last 3-4 chars. Use `<REDACTED>` placeholder for cleartext secrets. Color-code the command vs. the output of interest.

## What Not to Archive

Do no harm: don't change passwords without permission, don't make hard-to-reverse config changes, don't extract PII/legally discoverable data (GDPR exposure). Screenshot a sensitive file share's directory listing rather than opening individual files.

## Components of a Report

Report should be free of clutter; everything included should have a purpose.

### Prioritizing Our Efforts

Consolidate low-impact/informational findings (e.g. many SSL/TLS variants) into categories instead of validating each individually. Lean on senior teammates to quickly rule out false positives.

### Writing an Attack Chain

Shows how multiple findings combine to escalate risk (e.g. a medium finding becomes high when chained). Reused as evidence for individual findings too.

Sample attack path (LLMNR/NBT-NS capture to domain compromise):

- Capture NTLMv2 hash via Responder (LLMNR/NBT-NS spoofing)
- Crack hash offline with Hashcat -> foothold as standard domain user
- Enumerate SPNs, run BloodHound -> find SPN account with local admin on a target host (Kerberoasting candidate)
- Targeted Kerberoasting against that account, crack TGS offline
- Access target host, dump LSA secrets -> cleartext creds for an autologon account
- That account has local admin on other member servers; RDP in, find a logged-in privileged user
- That user has DCSync rights (via group membership)
- Steal their TGT with Rubeus, pass-the-ticket
- DCSync via Mimikatz -> Administrator NTLM hash -> domain compromise
- Dump NTDS hashes for offline password analysis

#### Responder

Captures NTLMv2 hash by spoofing NBT-NS/LLMNR traffic.

```bash
sudo responder -I eth0 -wrfv
```

#### Hashcat

```bash
hashcat -m 5600 <HASH_FILE> rockyou.txt # crack Responder-captured NTLMv2 hash
hashcat -m 13100 <HASH_FILE> rockyou.txt # crack Kerberoast TGS hash
```

#### GetUserSPNs (Kerberoasting)

Any domain user can request a TGS for any SPN account, crackable offline.

```bash
GetUserSPNs.py <TARGET_DOMAIN>/<USERNAME> -dc-ip <DC_IP> # enumerate SPN accounts
GetUserSPNs.py <TARGET_DOMAIN>/<USERNAME> -dc-ip <DC_IP> -request-user <USERNAME_2> # targeted kerberoast, dump TGS
```

#### BloodHound

Collects AD objects/ACLs/sessions to map attack paths.

```bash
sudo bloodhound-python -u '<USERNAME>' -p '<PASSWORD>' -d <TARGET_DOMAIN> -ns <DC_IP> -c All
```

#### CrackMapExec

```bash
crackmapexec smb <TARGET_IP> -u <USERNAME> -p <PASSWORD> --lsa # dump LSA secrets (cleartext creds, autologon accounts)
crackmapexec smb <DC_IP> -u administrator -H <HASH> # pass-the-hash authentication
```

#### Logged In Users

```cmd
query user
```

#### Rubeus

```powershell
.\Rubeus.exe triage # list Kerberos tickets for all users
.\Rubeus.exe dump /luid:<LUID> /service:krbtgt # dump TGT for a ticket
.\Rubeus.exe ptt /ticket:<TICKET> # pass-the-ticket
```

Verify with `klist` (lists cached Kerberos tickets).

#### Mimikatz (DCSync)

Requires DCSync rights (e.g. GetChanges/GetChangesAll). Retrieves NTLM hash for any domain user.

```text
lsadump::dcsync /user:<TARGET_DOMAIN>\<USERNAME>
```

#### SecretsDump

Dumps NTDS hashes for offline cracking/password analysis.

```bash
secretsdump.py <TARGET_DOMAIN>/<USERNAME>@<DC_IP> -hashes <LM_HASH>:<NT_HASH> -just-dc-ntlm
```

### Writing a Strong Executive Summary

Audience is non-technical (budget holder). Assume no prior pentest knowledge and low tolerance for jargon.

#### Do

- Use specific numbers, not "several/multiple/few"
- Keep it to ~1.5-2 pages
- Describe what was accessed in relatable terms, not technical labels (e.g. "accessed HR documents and banking systems" not "Domain Admin")
- Describe the broken process, not just a patch list
- Optionally give a low/moderate/significant effort estimate per fix

#### Do Not

- Name or recommend specific vendors (describe categories: EDR, log aggregation)
- Use acronyms (IP/VPN are borderline acceptable)
- Spend more space on low-impact issues than high-impact ones
- Use obscure vocabulary
- Reference a more technical section of the report

#### Vocabulary Changes

`VPN/SSH` protocol for secure remote administration | `SSL/TLS` tech for secure web browsing | `Hash` algorithm output used to validate file integrity | `Password Spraying` single easy-guessable password tried across many accounts | `Password Cracking` offline reversal of a password's cryptographic form to plaintext | `Buffer overflow/deserialization` attack resulting in remote command execution | `OSINT` gathering public company/employee data without touching the external network | `SQL injection/XSS` unsanitized input manipulating application logic

### Summary of Recommendations

List short/medium/long-term recommendations tied back to specific findings; don't include ones not backed by a finding later in the report.

### Appendices

#### Static Appendices

- Scope - URLs/ranges/facilities tested (often needed by client's auditors)
- Methodology - repeatable process followed for thoroughness/consistency
- Severity Ratings - criteria if not mapped to CVSS directly
- Biographies - tester qualifications (required for PCI-scoped assessments)

#### Dynamic Appendices

- Exploitation Attempts and Payloads - artifacts left behind, cleanup needed
- Compromised Credentials - list unless entire domain compromised
- Configuration Changes - itemize anything changed so client can revert
- Additional Affected Scope - full host list when too long for the finding itself
- Information Gathering - whois, domain info, subdomains, emails, breach data, SSL/TLS analysis, external ports/services (external assessments)
- Domain Password Analysis - crack NTDS dump with Hashcat + multiple wordlists/rules; summarize with a tool such as DPAT (hashes obtained/cracked, privileged account cracks, top passwords, cracks by length)

### Report Type Differences

- Internal / External-with-compromise - includes Attack Chain
- External-only (no compromise) - focuses on info gathering/OSINT/external services; skips compromised creds, config changes, domain password analysis appendices
- WASA - focuses on Exec Summary + Findings, emphasizes OWASP Top 10
- Physical/red team/social engineering - written in narrative format

## How to Write Up a Finding

Gives client guidance to reproduce and remediate. Tweak stock findings to fit the client's actual environment.

### Breakdown of a Finding

Required: Description + affected platform(s), Impact if unresolved, Affected systems/networks/apps, Recommendation, Reference links, Reproduction steps + evidence.  
Optional: CVE, OWASP/MITRE IDs, CVSS score, ease of exploitation/probability of attack.

### Showing Finding Reproduction Steps Adequately

- One step per figure, not multiple steps combined
- For setups requiring config (e.g. Metasploit), show full config in one figure, exploit run in a second
- Narrative goes between figures, not crammed into captions
- Mention alternative validation tools with a reference link; don't repeat the exploit with each tool
- Prove evidence is defensible: show the address bar/URL or `ifconfig`/`ipconfig` output to prove it's the client's host, not a stock image
- Disable browser bookmarks bar/extensions before screenshotting

### Effective Remediation Recommendations

Be specific: name exact registry hives/values or config steps to change, not just "harden against X". Note caution/testing needed for risky changes (e.g. registry edits).  
Give non-vendor-specific or free/alternative remediation paths alongside any commercial tool option, since the client may lack budget.

### Selecting Quality References

- Prefer vendor-agnostic sources
- Thorough, non-paywalled walkthrough with mitigations
- Concise, gets to the point
- Clean site, no excessive ads
- Consider writing your own source material/blog

### Poorly Written Finding

Common issues to avoid: sloppy reference link formatting, missing CVSS score, vague description that doesn't explain root cause, vague/generic impact statement, unclear or non-actionable remediation.

## Reporting Tips and Tricks

Build the report from day one (templated fields filled during idle scan time, attack chain/findings written as discovered) to avoid a rushed, QA-heavy draft.

### Templates

Keep a blank template per assessment type. Never reuse a filled-out prior client report (risk of leftover client data/names).

### MS Word Tips & Tricks

Use Word for Windows, not Mac (no VBA editor, PDF export trims margins and breaks ToC hyperlinks).

`Font/Table styles` global formatting updates from one edit | `Captions` auto-renumber figures/tables | `Page numbers` reference specific sections with client | `ToC` + `List of Figures/Tables` auto-generated from captions | `Bookmarks` hyperlink targets, macro-removable sections | `Custom Dictionary` autocorrect repeated typos (per-user, not template-wide) | `Language Settings` disable spellcheck on code/terminal-styled text

`F4` repeat last action | `Ctrl+A` then `F9` update all fields (ToC/figures) | `Ctrl+S` save | `Ctrl+Alt+S` split window | `Shift+F5` jump to last edit location

### Automation

Macros (saved as `.dotm`, Windows only) can prompt for and insert placeholder data (client name, dates, scope), remove whole sections via bookmarks for a given assessment type, and automate recurring QA fixes.

### Reporting Tools/Findings Database

Free: Ghostwriter, Dradis, Security Risk Advisors VECTR, WriteHat  
Paid: AttackForge, PlexTrac, Rootshell Prism

### Misc Tips/Tricks

- Tell a story: why does each finding matter/what was the impact
- Write as you go, don't leave reporting to the end
- Stay organized, keep chronological order
- Show enough evidence to reproduce, not excessive screenshots/output
- Label what's shown in each screenshot (arrows/boxes, caption explanation)
- Redact sensitive data and unprofessional tool output (e.g. CrackMapExec's `Pwn3d!` string is configurable)
- Exception to "never alter output": fine to sanitize crude/offensive candidate passwords revealed by Hashcat
- Check grammar/spelling/formatting; third-party tools (Grammarly/LanguageTool) may send data to the cloud - needs approval first
- Terminal screenshots: solid background (not transparent), light background with dark text if client prints
- Keep hostname/username professional in evidence
- At least 1 (ideally 2) QA reviewers; sleep on it and re-review if solo
- Establish and follow a team style guide
- Autosave and back up notes off the single testing VM
- Script/automate repeatable setup tasks

### Client Communication

Start notification should include: tester name, scope/type of engagement, source IP for testing, testing dates, primary/secondary contacts.  
Send an end-of-day stop notification; can include a high-level findings summary so the report doesn't blindside the client.  
Notify the client immediately for: new scope found (ask before testing it), critical findings like SQLi/RCE (stop and notify), a host going down, or achieving DA/EA.

### Presenting Your Report - The Final Product

#### QA Process

At least 1 round of QA by someone other than the author (2 preferred: technical accuracy + styling). Reviewer should only fix minor issues directly; author handles missing evidence/findings or unclear exec summary. Track Changes on. Issue a Draft first, then Final after client review/feedback.

#### Report Review Meeting

Give the client about a week to review, then hold a call to walk through findings and questions. After acceptance, change DRAFT to FINAL and archive testing data per retention policy until retest.