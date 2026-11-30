---
title: "CMMC change control: what NIST SP 800-171 3.4.3 and 3.4.4 ask you to show"
date: "2026-11-30"
description: "Two configuration management requirements in CMMC Level 2 are about changes: track, review, approve or disapprove, and log them, and analyze their security impact first. What the NIST text says, what a record of one change should hold, and where CMDash's Changes register fits."
author: "CMDash Team"
tags: [cmmc, compliance]
requiresCapability: grc-change-register
sources:
  - /frameworks/cmmc-l2
  - /blog/cmmc-level-2-in-plain-terms
  - /changelog
  - /pricing
---

Most small defense contractors change their systems every week. A firewall rule opens for a vendor. A server gets a
new OS version. Someone turns on a cloud feature. CMMC Level 2 has two requirements about exactly that, and they are
easy to do in practice and hard to prove later if nobody wrote anything down.

This post covers what the requirement text says, what a record of one change should hold, and how the new Changes
register in CMDash keeps those records. It is a summary, not legal or assessment advice. The NIST text is the authority.

## Which text applies

CMMC Level 2 is built on NIST SP 800-171 Revision 2. We checked the CMMC rule in the eCFR on 30 November 2026: the
definition of "CMMC Security Requirements" in [32 CFR 170.4](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170/subpart-A/section-170.4)
reads "the 110 Level 2 requirements from NIST SP 800-171 R2 (incorporated by reference, see § 170.2)".

The [NIST publication page for Rev. 2](https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final), read the same day, says
Rev. 2 was withdrawn on 14 May 2024 and superseded by Rev. 3. That is NIST's status for the document. For CMMC, the
rule text names R2, so the requirement numbers below are the Rev. 2 numbers. If you also work to Rev. 3 for another
customer, map the two yourself rather than assuming the wording is the same.

## What 3.4.3 and 3.4.4 say

Both are in the Configuration Management family. We quote them from the
[Rev. 2 PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf), read on 30 November 2026.

**3.4.3:** "Track, review, approve or disapprove, and log changes to organizational systems."

**3.4.4:** "Analyze the security impact of changes prior to implementation."

The discussion text under 3.4.3 is more specific than the one-line requirement. It calls this "configuration change
control" and says it covers "the systematic proposal, justification, implementation, testing, review, and disposition
of changes". It lists what counts as a change: baseline configurations, configuration settings for products such as
operating systems, applications, firewalls, routers and mobile devices, "unscheduled and unauthorized changes, and
changes to remediate vulnerabilities". It mentions Configuration Control Boards or Change Advisory Boards as the usual
way to review and approve. And it says audit logs of changes "include activities before and after changes are made".

The discussion under 3.4.4 says the people doing a security impact analysis need the skills to understand the change
and its security effect. It says the analysis may include reviewing the security plan and design documentation to see
"how specific changes might affect the controls", and may include a risk assessment to decide whether more controls
are needed.

Three things stand out for a small team:

1. **Patches count.** Changes made to fix vulnerabilities are named in the text. Your patch cycle is change control.
2. **Unauthorized changes count.** The process has to catch a change nobody approved, and record what you did about it.
3. **The analysis comes first.** 3.4.4 says "prior to implementation". A note written after the change went live is a
   log entry, not an impact analysis.

## What a record of one change should hold

You do not need a board of ten people. A two-person company can meet the intent with a short, consistent record. Read
against the text above, each change should show:

- **What is changing and why.** A title and a description a stranger could follow.
- **Its type.** Many teams use three: standard (pre-approved and routine), normal (reviewed each time) and emergency
  (made first, reviewed right after).
- **The security impact.** Which controls it touches, a risk rating, and a sentence on what could go wrong.
- **The decision.** Approved or rejected, by whom, when, and any notes.
- **What happened.** When it was implemented, or that it was cancelled.
- **The evidence.** A screenshot, a ticket, a config diff, a test result.

An assessor sampling your changes will look for that chain: proposed, analyzed, decided, done.

## How the CMDash Changes register keeps that record

CMDash 12.3.0, released on 28 November 2026, added a **Changes** page. It is a register of changes to your systems.
The release notes are on the [changelog](/changelog). What it does today:

- **Each change has a type and a risk rating.** Types are Standard, Normal and Emergency. Risk is Low, Moderate, High or
  Very high. You can set a planned date and the person who requested it.
- **It cites the controls and evidence it touches.** You link controls from your framework, such as the CMMC Level 2
  practices on [/frameworks/cmmc-l2](/frameworks/cmmc-l2), and evidence from your evidence library. A control's page
  then lists the changes that touch it, which is useful when an assessor asks about one practice.
- **It goes through a decision.** A change moves from Draft to In review. If you have set up a change workflow in
  Approvals, it is decided there. If not, an Owner or Admin approves or rejects it directly, with notes. A rejected
  change goes back to Draft when you edit it, and its old decision is cleared.
- **It is marked implemented or cancelled.** Only an approved change can be marked implemented. Only a draft or a
  rejected change can be edited in full. At any other stage, only its linked controls and evidence can change.
- **It exports to CSV**, which helps with a sample request.
- **Each step is in the audit log.** Creating, editing, submitting, deciding, implementing, cancelling and deleting a
  change each write an audit log entry with the person who did it.
- **ServiceNow change requests come in on every sync.** If you run change control in ServiceNow, connect it on the
  Integrations page. Its change requests appear in the register and stay in step with ServiceNow. You can still link
  controls and evidence to them in CMDash.

The page header counts total changes, open changes, changes waiting for approval and emergency changes. The emergency
count is worth a look each month. A high number usually means the normal process is too slow, or is being skipped.

The Changes register is included in Essentials, Command and Enterprise. The [pricing page](/pricing) lists what each
plan includes.

## What stays yours

A register holds the record. It does not decide whether a change is safe. The impact analysis in 3.4.4 is a judgment
by someone who knows the system. The same goes for catching unauthorized changes: CMDash records what you or ServiceNow
put in the register. Finding a change nobody logged takes monitoring of the systems themselves.

If you are preparing a Level 2 self-assessment, our post on [CMMC Level 2 in plain terms](/blog/cmmc-level-2-in-plain-terms)
covers how the score and the POA&M window work.

## A short checklist for this month

1. Write down your three change types and who can approve each one.
2. Decide what "security impact" means for you in one paragraph, and use it every time.
3. Pick the last five changes you made. Can you show the decision and the evidence for each? If not, record them now
   and note that they were recorded after the fact.
4. Treat this month's patches as changes, with a record each, and give every emergency change a review after the fact.
