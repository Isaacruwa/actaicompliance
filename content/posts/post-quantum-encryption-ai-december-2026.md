---
title: AI, quantum and encryption: what the NSA and NIST said in December 2026
slug: post-quantum-encryption-ai-december-2026
region: Global overview
date: 2026-12-28
updated: 2026-12-28
description: In December 2026 the NSA and NIST told organisations to speed up the move to post-quantum encryption. Nothing deployed is reported broken. Here is what was said, the real deadlines, and what to do.
linkphrases: post-quantum cryptography | Q-Day | post-quantum encryption
---
In early December 2026 the US National Security Agency and the National Institute of Standards and Technology (NIST) told organisations to speed up their move to post-quantum cryptography. Some headlines said encryption was about to break. The sources we read say something more careful: nothing deployed is reported broken, no quantum computer can break today's encryption, but the deadlines are real and getting closer. This guide explains what was said, which dates apply, and what a business should do first.

## The short version
- **Nothing in use today is reported broken.** NIST said it remains confident in its post-quantum standards.
- **No quantum computer can break RSA or elliptic-curve encryption today,** and no public demonstration has done so.
- **The warning is about speed.** The NSA urged owners of national security systems to accelerate their move "immediately", and NIST said a faster timeline is coming.
- **The firm dates are 2030 and 2035,** and the US federal deadlines under a June 2026 executive order are 31 December 2030 and 31 December 2031.
- **AI is part of the story.** AI companies disclosed research on weaknesses in some widely used cryptography, which is what prompted the agencies to speak.

## What happened in December 2026
- **2 December:** the NSA published an advisory for national security systems telling owners, operators and vendors to accelerate their move to post-quantum cryptography immediately, starting with an inventory of where they use cryptography. As reported, a joint statement from US agencies said the recent discoveries do not present an immediate and widespread threat, and the UK's National Cyber Security Centre backed the call. The NSA set no new deadline.
- **3 December:** NIST said it remains confident in its post-quantum standards and asked organisations to speed up their transition. It said a revised, more aggressive timeline for retiring quantum-vulnerable cryptography will be released soon. It did not say when.
- **Also reported that week:** at least one large internet company moved its target for being fully post-quantum forward to 2027, and the New York financial regulator urged regulated firms to prepare using their existing risk assessments, without setting a new binding deadline.

## Why AI is in the headlines
As summarised in several industry write-ups, AI companies privately told US agencies about weaknesses they found in some cryptography now in use, using AI tools for mathematical research. One analysis reports the published work targets a family of mathematical problems behind the new post-quantum standards for some parameter settings. The same analysis says independent reviewers judged the attack far from enough to compromise the current standards, and that a major infrastructure provider called it purely theoretical. We have not been able to check these details against the primary documents, so treat them as reported. The important point is the direction: AI-assisted research can shorten timelines without any visible jump in quantum hardware, which is why agencies are asking for speed.

## What Q-Day means, and what it does not
"Q-Day" is the day a quantum computer can break the public-key encryption the internet relies on, such as RSA-2048 or 256-bit elliptic curves, in practical time. Nobody can date it, and none is known to exist. The risk that matters now is "harvest now, decrypt later": someone copies encrypted data today and decrypts it once the technology exists. That matters most for data that must stay secret for many years.

## The dates that apply
- **NIST IR 8547 (final 27 October 2026):** RSA, elliptic-curve and Diffie-Hellman algorithms are deprecated after 2030 and disallowed after 2035. NIST has said these dates are likely to be tightened.
- **US federal systems:** under Executive Order 14412 (22 June 2026), high-value systems must move to post-quantum key establishment by 31 December 2030 and post-quantum signatures by 31 December 2031. The order also calls for a proposed rule requiring covered federal contractors to follow the post-quantum standards by 31 December 2030.
- **UK:** the NCSC's migration milestones run to 2028, 2031 and 2035.

## What to do first
1. **Name an owner** for the post-quantum migration.
2. **Make an inventory** of where you use public-key cryptography: libraries, vendors, certificates, VPNs, signing keys and firmware.
3. **Find the data that must stay confidential past 2035.** It is the most exposed to harvest now, decrypt later.
4. **Ask your critical vendors for their post-quantum roadmap** in writing, and put post-quantum support into new contracts.
5. **Turn on hybrid key exchange** where your software supports it, and build the ability to swap algorithms without rewriting your systems.
6. **Do not panic-buy products.** Browsers and large hosting providers have already made much of the change, and most of the fix arrives through updates.

## Does this affect AI compliance?
Indirectly. Security and incident duties appear in most AI laws, including the EU AI Act's requirement for accuracy, robustness and cybersecurity of high-risk AI systems. See [the EU AI Act explained](/guides/eu-ai-act-explained/) and [AI catastrophe warnings and the rules that exist](/guides/ai-catastrophe-warnings-and-regulation/). For other dates coming up, see [AI laws that start in 2027](/guides/ai-laws-starting-in-2027/).

This is general information, not security or legal advice. Primary sources are the NSA, NIST and CISA websites. We rely on trade-press and industry summaries, so check those sources before acting on any date.
