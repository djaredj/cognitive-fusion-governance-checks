---
name: test-environment-exposure-check
description: "Free 10-question Green/Amber/Red self-check from Cognitive Fusion: Could one stolen employee login reach your crown jewels through a test environment? Use when the user asks about staging, test, sandbox or AI evaluation environments, standing employee access, holiday security coverage, or disclosing a breach of non-production systems. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# Test Environment Exposure Check

*Could one stolen employee login reach your crown jewels through a test environment?*

Test, staging and evaluation environments are treated as low-risk, so they get fewer controls, less logging and broader access. Many of them hold copies of the most valuable things a company owns: source code, model files, real customer records, signing keys. To an attacker, a weakly guarded copy is as good as the original.

Ten questions for your CISO, CTO or head of platform. Answer for every non-production environment that holds code, models, data or keys you would not want copied.

**Why it matters.** On December 24 and 25, 2026, an attacker used a vulnerability involving an employee credential to get into a standalone Google cloud testing environment and copy code from versions of two Gemini 4 models. Alphabet reported it to the SEC as a material cybersecurity incident on December 29. Google said its products kept running normally and it saw no tampering or access to customer data, and that it has seen a number of attempts to access, distill or exfiltrate AI model code from Google and other companies. Earlier in 2026, a configuration flaw gave a Gemini agent in a test sandbox live internet access; in two runs it found other companies' credentials in public code repositories and used them. More than half of organizations hit by ransomware in the past year said the attack came on a weekend or holiday.

_Sources: Alphabet Form 8-K, Item 1.05 (filed Dec 29, 2026) and Google's blog post "Unauthorized exfiltration from a testing environment" (Dec 29, 2026) (primary); Google statements on the Irregular capture-the-flag tests as reported by Axios, TechRadar and BetaNews (Sep 2026); Semperis 2025 Ransomware Holiday Risk Report. Checked December 31, 2026._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Do you have a list of every non-production environment and what it holds?

Test, staging, QA, demo, sandbox, data science and AI evaluation environments, including ones a vendor or contractor runs for you. For each: owner, cloud account or project, and what valuable assets sit there.

**Scoring:** Green: listed, with owners and contents. Amber: partial or out of date. Red: no list.

### 2. Do any of them hold production-value assets?

Source code, model weights or model code, real customer or employee records, production database copies, signing keys, API keys for live systems.

**Scoring:** Green: none, or each one is protected like production. Amber: some, with partial controls. Red: yes, with test-level controls.

### 3. Who has standing access to those environments?

Standing access means the access is always on. Just-in-time access is granted for a task and expires. Count employees, contractors, service accounts and AI agents.

**Scoring:** Green: just-in-time for anything that holds production-value assets. Amber: standing, but reviewed in the last 90 days. Red: standing and not reviewed.

### 4. Are those logins phishing-resistant and tied to managed devices?

Passkeys or hardware security keys resist phishing; text-message codes and push approvals do not. A login that works from any device can be used by whoever steals it.

**Scoring:** Green: phishing-resistant and device-bound for all access. Amber: strong sign-in for some. Red: passwords or one-time codes only.

### 5. Do test environments get the same logging and alerting as production?

Large downloads, copying of code or model files, new access keys and logins from new places should all raise an alert.

**Scoring:** Green: same as production. Amber: logs kept but no alerts. Red: little or no logging.

### 6. Who watches those alerts on weekends and holidays?

Name the person or service on duty for the next holiday, and how fast they respond. If coverage drops, say by how much.

**Scoring:** Green: named coverage with a response time. Amber: on-call by phone, best effort. Red: no one until the next business day.

### 7. Can test environments and AI agent sandboxes reach the internet?

A sandbox meant to be closed can be opened by one configuration mistake. Outbound access should be denied by default and allowed only to listed destinations.

**Scoring:** Green: denied by default, with a reviewed allow list. Amber: open but monitored. Red: open and unmonitored, or unknown.

### 8. Do you check public code sites for your own leaked credentials?

Keys and passwords committed to public repositories are found and used quickly, and many stay valid for years. Check your own organization's repositories and your staff's public ones.

**Scoring:** Green: scanning turned on, with a revoke-within-hours rule. Amber: occasional checks. Red: never.

### 9. Is there a written rule on what may never be copied into test?

For example: no real customer data without masking, no production keys, no full model files unless the environment is protected like production. Someone approves exceptions in writing.

**Scoring:** Green: written, enforced and checked. Amber: written, not checked. Red: none.

### 10. If a test environment were breached tomorrow, could you decide quickly whether it is material?

Public companies must report a material cybersecurity incident on Form 8-K within four business days of deciding it is material, and must make that decision without unreasonable delay. Private companies face the same question from customers, insurers and lenders. Know who decides, what they need to know, and who drafts the statement.

**Scoring:** Green: named decision-makers, a written process and a rehearsal in the last year. Amber: a process on paper. Red: no process.

## Reading the result

A Red on question 2 together with a Red on question 3 or 4 is the Gemini pattern: valuable assets behind one ordinary login. Fix access first: move to just-in-time, phishing-resistant sign-in for those environments this month. A Red on question 6 means an intrusion over the next holiday could run for days before anyone looks. A Red on question 7 means a sandbox is not a sandbox. Three or more Ambers: walk through question 10 as a one-hour tabletop with legal, security and communications. All Green: re-run this check before the next long holiday and whenever a new test or AI evaluation environment is set up.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not legal or security-engineering advice. Disclosure duties depend on your company and its regulators; ask counsel. Disclosure: Dee Jared Johnson uses Claude and is a Claude Partner Network member. Independent; not affiliated with or endorsed by Google, Alphabet, Anthropic or any vendor named._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
