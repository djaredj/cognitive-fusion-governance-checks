---
name: traiga-evidence-check
description: "Free 8-question Green/Amber/Red self-check from Cognitive Fusion: If a Texas complaint lands, could you answer the Attorney General in 60 days? Use when the user asks about the Texas Responsible AI Governance Act (TRAIGA), its safe harbor, or evidence of NIST AI RMF alignment for Texas AI rules. Runs the check with the user and writes a short findings report."
license: "CC BY-NC-ND 4.0 (see LICENSE in the repository)"
---

# The TRAIGA Evidence Check

*If a Texas complaint lands, could you answer the Attorney General in 60 days?*

TRAIGA applies to companies that develop or deploy AI systems in Texas or offer them to Texans. Since September 1, 2026, any Texan can file a complaint online, and the Attorney General can follow up with a demand for information about your AI systems. The Act gives a 60-day cure period and affirmative defenses, but defenses run on evidence you already have.

Eight questions for your general counsel, privacy lead or AI governance owner.

**Why it matters.** The Texas Attorney General activated TRAIGA's complaint portal on September 1, 2026, and the Act names substantial compliance with the NIST AI Risk Management Framework among its affirmative defenses.

_Sources: Cloud Security Alliance research note (Sep 13, 2026); Davis Polk client update (2025)._

## How to run this check

1. Tell the user what the check covers and that it takes about 15 minutes.
2. Ask the questions below one at a time. For each, read the guidance, ask the user to answer, and score it Green, Amber or Red using the scoring line. Where you have tools that can look the answer up for the user, offer to; never change anything in their systems.
3. If the user is unsure, score it Amber and note what they would need to find out.
4. When all questions are answered, write the report described under **Report**.

## Questions

### 1. Do you have an inventory of AI systems used by or offered to people in Texas?

Customer-facing features, hiring and HR tools, marketing and decision tools.

**Scoring:** Green: complete. Amber: partial. Red: none.

### 2. Has each system been screened against TRAIGA's prohibited purposes?

The Act's prohibitions turn on intent, for example developing or deploying AI to manipulate people toward self-harm or crime, or to unlawfully discriminate. A short written screen per system helps show intent.

**Scoring:** Green: screened and recorded. Amber: informal. Red: not screened.

### 3. Could you describe each system's purpose, data, performance and monitoring at a high level within days?

This is the kind of information the Attorney General can request.

**Scoring:** Green: on file. Amber: could assemble. Red: no.

### 4. Can you show alignment with the NIST AI RMF or a similar framework?

Evidence by function: Govern, Map, Measure, Manage. Policies alone are weaker than records of what you did.

**Scoring:** Green: mapped with evidence. Amber: policies only. Red: not started.

### 5. Do you test or red-team your AI systems and keep the records?

Discovering a problem through testing is one of the Act's defenses, if you can show it.

**Scoring:** Green: regular, recorded. Amber: occasional. Red: none.

### 6. Who receives a notice or demand from the Attorney General?

The registered agent, legal and the AI owner should know the route.

**Scoring:** Green: route set. Amber: legal only. Red: unclear.

### 7. Is there a 60-day cure playbook?

Who investigates, who decides the fix, who writes the statement to the Attorney General.

**Scoring:** Green: written. Amber: informal. Red: none.

### 8. Do your AI vendors give you what you'd need to answer?

Model descriptions, performance data, monitoring. Check contracts and ask.

**Scoring:** Green: yes. Amber: some. Red: no.

## Reading the result

A Red on question 1 or 3 means a demand would start with discovery inside your own company. Build the inventory and the system summaries first. A Red on 4 or 5 means you may have no evidence for the defenses the Act offers. Three or more Ambers: build the evidence file this quarter.

## Report

Give the user:
- a table of the questions with their Green / Amber / Red score and a one-line note each;
- the overall reading from the section above;
- up to three things to do first, starting with any Red.

## More

More free checks: https://cognitivefusion.systems/kits/ · Questions: djj@cognitivefusion.systems

---

_General information, not legal advice. Read the statute with Texas counsel; whether a defense applies depends on your facts. Independent; not affiliated with or endorsed by the Texas Attorney General, NIST or any law firm cited._

_Cognitive Fusion™ · CognitiveFusion Systems LC_
