# Tinta propia

Herramienta de escritura asistida del servicio **RIAA (Ruta de Investigación Asistida por IA)** del CRAI de la Universidad Autónoma de Occidente, Cali.

> «Para que su trabajo quede serio, no para que se lo hagan.»

Acompaña a estudiantes, docentes e investigadores mientras escriben textos académicos, ensayos, cartas, cartas formales, derechos de petición y textos literarios. La IA pregunta, problematiza, revisa y verifica, pero la autoría es siempre de quien escribe.

- **Versión en uso:** https://claude.ai/artifact/8Moy4n4ibrbVC2tGzT3AMq. Funciona completa solo dentro de claude.ai.
- **Responsable:** Jhon Edward Saa Meza, Auxiliar de Biblioteca y coordinador de RIAA, CRAI UAO (jedsaa@uao.edu.co).

## Qué hace

| Paso | Función |
|---|---|
| 1. Mi ADN | Recibe muestras de escritura propias, pegadas o importadas desde PDF, Word o TXT, y las clasifica por tipo de texto. Calcula métricas estilométricas en el navegador y construye con IA una ficha de cinco dimensiones: léxico, sintaxis, puntuación y ortotipografía, discurso y retórica, y marcadores de identidad. Cada dimensión lleva *genes* (rasgos que se conservan) y *mutaciones* (debilidades que se reparan). Con varios tipos de texto separa los rasgos estables de los que dependen del género. También admite un perfil solo académico. |
| 2. Escribir | Hace el triage del encargo: tipo, tema, lector, propósito, contexto, tono, extensión, punto de partida, profundidad y requisitos. Traza un rumbo con diagnóstico, pregunta problematizadora, supuestos, tres enfoques, estructura con la extensión repartida por partes, pautas de tono y alertas. Mientras se escribe, la **Brújula** ubica el texto en una escalera de complejidad (Enunciar → Explicar → Relacionar → Problematizar → Proponer), señala problemas y marca el rumbo. Un interlocutor hace preguntas en tiempo real y ofrece sugerencias en la voz del autor: arranques de oración, uso de genes y reparación de mutaciones. Las respuestas se integran como prosa con el léxico del autor y sin añadir ideas, con vista previa editable. |
| 3. Corregir | Corrección anti-IA de intervención mínima, propuesta por propuesta y con su justificación. Revisa mutaciones del ADN, norma, cohesión y fragmentos, y claridad. Incluye un termómetro de voz (parecido con el ADN), un detector local de muletillas de IA y un detector de párrafos que quedaron como respuestas sueltas. |
| 4. Citas APA 7 | Verifica artículos con Scite (existencia, DOI, retractaciones, revistas depredadoras) y da formato APA 7. Para libros impresos: datos de la página legal, validación del ISBN y contraste con catálogos mediante búsqueda web. Lista ordenada con sangría francesa y cita en el texto. |
| 5. Producto final | Arma el documento según el género: portada y referencias APA para lo académico; encabezado, asunto, firma y anexos para cartas y derechos de petición. Trae una lista de verificación previa (extensión, nivel de complejidad, partes, citas huérfanas, datos personales por reemplazar) y exporta a Word o TXT, o copia con formato. |
| 6. Registro | Bitácora de lo que la IA preguntó, propuso y verificó, y de lo que el autor decidió. Genera una declaración de uso de IA. |

## Principios anti-IA

Se basan en la literatura sobre homogeneización del estilo por LLM (Padmakumar y He, 2024; Sourati et al., 2025) y en la guía *Signs of AI writing* de Wikipedia:

1. Intervención mínima: nunca se reescriben párrafos completos.
2. No se añade nada: ni datos, ni ejemplos, ni opiniones, ni conectores que el autor no usa.
3. Se conservan la fuerza y la postura del autor; no se neutraliza ni se suaviza.
4. Se conservan el ritmo y el léxico propio, regional o técnico.
5. Se prohíben las fórmulas típicas de la IA: «cabe destacar», «juega un papel fundamental», «no solo… sino también», cierres moralizantes, entre otras.
6. No se esconde al actor con pasivas.
7. Lo correcto se deja como está.

Cada propuesta de la IA pasa además por un detector local que descarta o advierte las que introducen muletillas.

## Arquitectura actual (prototipo)

- **Un solo archivo HTML** con CSS y JavaScript sin dependencias de compilación (`index.html`).
- Bibliotecas que se cargan bajo demanda desde cdnjs: `pdf.js 3.11.174` para leer PDF y `mammoth 1.6.0` para leer .docx.
- Corre como *artifact* de claude.ai y usa sus capacidades:
  - `sample`: llamadas a Claude, con búsqueda web para verificar libros.
  - `mcp`: conector de Scite (`verify_papers`, `bibliography`).
  - `downloads`: descarga de archivos.
- El estado (perfil, texto, referencias, bitácora) se guarda en `localStorage` del navegador de cada usuario. No hay servidor ni base de datos.
- Fuera de claude.ai la página abre, pero sin IA: solo quedan las métricas locales y los detectores.

## Propuesta para producción con el DTI

Ver [`docs/arquitectura-dti.md`](docs/arquitectura-dti.md) y los contratos de cada llamada a la IA en [`docs/prompts.md`](docs/prompts.md).

## Datos personales

El tratamiento se rige por la Ley 1581 de 2012 y la política de la UAO. La herramienta pide autorización antes de procesar textos y recomienda usar marcadores como `[CÉDULA]` en lugar de datos reales mientras se trabaja con IA.

© CRAI · Universidad Autónoma de Occidente. Desarrollo del servicio RIAA.
