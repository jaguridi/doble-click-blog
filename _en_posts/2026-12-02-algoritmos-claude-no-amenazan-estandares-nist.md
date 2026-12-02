---
layout: post
title: "Algorithms found by Claude do not threaten two NIST standards"
description: "According to Anthropic's repository and a group of cryptographers that evaluated it on November 30, the attack requires more compute than the best known ones."
date: 2026-12-02 10:05:56 -0300
tags: [seguridad, latam]
audio: true
fuentes:
  - nombre: "Anthropic"
    url: "https://github.com/anthropics/formal-math/tree/main/lattices"
    tipo: empresarial
    nivel: 1
  - nombre: "Cryptography Incident Review Group"
    fecha: "2026-11-30"
    url: "https://cirg.org/statements/1/"
    tipo: investigacion
    nivel: 2
  - nombre: "SaferNet Brasil"
    fecha: "2026-11-23"
    url: "https://new.safernet.org.br/content/1-em-cada-8-meninos-ouvidos-pela-safernet-ja-criou-um-nude-falso-de-ia-e-quase-1-em-cada-1-1"
    tipo: investigacion
    nivel: 2
  - nombre: "OpenAI"
    fecha: "2026-12-01"
    url: "https://openai.com/index/openai-aws-reinvent-2026"
    tipo: empresarial
    nivel: 4
  - nombre: "CBS News"
    url: "https://www.cbsnews.com/news/jensen-huang-testimony-nvidia-house-foreign-affairs-megaspeed-china/"
    tipo: prensa
    nivel: 3
hash_original: "3e13d85ac5be"
---

## In 60 seconds

- **What happened.** Anthropic published four papers with quantum algorithms against lattice problems that, according to the company, were discovered by an internal Claude research model.
- **Why it matters.** A program checks the proofs, but confirming that the formal statements faithfully reflect the papers still depends on human reviewers.
- **What we don't know yet.** Whether independent cryptographers will confirm that the formalization and the papers match, a comparison the repository explicitly leaves to the reader's judgment.

The attack requires far more compute than the best already known attacks against ML-KEM and ML-DSA. That is the conclusion of the Cryptography Incident Review Group (CIRG) in [its evaluation](https://cirg.org/statements/1/) of November 30, the first it has published. ML-KEM and ML-DSA are standards from NIST, the U.S. technical standards institute, designed to protect keys and digital signatures against future quantum computers. The group received the results on November 16 and recommends continuing the migration to that post-quantum cryptography. Its formation, along with Scott Aaronson's forecast of a purely theoretical breakthrough, was covered [on November 30](https://dobleclick.jaguridi.cl/en/2026/11/30/criptografos-grupo-divulgar-rupturas-cifrado.html).

What was evaluated are four papers that Anthropic uploaded to [its GitHub repository](https://github.com/anthropics/formal-math/tree/main/lattices) with a formalization in Lean 4. According to the repository, the results were discovered by an internal Claude model and the formalization was written by AI models. The [first paper](https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf), dated November 2026, solves random instances of Module-LWE, one of the mathematical problems that underpin both standards. The text itself calls its algorithms "galactic": they are not practical for the parameters of ML-KEM and ML-DSA.

Lean 4 is a language in which a program checks every step of a proof. That way, anyone can validate the proofs on their own, without relying on the company's word. The repository does warn, however, that deciding whether each formal statement corresponds to the printed text is up to the reader. It adds that AI readers have already compared them. For a standards committee or a cybersecurity agency, that suggests expert review could focus on that translation. A formal statement that asserts something different from what is written in the paper would pass verification without the program detecting it.

## Also today

- **[Jensen Huang answers questions for nearly 12 hours before two committees of the U.S. House of Representatives](https://www.cbsnews.com/news/jensen-huang-testimony-nvidia-house-foreign-affairs-megaspeed-china/)**: according to CBS News, Brian Mast said that what they heard most was "I don't recall" or "I don't know." We have been following the Megaspeed case since [November 9](https://dobleclick.jaguridi.cl/en/2026/11/09/nvidia-investiga-relacion-huang-posible-espia-china.html).
- **[OpenAI offers credits for AWS, Amazon's cloud, to use its cybersecurity models on Bedrock](https://openai.com/index/openai-aws-reinvent-2026)**: on December 1 it announced up to $25 million for eligible customers in essential services, 50,000 per customer, expiring on March 31, 2027.
- **[Google DeepMind releases CellGemma, an open model of human cells](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)**: it predicts how they respond to drugs and genetic changes. According to Google, it was trained on more than 564 million cell states and runs on a single workstation graphics card (GPU).

## In the region

In Brazil, [SaferNet](https://new.safernet.org.br/content/1-em-cada-8-meninos-ouvidos-pela-safernet-ja-criou-um-nude-falso-de-ia-e-quase-1-em-cada-1-1) mapped 17 incidents of fake nudes created with AI in schools across 11 states, with at least 222 victims. In its survey of 679 young people, 62 of 501 boys (12.4%) said they had created one.

Brazil also took over the presidency of the ministerial conference that sets the eLAC2028 digital agenda, replacing Chile, according to [Telesíntese](https://telesintese.com.br/brasil-assume-presidencia-de-agenda-digital-da-america-latina-e-caribe/) (via Telesíntese). There, the Economic Commission for Latin America and the Caribbean (ECLAC) proposed shared access to compute infrastructure, according to [DPL News](https://dplnews.com/agenda-elac-2028-cepal-propone-reducir-la-dependencia-tecnologica-de-la-region/).

## Launches

- **[Voxtral 3](https://mistral.ai/news/voxtral-3/)**: a family of Mistral speech transcription and synthesis models, with a development kit for real-time voice agents. It is available through an application programming interface hosted in the European Union or installed on your own servers.

---

*Next milestone: December 3, Huang testifies publicly before the U.S. Senate Banking Committee.*
