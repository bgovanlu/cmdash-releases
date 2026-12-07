---
title: "When a system recovers slower than the process needs it: checking RTO against downtime"
date: "2026-12-07"
description: "A business process can only be back as fast as the slowest system it depends on. What NIST SP 800-34 says about maximum tolerable downtime and recovery time objectives, a simple way to check the numbers, and how CMDash's Continuity section flags a system that recovers too late."
author: "CMDash Team"
tags: [continuity, compliance]
sources:
  - docs/user/continuity.md
  - /changelog
  - /docs/continuity
---

Most continuity plans hold two sets of numbers that nobody compares. The business says how long a process can be down.
IT says how long each system takes to come back. If the second number is bigger than the first, the plan fails on
paper before anything breaks.

This post covers what NIST's contingency planning guide says about those numbers, a short way to check them, and how
the Continuity section in CMDash points out a mismatch. It is a summary, not audit advice. The NIST text is the
authority.

## The terms, from the source

The reference most small teams can read for free is
[NIST SP 800-34 Rev. 1, Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final).
We opened its publication page and the [PDF](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf)
on 7 December 2026. The page lists it as final, dated May 2010 and updated 11 November 2010, with no withdrawal notice.
It is written for federal systems, but its business impact analysis (BIA) method is plain and widely reused.

Section 3.2.1, "Determine Business Processes and Recovery Criticality", defines three numbers:

- **Maximum Tolerable Downtime (MTD):** "the total amount of time the system owner/authorizing official is willing to
  accept for a mission/business process outage or disruption and includes all impact considerations."
- **Recovery Time Objective (RTO):** "the maximum amount of time that a system resource can remain unavailable before
  there is an unacceptable impact on other system resources, supported mission/business processes, and the MTD."
- **Recovery Point Objective (RPO):** the point in time to which data can be recovered from the most recent backup.
  The guide says "Unlike RTO, RPO is not considered as part of MTD."

Then the key sentence: "Because the RTO must ensure that the MTD is not exceeded, the RTO must normally be shorter than
the MTD." The guide adds that reprocessing time after a restore must be added to the RTO to stay within the MTD. And
when the RTO cannot be met and the MTD is inflexible, it says "a Plan of Action and Milestone should be initiated to
document the situation and plan for its mitigation."

Section 3.2 also says the BIA is how you "characterize the system components, supported mission/business processes,
and interdependencies." That word matters. A process does not depend on one system. It depends on several, and on
suppliers and people too.

## Where this shows up in NIST CSF 2.0

If you work to the [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29) (CSWP 29, dated
26 February 2024, read on 7 December 2026), three outcomes point at the same work:

- **GV.OC-05:** "Outcomes, capabilities, and services that the organization depends on are understood and communicated."
- **ID.AM-05:** "Assets are prioritized based on classification, criticality, resources, and impact on the mission."
- **RC.RP-02:** "Recovery actions are selected, scoped, prioritized, and performed."

CSF does not set numbers for you. It asks you to know your dependencies and to recover in a sensible order. A list of
processes with downtime limits, mapped to the systems they need, is good evidence for all three.

## A simple check you can run this week

You can do this in a spreadsheet before you touch any tool.

1. **List your critical processes.** Payroll, order intake, customer support, invoicing. Keep it short.
2. **Ask each process owner one question:** how many hours can this stop before the harm is unacceptable? That is the
   process's downtime limit. Write it down with their name and the date.
3. **Set a target recovery time for the process,** shorter than that limit, with room for catch-up work, as the NIST
   guide describes.
4. **List the systems each process needs.** Include the obvious one and the quiet ones: identity provider, DNS, the
   file share, the payment gateway.
5. **Write each system's realistic recovery time.** Use your last restore test, not the vendor's brochure. If you
   have never tested it, say so.
6. **Compare.** Any system that takes longer to recover than the process's target is a gap.

For each gap there are three honest answers. Make the system recover faster (a standby, a better backup, a contract
with a shorter service level). Agree with the business that the process can wait longer, and record who agreed. Or
log it as a known gap with a plan and a date, which is what the NIST guide means by a plan of action.

## How CMDash flags a system that recovers too late

The Continuity section in CMDash keeps the business impact analysis, the continuity and disaster recovery plans,
recovery objectives and recovery dependencies. CMDash 12.4.0, released on 1 December 2026, added a check that compares
them. The release notes are on the [changelog](/changelog), and the
[Continuity & recovery user guide](/docs/continuity) describes the rules. In short:

- **A process has an RTO in hours.** You set it on the business impact analysis, next to its Maximum Tolerable Period
  of Disruption (MTPD), CMDash's name for the downtime limit. If a process's RTO is longer than its MTPD, the analysis
  marks it "beyond MTPD".
- **An asset has a declared recovery time in minutes.** You set it in the asset register.
- **A dependency links the two.** On **Dependencies**, you list what each process needs back: systems, suppliers and
  upstream processes. A system dependency can link an asset from your register.
- **The check compares them.** When a linked asset's declared recovery time is longer than the process's RTO, the row
  says, for example, "Needs it in 4 h; recovers in 24 h". The business impact analysis shows "1 dependency recovers too
  late" on that process, and the Continuity hub shows the total on its Recovery dependencies card.

The check has limits worth knowing. It compares only system dependencies that are linked to an asset. If the process
has no RTO, or the asset has no declared recovery time, nothing is shown. Supplier dependencies are listed and ranked,
but they are not compared against a recovery time. The changelog lists the check as included in every plan.

## What stays yours

A flag is only as good as the numbers behind it. The downtime limit is a business decision, so it needs a named owner.
The declared recovery time should come from a restore you actually ran, and the user guide's recovery objectives page
is where a tested result can sit next to the target. When a gap appears, someone still has to choose between spending
money, accepting more downtime, or living with a planned fix.

## A short checklist

1. Get a downtime limit, in hours, from the owner of each critical process.
2. Set each process's RTO below that limit, with time for catch-up work.
3. Link every system a process needs to its asset record, and give each asset a declared recovery time from a test.
4. Review every "recovers too late" flag and record the decision: fix, accept, or plan.
5. Repeat after any major change to a system or a supplier.
