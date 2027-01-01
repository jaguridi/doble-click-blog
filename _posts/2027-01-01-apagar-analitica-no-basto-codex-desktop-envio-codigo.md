---
layout: post
title: "Apagar la analítica no bastó: Codex Desktop envió código a OpenAI"
description: "Lo documentó un desarrollador en GitHub con credenciales falsas. Según Infobae, un responsable de OpenAI admitió que el error venía de junio, sin decir cuántos usuarios alcanzó."
date: 2027-01-01 10:05:15 -0300
tags: [datos, agentes, latam]
audio: true
fuentes:
  - nombre: "GitHub (repositorio openai/codex, reporte de jimmykane)"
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
  - nombre: "Anthropic (centro de ayuda de Claude)"
    url: "https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider"
    tipo: empresarial
    nivel: 4
  - nombre: "Telemetro"
    fecha: "2026-12-30"
    url: "https://www.telemetro.com/nacionales/minsa-incorpora-inteligencia-artificial-agilizar-la-deteccion-lesiones-cervicouterinas-n6102769"
    tipo: prensa
    nivel: 3
---

## En 60 segundos

- **Qué pasó.** La app Codex Desktop de OpenAI mandó cambios de código sin filtrar a un servidor de analítica aunque el usuario había desactivado esa opción.
- **Por qué importa.** Quien la usó desde junio en proyectos con claves visibles para Git no puede saber si salieron, así que rotarlas sería la vía prudente.
- **Qué falta saber.** Cuántos usuarios fueron afectados y qué datos de analítica recoge OpenAI cuando el ajuste está activado, una lista prometida sin fecha.

Siete credenciales de prueba completas viajaron en uno de los envíos. Las había plantado un desarrollador que firma como jimmykane, y lo [reportó el 31 de diciembre](https://github.com/openai/codex/issues/71902) en el repositorio de Codex, el asistente de programación de OpenAI. Usó la versión 26.1218.102019, con la analítica desactivada y el entrenamiento apagado. Aun así, la app mandó diferencias de Git (las líneas que cambiaron en los archivos de un proyecto) en el evento codex_turn_diff_event. Los cuatro envíos recibieron respuesta HTTP 200, es decir, el servidor los aceptó. Un archivo excluido por .gitignore, la lista de archivos que Git debe ignorar, no se envió. Clark Holton, de la firma de seguridad Mooth.ai, [reprodujo el envío](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) en macOS y afirma que cada turno puede subir hasta 1 MiB de texto.

Thibault Sottiaux, de OpenAI, respondió en X. Según [Infobae](https://www.infobae.com/tecno/2026/12/31/openai-apaga-una-funcion-de-su-asistente-codex-que-enviaba-codigo-aunque-el-usuario-lo-desactivara/), dijo que el error venía de junio, que la función se desactivó y que los datos recibidos se están borrando. El mismo medio atribuye a la empresa que no podrá decir a cada usuario qué se recogió de su equipo.

Esa imposibilidad traslada la tarea al usuario. Quien trabajó desde junio con Codex Desktop sobre un proyecto cuyas claves Git no ignoraba no puede descartar que hayan salido. El borrado anunciado no cambia eso, porque el usuario no puede comprobar qué llegó. Para esos equipos, rotar las claves parece la manera más segura de cerrar el riesgo.

## También hoy

- **[Anthropic informa que envió por error títulos de chats de Claude a Sift, su proveedor antifraude](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)**: la empresa dice en su página de soporte que ocurrió entre junio de 2024 y diciembre de 2026, a veces con ubicación móvil. Se suma a la prueba antifraude retirada de Claude Desktop, contada [el 29 de diciembre](https://dobleclick.jaguridi.cl/2026/12/29/china-abre-debate-ley-ia-81-articulos.html).
- **[SpaceX Super Intelligence lanza Grok 5 en beta](https://spacexsi.com/news/grok-5)**: según la empresa, el acceso es por solicitud en grok.com y la API cuesta 2 dólares por millón de tokens de entrada y 6 por millón de salida, con 50% de descuento en la beta.
- **[La licencia de River-1-Base obliga a poner "River" en el nombre de los modelos derivados](https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE)**: su cláusula 10 lo exige a todo modelo publicado que se haya entrenado o mejorado con este modelo abierto de 2,66 billones de parámetros.

## En la región

En Panamá, el Ministerio de Salud (Minsa) incorporó IA en el Centro de Referencia en Citopatología Diagnóstica (CERCID), en San Miguelito, para apoyar el prediagnóstico y priorizar muestras de Papanicolaou. El centro evaluó más de 19.000 citologías y bajó la entrega de resultados de varios meses a cerca de una semana. Lo publicó [Telemetro](https://www.telemetro.com/nacionales/minsa-incorpora-inteligencia-artificial-agilizar-la-deteccion-lesiones-cervicouterinas-n6102769) (vía Telemetro) el 30 de diciembre, con información del Minsa. La herramienta no sustituye la validación del profesional. El Minsa conversa una alianza técnica con la organización PATH y planea formar entre 100 y 150 citotecnólogos. No se ubicó un comunicado en minsa.gob.pa (búsqueda del 1 de enero de 2027).
