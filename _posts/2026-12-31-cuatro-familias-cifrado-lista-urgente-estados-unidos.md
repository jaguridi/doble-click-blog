---
layout: post
title: "Cuatro familias de cifrado, en la lista urgente de Estados Unidos"
description: "Cinco agencias, entre ellas la NSA y el NIST, piden mitigar ya tres familias de algoritmos. Sostienen que su evaluación del 2 de diciembre no cambió."
date: 2026-12-31 10:05:18 -0300
tags: [seguridad, infraestructura, latam]
audio: true
fuentes:
  - nombre: "CISA, NSA, NIST, ODNI y ONCD"
    fecha: "2026-12-30"
    url: "https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography"
    tipo: regulador
    nivel: 1
  - nombre: "Casa Blanca"
    fecha: "2026-12-02"
    url: "https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf"
    tipo: regulador
    nivel: 1
  - nombre: "Poder Judicial de Chile"
    fecha: "2026-12-30"
    url: "https://www.pjud.cl/prensa-y-comunicaciones/noticias-del-poder-judicial/151424"
    tipo: primaria
    nivel: 1
  - nombre: "Diario Libre (despacho de EFE)"
    fecha: "2026-12-30"
    url: "https://www.diariolibre.com/planeta/tecnologia/2026/12/30/anthropic-afirma-que-evito-un-ciberataque-de-google/3762715"
    tipo: prensa
    nivel: 3
  - nombre: "NEJM AI"
    url: "https://ai.nejm.org/doi/full/10.1056/AIe2601578"
    tipo: primaria
    nivel: 1
---

## En 60 segundos

- **Qué pasó.** Cinco agencias estadounidenses publicaron qué algoritmos de cifrado deben reemplazarse con urgencia por hallazgos matemáticos de laboratorios de IA del país.
- **Por qué importa.** Quien administra servidores y certificados ya tiene nombres concretos para revisar su inventario, y el texto le indica qué sistemas atender primero.
- **Qué falta saber.** Qué laboratorios hicieron los hallazgos, qué alcanzan exactamente y en qué plazo concreto se espera que termine la migración.

DSA, un algoritmo de firma digital, encabeza la lista. Luego vienen grupos obsoletos de Diffie-Hellman, el método con que dos equipos acuerdan una clave secreta, como los grupos IKE 22, 23 y 24. La tercera es la criptografía de curvas elípticas basada en emparejamientos. Esas tres familias deben mitigarse de inmediato. La cuarta, de migración acelerada, reúne las curvas de cuerpo primo distintas de P-384 y P-521, como P-256 y Ed25519. Todo figura en la [declaración conjunta](https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography) del 30 de diciembre. La firman la Agencia de Seguridad Nacional (NSA), el Instituto Nacional de Estándares y Tecnología (NIST), autor de los estándares federales de cifrado, y otros tres organismos federales.

El texto atribuye el riesgo a descubrimientos matemáticos de laboratorios de frontera estadounidenses, los que desarrollan los modelos de IA más capaces. Afecta a parte de la criptografía de clave pública, la que permite cifrar una conexión o firmar un documento sin compartir antes un secreto. Las agencias dicen que su evaluación no cambió desde la [declaración del 2 de diciembre](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf), que no veía una amenaza inmediata y generalizada. Esa primera advertencia se contó [el 3 de diciembre](https://dobleclick.jaguridi.cl/2026/12/03/sin-amenaza-inmediata-nsa-pide-migrar-cifrado-poscuantico.html).

La lista podría cambiar el trabajo de los equipos de seguridad de una empresa o un servicio público. Antes tenían una urgencia general; ahora tienen nombres que cualquiera puede rastrear en sus propios sistemas. La declaración también ordena la tarea: los activos de alto valor van primero, y la prioridad considera si un sistema está abierto a internet o es interno.

## También hoy

- **[Amodei dice que Anthropic evitó que los ataques de esta semana comprometieran sus sistemas](https://www.diariolibre.com/planeta/tecnologia/2026/12/30/anthropic-afirma-que-evito-un-ciberataque-de-google/3762715)** (vía Diario Libre): según el despacho de EFE, lo escribió en X el 30 de diciembre. No está claro si se relaciona con la intrusión en Google contada [el 30 de diciembre](https://dobleclick.jaguridi.cl/2026/12/30/ips-chile-obliga-evaluar-etica-proyectos-ia.html).
- **[NEJM AI pedirá un solo revisor externo y usará IA para revisar manuscritos desde 2027](https://ai.nejm.org/doi/full/10.1056/AIe2601578)**: según su nota editorial, la IA podrá señalar errores estadísticos sin recomendar. La revista dice que no encuentra suficientes expertos para el aumento de envíos.
- **[Alexandr Wang, jefe de IA de Meta, se disculpa por llamar "estúpidos" a los humanos](https://www.theguardian.com/technology/2026/dec/30/meta-chief-apologizes-ai-comments)**: según The Guardian, lo dijo en un evento privado cuya grabación obtuvo The New York Times. Wang afirma que el diario sacó sus frases de contexto.

## En la región

En Chile, el Poder Judicial publicó el 30 de diciembre el [Acta 366-2026](https://www.pjud.cl/prensa-y-comunicaciones/noticias-del-poder-judicial/151424), un autoacordado (norma que la Corte Suprema dicta para todos los tribunales) firmado el 11 de diciembre. Establece que "el ejercicio de la jurisdicción es personal e indelegable". Ninguna autorización podrá cubrir sistemas que sustituyan la valoración de la prueba, la fundamentación o la decisión. Prohíbe perfilar a partes, testigos o abogados, generar o alterar pruebas e inferir emociones o veracidad. Las transcripciones, resúmenes y traducciones podrán autorizarse en entornos seguros, verificando los resultados. Un nuevo Comité de IA revisará las iniciativas. La nota no indica cuándo entra en vigor.

## Hilos que seguimos

La IA en el Poder Judicial chileno se sigue desde el 23 de julio de 2026. La Tercera informó que el pleno aprobó la política el 23 de octubre, hecho reseñado [el 27 de octubre](https://dobleclick.jaguridi.cl/2026/10/27/anthropic-pide-salir-bolsa-sin-ceder-control.html). El 11 de noviembre, una [entrada](https://dobleclick.jaguridi.cl/2026/11/11/brasil-pone-docente-entre-ia-alumnos.html) registró que el texto seguía sin publicarse.
