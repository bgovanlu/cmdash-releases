---
title: "Test the incident response plan before an incident does: a tabletop exercise you can run in 90 minutes"
date: "2026-12-28"
description: "NIST SP 800-61 Rev. 3, NIST SP 800-171 Rev. 3 and NIST CSF 2.0 all expect you to test your incident response plan and learn from it. What they say, how to run a 90-minute tabletop with a small team, and what evidence to keep afterwards."
author: "CMDash Team"
tags: [compliance, incident-response, program]
sources:
  - docs/user/feature-guides/incidents-and-exercises.md
  - /blog/rto-mtd-when-a-system-recovers-too-late
  - /blog/six-questions-a-board-asks
---

Most small teams have an incident response plan. Fewer have ever walked through it with the people named in it. The
first real test then happens during a real incident, when the phone numbers are out of date and nobody is sure who can
decide to take a system offline.

A tabletop exercise fixes that cheaply. A facilitator reads out a scenario, the team talks through what they would do,
and a scribe writes down every gap. Nothing gets switched off. This post covers what three NIST documents say about
testing the plan, a 90-minute format that works for a team of five or six, and the record you should keep. It is a
summary, not legal or audit advice. The texts linked below are the authority.

## What the guidance says

### NIST SP 800-61 Rev. 3

[NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), "Incident Response Recommendations and
Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile", was published in April 2025 and
supersedes Rev. 2 from 2012. We read the publication page and the
[PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf) on 28 December 2026.

Rev. 3 drops the old circular life cycle as the main model. It maps incident response onto the six CSF 2.0 Functions
instead. The document says that when Rev. 2 was written, "incidents were relatively rare" and response was usually completed
"within a day or two". Today, it says, recovering "often takes weeks or months", and incident response "should be
integrated across organizational operations".

For testing, Rev. 3 rates CSF subcategory ID.IM-02 as High priority for incident response. Its note says that
"Incident response exercises and tests may provide helpful information for program evaluation and prepare staff and
involved third parties" for future incidents. It points to NIST SP 800-84 for "simulations, tabletop discussions, and
other forms of exercises". Section 2 adds that procedures "can be tested or exercised periodically to verify their
accuracy and can be used to help train new personnel."

### NIST CSF 2.0

The [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29) (CSWP 29, dated 26 February 2024, read on
28 December 2026) has three outcomes that a tabletop serves directly:

- **ID.IM-02:** "Improvements are identified from security tests and exercises, including those done in coordination
  with suppliers and relevant third parties"
- **ID.IM-04:** "Incident response plans and other cybersecurity plans that affect operations are established,
  communicated, maintained, and improved"
- **RS.MA-01:** "The incident response plan is executed in coordination with relevant third parties once an incident
  is declared"

Note how often third parties come up. If your managed service provider, cloud host or cyber insurer would be on the
phone during a real incident, they belong in at least one exercise.

### NIST SP 800-171 Rev. 3

If you hold Controlled Unclassified Information, the reference is
[NIST SP 800-171 Rev. 3](https://csrc.nist.gov/pubs/sp/800/171/r3/final). We read the
[HTML version](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html) on
28 December 2026.

Requirement 03.06.03, "Incident Response Testing", reads: "Test the effectiveness of the incident response capability
[Assignment: organization-defined frequency]." You pick the frequency, then you are held to it. Write it in the plan.

Requirement 03.06.05, "Incident Response Plan", asks for a plan that, among other things, "Defines reportable
incidents" and "Designates responsibilities to organizational entities, personnel, or roles". It also asks you to
"Update the incident response plan to address system and organizational changes or problems encountered". A tabletop
is a good way to find those problems before an incident does.

## Where to get a scenario

You do not have to write one from scratch. CISA publishes
[Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages) (CTEPs),
which CISA describes as "a comprehensive set of resources designed to assist stakeholders in conducting their own
exercises". When we read the page on 28 December 2026, it said there are over 100 packages across cybersecurity,
physical security and cyber-physical scenarios. Each includes template objectives, scenarios and discussion questions,
role guidance for planners, facilitators and participants, a feedback form and an After Action Report template.

## A 90-minute format for a small team

1. **Pick one scenario that would hurt.** Ransomware on file servers and business email compromise are common
   choices. Pick the one your leadership worries about most.
2. **Fill the seats.** An incident lead, a scribe, a technical lead, someone for communications, and the person who
   can approve spending or a shutdown. Add counsel or your insurer's contact if you can.
3. **Open the plan on the table.** The point is to test the written plan, not people's memory. When the room does
   something the plan does not say, that is a finding.
4. **Read injects every 15 minutes.** An inject is a new fact that changes the situation. For example: the last good
   backup is three days older than you thought, or a journalist emails asking for comment.
5. **Ask the hard questions out loud.** Who declares the incident? Who can isolate a production system? Which
   notification clocks has this started, and who tracks them? Who speaks for the company?
6. **Write findings as actions.** Each gap gets an owner and a due date before the room breaks up. "Update the call
   tree" with no owner will not happen.
7. **Get sign-off.** Each participant confirms they took part. That turns a meeting into evidence.

If a backup gap comes up, compare what you learned with your recovery objectives. Our post on
[checking RTO against downtime](/blog/rto-mtd-when-a-system-recovers-too-late) covers that check.

## What to keep as evidence

An auditor asking about 03.06.03 or ID.IM-02 wants to see that a test happened and that it changed something. Keep:

- the date, the scenario and who took part;
- each participant's sign-off;
- the findings, each with an owner, a due date and its status;
- the change to the plan that came out of it, with the plan's new version or date.

The last item is the one most often missing. A test that produced no change to the plan is hard to tell apart from a
test that found nothing.

The results are also worth a line in your next board update. "We tested the ransomware response, found four gaps, and
closed three" is a clear answer to the question of whether the company is ready. See
[the six questions a board asks](/blog/six-questions-a-board-asks).

## How CMDash helps

CMDash has a **Tabletop exercises** page under Incidents & response, with no plan tier gate. Its Scenario Library has
seven templates: ransomware, business email compromise, insider threat, cloud infrastructure breach, data center
outage, cloud region outage, and loss of a key person. Each template comes with a suggested length, suggested roles,
timed injects, discussion prompts, and the framework controls it maps to.

Scheduling an exercise adds it to the compliance calendar with a reminder. Each exercise tracks its participants,
their sign-offs and its action items in one place. Findings become action items in the same remediation workflow
that incidents use. Owners and Admins schedule exercises and manage the roster. A participant can record their own
sign-off. The incidents and exercises guide in the product docs
(`docs/user/feature-guides/incidents-and-exercises.md`, listed in the sources below) has the details.

Pick a date in the first quarter, pick a scenario, and put six people in a room for 90 minutes. That is the whole
cost of finding out whether the plan works.
