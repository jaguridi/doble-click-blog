---
layout: post
title: "Turning off analytics was not enough: Codex Desktop sent code to OpenAI"
description: "A developer documented it on GitHub using fake credentials. According to Infobae, an OpenAI official admitted the bug dated back to June, without saying how many users it reached."
date: 2027-01-01 10:05:15 -0300
tags: [datos, agentes, latam]
audio: true
fuentes:
  - nombre: "GitHub (openai/codex repository, report by jimmykane)"
    fecha: "2026-12-31"
    url: "https://github.com/openai/codex/issues/71902"
    tipo: investigacion
    nivel: 2
  - nombre: "Mooth.ai"
    fecha: "2026-12-31"
    url: "https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass"
    tipo: investigacion
    nivel: 2
  - nombre: "Infobae"
    fecha: "2026-12-31"
    url: "https://www.infobae.com/tecno/2026/12/31/openai-apaga-una-funcion-de-su-asistente-codex-que-enviaba-codigo-aunque-el-usuario-lo-desactivara/"
    tipo: prensa
    nivel: 3
  - nombre: "Anthropic (Claude help center)"
    url: "https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider"
    tipo: empresarial
    nivel: 4
  - nombre: "Telemetro"
    fecha: "2026-12-30"
    url: "https://www.telemetro.com/nacionales/minsa-incorpora-inteligencia-artificial-agilizar-la-deteccion-lesiones-cervicouterinas-n6102769"
    tipo: prensa
    nivel: 3
hash_original: "b20a58b1e045"
---

## In 60 seconds

- **What happened.** OpenAI's Codex Desktop app sent unfiltered code changes to an analytics server even though the user had turned that option off.
- **Why it matters.** Anyone who has used it since June on projects with keys visible to Git cannot know whether they leaked, so rotating them would be the prudent course.
- **What we don't know yet.** How many users were affected and what analytics data OpenAI collects when the setting is on, a list it has promised without a date.

Seven complete test credentials traveled in one of the transmissions. They had been planted by a developer who goes by jimmykane, who [reported it on December 31](https://github.com/openai/codex/issues/71902) in the repository of Codex, OpenAI's programming assistant. He used version 26.1218.102019, with analytics disabled and training turned off. Even so, the app sent Git diffs (the lines that changed in a project's files) in the codex_turn_diff_event event. All four transmissions received an HTTP 200 response, meaning the server accepted them. A file excluded by .gitignore, the list of files Git should ignore, was not sent. Clark Holton, of the security firm Mooth.ai, [reproduced the transmission](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) on macOS and says each turn can upload up to 1 MiB of text.

Thibault Sottiaux, of OpenAI, responded on X. According to [Infobae](https://www.infobae.com/tecno/2026/12/31/openai-apaga-una-funcion-de-su-asistente-codex-que-enviaba-codigo-aunque-el-usuario-lo-desactivara/), he said the bug dated back to June, that the feature was disabled and that the data received is being deleted. The same outlet attributes to the company the statement that it will not be able to tell each user what was collected from their machine.

That impossibility shifts the task to the user. Anyone who has worked with Codex Desktop since June on a project whose keys Git was not ignoring cannot rule out that they leaked. The announced deletion does not change that, because the user cannot verify what arrived. For those teams, rotating the keys seems the safest way to close off the risk.

## Also today

- **[Anthropic reports that it mistakenly sent Claude chat titles to Sift, its anti-fraud provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)**: the company says on its support page that it happened between June 2024 and December 2026, sometimes with mobile location. It adds to the anti-fraud test withdrawn from Claude Desktop, reported [on December 29](https://dobleclick.jaguridi.cl/en/2026/12/29/china-abre-debate-ley-ia-81-articulos.html).
- **[SpaceX Super Intelligence launches Grok 5 in beta](https://spacexsi.com/news/grok-5)**: according to the company, access is by request on grok.com and the API costs $2 per million input tokens and $6 per million output tokens, with a 50% discount during the beta.
- **[The River-1-Base license requires putting "River" in the name of derivative models](https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE)**: its clause 10 requires it of every published model that was trained or improved with this 2.66-trillion-parameter open model.

## In the region

In Panama, the Ministry of Health (Minsa) brought AI into the Reference Center for Diagnostic Cytopathology (CERCID), in San Miguelito, to support pre-diagnosis and prioritize Pap smear samples. The center evaluated more than 19,000 cytology samples and cut the delivery of results from several months to about a week. [Telemetro](https://www.telemetro.com/nacionales/minsa-incorpora-inteligencia-artificial-agilizar-la-deteccion-lesiones-cervicouterinas-n6102769) published it (via Telemetro) on December 30, with information from Minsa. The tool does not replace validation by the professional. Minsa is discussing a technical partnership with the organization PATH and plans to train between 100 and 150 cytotechnologists. No press release was found on minsa.gob.pa (search on January 1, 2027).
