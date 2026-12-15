# Contratos de las llamadas a la IA

Todas las llamadas devuelven **solo JSON**. El texto completo de cada instrucción está en `index.html`; aquí van la función, las entradas y la forma de la salida.

## Principios anti-IA (bloque común `ANTI`)

Se incluyen en las llamadas de corrección, sugerencias e integración. Ver el README.

## 1. ADN de escritura (`#bAdn`)
- **Entradas:** muestras etiquetadas por tipo, métricas globales y métricas por tipo.
- **Salida:** `{resumen, estables[], por_tipo[{tipo, rasgo}], nota_alcance, dimensiones[{id, nombre, rasgo, genes[{rasgo, evidencia}], mutaciones[{rasgo, evidencia, reparacion}]}], formulas[]}`
- **Regla clave:** las evidencias son citas literales de menos de 15 palabras tomadas del autor. Nunca se juzga si el texto lo hizo la IA.

## 2. Rumbo (`#bRumbo`)
- **Entradas:** triage, ADN y texto ya escrito.
- **Salida:** `{diagnostico, problema, supuestos[], enfoques[{nombre, pregunta, por_que}], estructura[{id, nombre, palabras, funcion}], tono[], nivel_meta, alertas[]}`

## 3. Pregunta + Brújula + sugerencias (`ask`)
- **Entradas:** triage, rumbo, partes, ADN y las últimas 6 preguntas con sus respuestas, más los últimos 2500 caracteres del texto.
- **Salida:** `{pregunta, porque, etapa, cubiertas[], nivel, problemas[{tipo, fragmento, pregunta}], rumbo, desvio, sugerencias[{tipo: arranque|gen|reparacion, texto, original, propuesta}]}`
- **Filtros locales:** los arranques deben tener 14 palabras o menos y ninguna muletilla de IA. Las reparaciones deben citar un fragmento que exista en el texto y no pueden empeorar el detector.

## 4. Integración de respuestas (`#bIns`)
- **Entradas:** pregunta, respuesta del autor, texto anterior y siguiente, y ADN.
- **Salida:** `{texto, cambios[]}`
- **Control local:** al menos el 60 % de las palabras de contenido de la respuesta se conservan, y como máximo un 30 % de palabras nuevas.

## 5. Corrección (`#bRev`)
- **Salida:** `{sugerencias[{original, propuesta, dimension, tipo, porque}], fortalezas[]}`
- **Control local:** `original` debe existir literalmente en el texto.

## 6. Verificación bibliográfica
- **Artículos:** Scite `verify_papers` → `bibliography` (formato `apa`).
- **Libros o respaldo:** Claude con búsqueda web → `{existe, datos{autores[], anio, titulo, edicion, editorial, isbn, doi, revista, volumen, numero, paginas}, discrepancias[], fuentes[{titulo, url}], nota}`
