---
layout: post
title: "Four encryption families on the United States' urgent list"
description: "Five agencies, including the NSA and NIST, call for mitigating three algorithm families now. They maintain that their December 2 assessment has not changed."
date: 2026-12-31 10:05:18 -0300
tags: [seguridad, infraestructura, latam]
audio: true
fuentes:
  - nombre: "CISA, NSA, NIST, ODNI and ONCD"
    fecha: "2026-12-30"
    url: "https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography"
    tipo: regulador
    nivel: 1
  - nombre: "White House"
    fecha: "2026-12-02"
    url: "https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf"
    tipo: regulador
    nivel: 1
  - nombre: "Judiciary of Chile"
    fecha: "2026-12-30"
    url: "https://www.pjud.cl/prensa-y-comunicaciones/noticias-del-poder-judicial/151424"
    tipo: primaria
    nivel: 1
  - nombre: "Diario Libre (EFE dispatch)"
    fecha: "2026-12-30"
    url: "https://www.diariolibre.com/planeta/tecnologia/2026/12/30/anthropic-afirma-que-evito-un-ciberataque-de-google/3762715"
    tipo: prensa
    nivel: 3
  - nombre: "NEJM AI"
    url: "https://ai.nejm.org/doi/full/10.1056/AIe2601578"
    tipo: primaria
    nivel: 1
hash_original: "1b9db067008b"
---

## In 60 seconds

- **What happened.** Five U.S. agencies published which encryption algorithms must be replaced urgently because of mathematical findings by the country's AI labs.
- **Why it matters.** Those who manage servers and certificates now have concrete names to check against their inventory, and the text tells them which systems to address first.
- **What we don't know yet.** Which labs made the findings, exactly what they reach, and by what specific deadline the migration is expected to be completed.

DSA, a digital signature algorithm, tops the list. Next come obsolete Diffie-Hellman groups, the method by which two devices agree on a secret key, such as IKE groups 22, 23 and 24. The third is pairing-based elliptic curve cryptography. Those three families must be mitigated immediately. The fourth, for accelerated migration, includes prime-field curves other than P-384 and P-521, such as P-256 and Ed25519. All of this appears in the [joint statement](https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography) of December 30. It is signed by the National Security Agency (NSA), the National Institute of Standards and Technology (NIST), which writes the federal encryption standards, and three other federal bodies.

The text attributes the risk to mathematical discoveries by U.S. frontier labs, the ones that develop the most capable AI models. It affects part of public-key cryptography, the kind that makes it possible to encrypt a connection or sign a document without first sharing a secret. The agencies say their assessment has not changed since the [December 2 statement](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf), which saw no immediate and widespread threat. That first warning was covered [on December 3](https://dobleclick.jaguridi.cl/en/2026/12/03/sin-amenaza-inmediata-nsa-pide-migrar-cifrado-poscuantico.html).

The list could change the work of security teams at a company or a public service. Before, they had a general sense of urgency; now they have names that anyone can trace in their own systems. The statement also sets an order for the task: high-value assets come first, and the priority takes into account whether a system is exposed to the internet or is internal.

## Also today

- **[Amodei says Anthropic prevented this week's attacks from compromising its systems](https://www.diariolibre.com/planeta/tecnologia/2026/12/30/anthropic-afirma-que-evito-un-ciberataque-de-google/3762715)** (via Diario Libre): according to the EFE dispatch, he wrote it on X on December 30. It is unclear whether it is related to the intrusion at Google covered [on December 30](https://dobleclick.jaguridi.cl/en/2026/12/30/ips-chile-obliga-evaluar-etica-proyectos-ia.html).
- **[NEJM AI will require a single external reviewer and use AI to review manuscripts starting in 2027](https://ai.nejm.org/doi/full/10.1056/AIe2601578)**: according to its editorial note, the AI will be able to flag statistical errors without making recommendations. The journal says it cannot find enough experts for the increase in submissions.
- **[Alexandr Wang, Meta's head of AI, apologizes for calling humans "stupid"](https://www.theguardian.com/technology/2026/dec/30/meta-chief-apologizes-ai-comments)**: according to The Guardian, he said it at a private event whose recording was obtained by The New York Times. Wang says the newspaper took his remarks out of context.

## In the region

In Chile, the Judiciary published on December 30 [Acta 366-2026](https://www.pjud.cl/prensa-y-comunicaciones/noticias-del-poder-judicial/151424), an auto acordado (a rule the Supreme Court issues for all courts) signed on December 11. It states that "the exercise of jurisdiction is personal and non-delegable." No authorization may cover systems that replace the weighing of evidence, the legal reasoning or the decision. It prohibits profiling parties, witnesses or lawyers, generating or altering evidence, and inferring emotions or truthfulness. Transcriptions, summaries and translations may be authorized in secure environments, with the results verified. A new AI Committee will review the initiatives. The announcement does not say when it takes effect.

## Threads we're following

AI in Chile's Judiciary has been followed since July 23, 2026. La Tercera reported that the full court approved the policy on October 23, a fact covered [on October 27](https://dobleclick.jaguridi.cl/en/2026/10/27/anthropic-pide-salir-bolsa-sin-ceder-control.html). On November 11, an [entry](https://dobleclick.jaguridi.cl/en/2026/11/11/brasil-pone-docente-entre-ia-alumnos.html) noted that the text had still not been published.
