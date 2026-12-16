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
| 3. Revisar | Corrección anti-IA de intervención mínima, propuesta por propuesta y con su justificación. Revisa errores frecuentes del autor, ortografía y puntuación, conexión entre ideas y claridad. Incluye un termómetro de voz (parecido con el ADN), la facilidad de lectura (índice Fernández Huerta), un detector local de frases que suenan a máquina, un detector de párrafos sueltos, un enlace al detector de IA de SciSpace y el botón para pedir asesoría RIAA personalizada. |
| 4. Citas APA | Crea la referencia APA 7 de **cualquier fuente** a partir de un enlace, DOI, ISBN o título: artículos, libros, capítulos, páginas web, tesis, informes, noticias, videos y normas. Verifica artículos con Scite cuando el usuario lo tiene conectado y, si no, con búsqueda web. Para libros impresos: datos de la página legal, validación del ISBN y contraste con catálogos. Cruza cada referencia con la base de **Retraction Watch** (Crossref) por DOI y por título, igual que la Brújula del CRAI. La referencia se puede corregir antes de añadirla. |
| 5. Entregar | Arma el documento según el género: portada y referencias APA para lo académico; encabezado, asunto, firma y anexos para cartas y derechos de petición. Trae una lista de verificación previa (extensión, nivel de complejidad, partes, citas huérfanas, datos personales por reemplazar) y exporta a Word o TXT, o copia con formato. |
| 6. Mi proceso | Mapa de autoría: cuánto del texto escribió la persona, cuánto pegó y cuánto entró con ayuda de la IA. Bitácora de lo que la IA preguntó, propuso y verificó, y de lo que el autor decidió. Genera una declaración de uso de IA con esos porcentajes. |

Además, el paso 2 tiene un **calendario por etapas**: con la fecha de entrega reparte el tiempo entre entender el encargo, buscar fuentes, escribir, revisar y citar.

La interfaz está en español e inglés (botón ES/EN). Las respuestas de la IA siguen el idioma elegido.

## Ingreso, encuesta y panel RIAA

- **Ingreso** con el mismo esquema de la Brújula CRAI UAO: tipo de usuario, autorización de datos (Ley 1581 de 2012), nombre, correo y, según el caso, facultad, programa y semestre, unidad académica o dependencia (menú desplegable con las dependencias del Informe de Gestión 2025 de la UAO), programa de egreso o procedencia. La clave de acceso es provisional y se muestra en la misma pantalla, con un botón para usarla. Quien no acepta el tratamiento de datos entra sin dejar nombre ni correo.
- **Registro de uso**: la herramienta cuenta ingresos y cuántas veces se usa cada función (perfil, preguntas, revisiones, referencias, documentos, asesorías). Nunca guarda los textos.
- **Encuesta de satisfacción** de cinco preguntas (utilidad de 1 a 5, si el texto sigue sonando al autor, qué sirvió más, recomendación de 0 a 10 y qué mejorar). Aparece al entregar el documento y desde «Mi proceso».
- **Panel RIAA** (`#panel`): cifras, gráficas por tipo de usuario, facultad o dependencia, programa, funciones, tipos de texto y semanas, resultados de la encuesta y exportación CSV. Solo los editores del artefacto ven los datos de todos; los demás ven los de su navegador.

## Ideas tomadas de herramientas similares

- **Assignment Calculator** (University of Minnesota Libraries y otras bibliotecas universitarias): calendario por etapas a partir de la fecha de entrega.
- **Grammarly Authorship**: mostrar cómo se escribió el texto en lugar de adivinar con un detector.
- **ZoteroBib**: crear la referencia pegando un enlace, DOI, ISBN o título.
- **Índice Fernández Huerta**: facilidad de lectura adaptada al español.
- **Retraction Watch** (Crossref) y la **Brújula CRAI UAO**: revisión de retractaciones y expresiones de preocupación.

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

- **Un solo archivo HTML** con CSS y JavaScript sin dependencias de compilación (`index.html`), más `img/` (ilustración y logos) y `vendor/retractados.js` (lista de Retraction Watch del 4 de diciembre de 2026, tomada de la Brújula).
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
