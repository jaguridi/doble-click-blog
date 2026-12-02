---
layout: post
title: "Algoritmos hallados por Claude no amenazan dos estándares del NIST"
description: "Según el repositorio de Anthropic y un grupo de criptógrafos que lo evaluó el 30 de noviembre, el ataque exige más cómputo que los mejores conocidos."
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
---

## En 60 segundos

- **Qué pasó.** Anthropic publicó cuatro artículos con algoritmos cuánticos contra problemas de retículos que, según la empresa, descubrió un modelo Claude interno de investigación.
- **Por qué importa.** Un programa verifica las pruebas, pero comprobar que los enunciados formales reflejan fielmente los artículos sigue dependiendo de revisores humanos.
- **Qué falta saber.** Si criptógrafos independientes confirmarán que la formalización y los artículos coinciden, una comparación que el repositorio deja expresamente al juicio del lector.

El ataque exige mucho más cómputo que los mejores ataques ya conocidos contra ML-KEM y ML-DSA. Así lo concluye el Cryptography Incident Review Group (CIRG) en [su evaluación](https://cirg.org/statements/1/) del 30 de noviembre, la primera que publica. ML-KEM y ML-DSA son estándares del NIST, el instituto de normas técnicas de Estados Unidos, pensados para proteger claves y firmas digitales frente a futuras computadoras cuánticas. El grupo recibió los resultados el 16 de noviembre y recomienda seguir la migración a esa criptografía poscuántica. Su formación, junto con el pronóstico de Scott Aaronson sobre un avance solo teórico, se contó [el 30 de noviembre](https://dobleclick.jaguridi.cl/2026/11/30/criptografos-grupo-divulgar-rupturas-cifrado.html).

Lo evaluado son cuatro artículos que Anthropic subió a [su repositorio de GitHub](https://github.com/anthropics/formal-math/tree/main/lattices) con una formalización en Lean 4. Según el repositorio, los resultados los descubrió un modelo Claude interno y la formalización la escribieron modelos de IA. El [primer artículo](https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf), fechado en noviembre de 2026, resuelve instancias aleatorias de Module-LWE, uno de los problemas matemáticos que sostienen ambos estándares. El propio texto llama "galácticos" a sus algoritmos: no son prácticos para los parámetros de ML-KEM y ML-DSA.

Lean 4 es un lenguaje en el que un programa revisa cada paso de una demostración. Así, cualquiera puede validar las demostraciones por su cuenta, sin depender de la palabra de la empresa. El repositorio advierte, eso sí, que decidir si cada enunciado formal corresponde al texto impreso queda en manos del lector. Agrega que lectores de IA ya los compararon. Para un comité de estándares o una agencia de ciberseguridad, eso sugiere que la revisión experta podría concentrarse en esa traducción. Un enunciado formal que afirme algo distinto de lo escrito en el artículo pasaría la verificación sin que el programa lo detecte.

## También hoy

- **[Jensen Huang responde casi 12 horas ante dos comisiones de la Cámara de Representantes de Estados Unidos](https://www.cbsnews.com/news/jensen-huang-testimony-nvidia-house-foreign-affairs-megaspeed-china/)**: según CBS News, Brian Mast dijo que lo que más oyeron fue "no recuerdo" o "no sé". El caso Megaspeed se sigue desde el [9 de noviembre](https://dobleclick.jaguridi.cl/2026/11/09/nvidia-investiga-relacion-huang-posible-espia-china.html).
- **[OpenAI ofrece créditos de AWS, la nube de Amazon, para usar sus modelos de ciberseguridad en Bedrock](https://openai.com/index/openai-aws-reinvent-2026)**: anunció el 1 de diciembre hasta 25 millones de dólares para clientes elegibles de servicios esenciales, 50.000 por cliente, con vencimiento el 31 de marzo de 2027.
- **[Google DeepMind publica CellGemma, un modelo abierto sobre células humanas](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)**: predice cómo responden a fármacos y cambios genéticos. Según Google, se entrenó con más de 564 millones de estados celulares y corre en una sola tarjeta gráfica (GPU) de estación de trabajo.

## En la región

En Brasil, [SaferNet](https://new.safernet.org.br/content/1-em-cada-8-meninos-ouvidos-pela-safernet-ja-criou-um-nude-falso-de-ia-e-quase-1-em-cada-1-1) mapeó 17 episodios de desnudos falsos creados con IA en escuelas de 11 estados, con al menos 222 víctimas. En su encuesta a 679 jóvenes, 62 de 501 chicos (12,4%) dijeron haber creado uno.

Brasil asumió además la presidencia de la conferencia ministerial que define la agenda digital eLAC2028, en reemplazo de Chile, según [Telesíntese](https://telesintese.com.br/brasil-assume-presidencia-de-agenda-digital-da-america-latina-e-caribe/) (vía Telesíntese). Allí la Comisión Económica para América Latina y el Caribe (CEPAL) propuso acceso compartido a infraestructura de cómputo, según [DPL News](https://dplnews.com/agenda-elac-2028-cepal-propone-reducir-la-dependencia-tecnologica-de-la-region/).

## Lanzamientos

- **[Voxtral 3](https://mistral.ai/news/voxtral-3/)**: familia de modelos de transcripción y síntesis de voz de Mistral, con un kit de desarrollo para agentes de voz en tiempo real. Se usa por una interfaz de programación alojada en la Unión Europea o instalado en servidores propios.

---

*Próximo hito: 3 de diciembre, Huang declara en público ante la Comisión Bancaria del Senado de Estados Unidos.*
