---
title: "NIST IR 8547 is final: RSA and ECC are deprecated after 2030, so start with a cryptographic inventory"
date: "2026-12-14"
description: "NIST published the final IR 8547 in October 2026. It deprecates quantum-vulnerable public-key algorithms after 2030 and disallows them after 2035. What the report says, why the first job is a list of where you use encryption, and how to rank that list by how long your data must stay secret."
author: "CMDash Team"
tags: [compliance, cryptography]
requiresCapability: crypto-inventory
sources:
  - docs/user/feature-guides/cryptographic-inventory.md
  - /changelog
---

Most small teams have never written down where they use encryption. It sits inside TLS endpoints, VPNs, SSH keys,
certificates, code signing, databases and vendor services. That was fine while the algorithms underneath were stable.
They are now on a published retirement schedule.

This post covers what NIST's final transition report says, why an inventory comes first, and a simple way to rank what
you find. It is a summary, not cryptographic or legal advice. The NIST text is the authority.

## What NIST published

NIST IR 8547, [Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final), is final.
We read its publication page and the [PDF](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) on
14 December 2026. The page dates it October 2026 and its history lists the final version on 27 October 2026. The
[initial public draft](https://csrc.nist.gov/pubs/ir/8547/ipd) came out on 12 November 2024 and is now marked as
obsoleted by the final.

The core schedule is in section 4: "NIST will deprecate quantum-vulnerable public-key cryptography after 2030 and
disallow its use under NIST standards and guidelines after 2035." Table 2 applies that to RSA, ECDSA and EdDSA
signatures. Table 4 applies it to key establishment, including finite field and elliptic curve Diffie-Hellman.

The two words have set meanings. Deprecated means the algorithm may still be used, but there is some security risk,
and the data owner decides whether to keep it. Disallowed means it is no longer allowed for the stated purpose. The report also says that NIST symmetric standards
at the 112-bit security level "will be disallowed in 2030."

The replacements are already standards. [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), the Module-Lattice-Based
Key-Encapsulation Mechanism Standard (ML-KEM), was published on 13 August 2024. IR 8547 names FIPS 204 (ML-DSA) and
FIPS 205 (SLH-DSA) as the post-quantum signature standards.

## Federal deadlines come sooner

The report describes earlier dates for the US government's most sensitive systems. Citing Executive Order 14412 and
OMB Memorandum M-26-15, it says high value assets and high impact systems "must adopt post-quantum cryptography for key
establishment by December 31, 2030, and for digital signatures by December 31, 2031." It also says agencies must
support TLS 1.3 no later than 2 January 2030.

Those dates bind federal agencies. They do not bind a private company directly. But if you sell to the government, or
to a company that does, expect the questions to reach you through contracts and supplier reviews well before 2035.

## Why the clock has already started

Section 1 explains the "harvest now, decrypt later" threat: "adversaries collect encrypted data now with the goal of
decrypting it once quantum technology matures." Data you send today over a quantum-vulnerable key exchange can be
recorded and read later.

Section 3 gives the planning rule, known as Mosca's theorem. If X is the number of years data must be kept secure, and
Y is the time needed to finish the transition, you must start before X plus Y passes the time it takes to build a
quantum computer able to break today's public-key algorithms. The report adds that past cryptographic migrations "have
taken over a decade."

So the useful question is not when such a computer arrives. It is how long your data must stay secret, and how long
your own migration will take.

## The first step is a list

IR 8547 says organizations should treat the migration "as a current operational priority, beginning with
cryptographic inventories, migration planning, and early deployments of PQC-enabled products and services."

The UK's National Cyber Security Centre says the same in
[Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines),
published 20 March 2025 and read on 14 December 2026. Its first milestone, by 2028, includes "Carry out a full
discovery exercise." By 2031 it lists the early, highest-priority migration work, and by 2035 complete migration of "all your
systems, services and products." It notes that any migration "needs to start with building a clear understanding of
your current estate."

## A simple way to build and rank it

1. **List where encryption is used.** Public TLS endpoints, VPNs, SSH, certificates, code signing keys, keys in a KMS
   or HSM, encrypted databases and backups, and vendor services that hold your data.
2. **Record the algorithm and the key exchange.** "RSA-2048", "AES-256-GCM", "X25519". For anything in transit, the
   key exchange group matters most, because that is what a recorded session depends on.
3. **Class each row.** Public-key algorithms such as RSA, ECDSA and classical Diffie-Hellman are quantum-vulnerable.
   Symmetric ciphers and hashes are much less exposed, and IR 8547 treats them as far less urgent.
4. **Ask how long the data must stay secret.** Payroll records, health data, contracts and designs often need many
   years. A marketing site needs very few.
5. **Rank.** Vulnerable rows protecting long-lived data go to the top.
6. **Ask your vendors.** Much of your encryption sits in products you buy. Ask each one for its post-quantum plan and
   its dates.

## How CMDash keeps the inventory

CMDash has a cryptographic inventory under **Audit & assurance**. CMDash 12.4.0 made it part of the Command and
Enterprise plans; the release notes are on the [changelog](/changelog). The user guide describes how it works:

- **Entries.** Add entries by hand or by CSV. The kinds include TLS endpoints, certificates, keys, libraries,
  protocols, code signing, data-at-rest encryption, VPN, SSH and vendor services. **Sync from web endpoints and data
  flows** pulls TLS endpoints from TLS health and encrypted data flows from your system boundaries.
- **A computed class.** CMDash works out each entry's class from the algorithm and key exchange group you record:
  quantum-vulnerable, weakened (symmetric or hash), quantum-resistant, or hybrid. An entry with an algorithm it does
  not recognize gets no class, and it is never counted as safe. A wrong algorithm gives a wrong class, so the input
  matters.
- **Your horizon, no forecast.** CMDash supplies no threat date. On the **Priority** tab you set your own horizon in
  years. Each entry can carry the years its data must stay confidential. Open, quantum-vulnerable entries are ranked
  with those that outlive your horizon first, then by how long the data must stay secret. Entries without that number
  are listed last, and the page says how many there are.
- **Action and evidence.** A vulnerable entry can be turned into a remediation task. **Record evidence** records the
  inventory against the controls it supports in the frameworks you assess, such as asset inventory outcomes in NIST CSF
  2.0 and ISO/IEC 27001 Annex A 5.9.

The sync is only as complete as the TLS health scans and system boundaries behind it. Libraries, keys in a KMS and
vendor services still need to be added by hand or by CSV.

## A short checklist

1. Name an owner for the cryptographic inventory.
2. List every place encryption protects your data, including vendor services.
3. Record the algorithm and key exchange for each entry.
4. Set, with the data owners, how many years each kind of data must stay confidential.
5. Rank quantum-vulnerable entries by that number, and plan the top of the list first.
6. Ask your key vendors for their post-quantum dates, and review the list once a year.
