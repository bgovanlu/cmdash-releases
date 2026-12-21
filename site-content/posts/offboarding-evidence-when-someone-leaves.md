---
title: "Offboarding evidence: what HIPAA, NIST SP 800-171 and CSF 2.0 ask you to show when someone leaves"
date: "2026-12-21"
description: "When a person leaves, their access has to end, and you have to be able to prove it did. What the HIPAA Security Rule, NIST SP 800-171 Rev. 3 and NIST CSF 2.0 say, a short offboarding check you can run, and what changed in CMDash 13.8.0 when a member leaves."
author: "CMDash Team"
tags: [compliance, hipaa, access]
sources:
  - /changelog
  - docs/user/feature-guides/access-reviews-identity.md
  - /blog/cmmc-change-control-3.4.3-3.4.4-evidence
---

Year end is when many people change jobs and contractors roll off. Auditors like to sample these departures. They pick a few people who left, then ask two things: did their access
end, and when?

Most teams can answer the first question for email and the identity provider. The second question, and everything
outside the identity provider, is where the gaps are. This post covers what three common rule sets say, a short check
you can run, and what CMDash does when someone leaves a CMDash organization. It is a summary, not legal or audit
advice. The texts below are the authority.

## What the rules say

### HIPAA Security Rule

We read [45 CFR 164.308 on eCFR](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.308)
on 21 December 2026. Under the workforce security standard, 164.308(a)(3), a covered entity or business associate must
"implement policies and procedures to ensure that all members of its workforce have appropriate access" to electronic
protected health information.

The implementation specification at 164.308(a)(3)(ii)(C), "Termination procedures", is marked Addressable. It reads:
"Implement procedures for terminating access to electronic protected health information when the employment of, or
other arrangement with, a workforce member ends."

Note the words "or other arrangement". That covers contractors and temporary staff, not only employees. Addressable
does not mean optional. It means you assess whether it is reasonable for you, and document what you do instead if it
is not.

The same section, at 164.308(a)(4)(ii)(C), asks you to "establish, document, review, and modify a user's right of
access". Offboarding is the last modification.

### NIST SP 800-171 Rev. 3

If you hold Controlled Unclassified Information, the reference is
[NIST SP 800-171 Rev. 3](https://csrc.nist.gov/pubs/sp/800/171/r3/final), final, dated May 2024. We read the
[HTML version](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html) on
21 December 2026.

Requirement 03.09.02, "Personnel Termination and Transfer", says that when employment is terminated you:

- "Disable system access within [Assignment: organization-defined time period],"
- "Terminate or revoke authenticators and credentials associated with the individual, and"
- "Retrieve security-related system property."

For transfers, it asks you to "Review and confirm the ongoing operational need for current logical and physical access
authorizations" and to modify access to match.

Two points matter here. First, you set the time period yourself, and then you are held to it. Write it down. Second,
"authenticators and credentials" is wider than a login. It includes API keys, tokens, and secrets the person made or
saw.

Requirement 03.01.01, "Account Management", adds that system accounts are disabled when "The accounts are no longer
associated with a user or individual". That catches the shared or service account someone set up and then left behind.

### NIST CSF 2.0

The [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29) (CSWP 29, dated 26 February 2024, read on
21 December 2026) does not set a deadline. Two outcomes in the Protect function cover the same ground:

- **PR.AA-01:** "Identities and credentials for authorized users, services, and hardware are managed by the
  organization"
- **PR.AA-05:** "Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and
  reviewed, and incorporate the principles of least privilege and separation of duties"

A person who has left is not an authorized user, and the credentials they made still need managing.

## A short offboarding check

You can run this on the last five people who left. It takes an afternoon.

1. **Get the list from HR, not IT.** The HR system knows who left and on what date. Start there, so you test the
   process rather than the records it produced.
2. **Write down your time limit.** If your policy says access ends within one business day, that is your test. If you
   have no policy number, pick one now and record it.
3. **Check the identity provider.** For each person, find the date their account was disabled. Compare it with the HR
   end date.
4. **Check what sits outside single sign-on.** Local accounts, admin consoles, cloud root users, password vaults, and
   any SaaS tool people sign into with a password. These are the usual misses.
5. **Check what they created.** API keys, personal access tokens, service account secrets, and integration
   credentials. Disabling a person's login does not always end a key they generated.
6. **Check open sessions and links.** A disabled account can still have a live session or a link sent by email.
   Ask each key system whether it ends sessions on deactivation.
7. **Check pending invitations.** An invitation to the person's address that is still open is a way back in.
8. **Keep the record.** For each person, save the end date, the date each item was removed, and who did it. That record
   is the evidence. A screenshot of an empty user list today does not show when access ended.

Anything you find late or missed becomes an action item with an owner and a date. For CMMC work, the same discipline
applies as for change control; see our post on
[NIST SP 800-171 3.4.3 and 3.4.4](/blog/cmmc-change-control-3.4.3-3.4.4-evidence).

## Your GRC tool is in scope too

The tool that holds your compliance evidence is a system with access. People who leave your security or compliance
team often held admin rights in it, and some made API keys for integrations.

CMDash 13.8.0, released on 20 December 2026, changed what happens when someone leaves a CMDash organization. The
[changelog](/changelog) lists it. However they leave (removed by an administrator, leaving themselves, deprovisioned by
SCIM or LDAP, or a board or investor seat taken away), these end with their membership:

- their sessions and open live pages;
- the API keys and service account secrets they made;
- administrator grants given to them;
- their calendar feed;
- links sent to them by email;
- pending invitations to their address.

None of it comes back if they are added again later. The organization's audit log records what ended. Two related
changes shipped in the same release. When a directory lowers someone's role, their open sessions lose the old role at
once. And for partners, when someone leaves a practice, the access and credentials they had in client organizations by
way of that practice end too.

One practical note for self-hosted customers. Because a key made by a departing person now stops working, check which
person made the keys your integrations use. Have a current administrator make new ones before you upgrade.

## Reviews catch what offboarding misses

Offboarding handles the people you know about. A periodic access review catches the rest: transfers that kept old
rights, accounts no one owns, and contractors HR never recorded.

CMDash's Access Reviews run campaigns where each reviewer records Certify, Revoke or Flag against a point-in-time
snapshot. A completed campaign is filed as compliance evidence against the framework control you chose for it. A
Revoke decision opens a remediation task. For accounts from Okta or Google Workspace, an owner or administrator can
request the deactivation in the identity provider from that task, and it runs in dry-run mode by default. Entra ID
accounts are disabled in the Microsoft Entra admin center. The access reviews guide in the product docs
(`docs/user/feature-guides/access-reviews-identity.md`, listed in the sources below) has the details and the plan
tiers.

