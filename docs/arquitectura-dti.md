# Propuesta de arquitectura para el DTI

## Por qué un servidor propio

La versión actual depende de que cada usuario tenga una cuenta de Claude y abra la página dentro de claude.ai. Para que sirva a toda la comunidad UAO hace falta:

1. **Acceso con la cuenta institucional** (Microsoft Entra ID / SSO UAO), sin cuentas externas.
2. **Una sola clave institucional** para el modelo de IA y para Scite, con control de costos y cuotas por usuario.
3. **Registro de uso** para los indicadores del CRAI y los informes de RIAA, anónimo o por programa según la autorización de la Ley 1581.
4. **Integración con Koha** para verificar libros contra la colección real del CRAI y mostrar su ubicación.

## Componentes sugeridos

| Capa | Tecnología sugerida | Función |
|---|---|---|
| Interfaz | TypeScript + Vite (se puede reutilizar el HTML actual) | Las seis pestañas actuales |
| API | Python 3.12 + FastAPI | Orquesta las llamadas a la IA, Scite y Koha, y aplica los principios anti-IA |
| Estilometría | spaCy (`es_core_news_md`) | Métricas de las cinco dimensiones con lematización real; reemplaza las expresiones regulares del navegador |
| Lectura de archivos | pdfplumber / python-docx | Extracción de PDF y Word en el servidor |
| IA | API de Anthropic (Claude) o el proveedor institucional | Contratos JSON documentados en `prompts.md` |
| Verificación de artículos | API de Scite con clave institucional | `verify_papers` y formato APA |
| Verificación de libros | API REST de Koha (`/api/v1/biblios`) y Open Library | ISBN, existencia en la colección y signatura |
| Autenticación | Microsoft Entra ID (OIDC) | Inicio de sesión UAO |
| Datos | PostgreSQL | Perfiles de ADN (con consentimiento), bitácoras e indicadores |

## Endpoints mínimos

```
POST /adn            muestras[] (texto, tipo)            -> perfil de 5 dimensiones
POST /rumbo          triage + ADN + texto                -> diagnóstico, problema, enfoques, estructura, tono, alertas
POST /pregunta       triage + rumbo + ADN + texto        -> pregunta, brújula (nivel, problemas, rumbo, desvío), sugerencias
POST /integrar       pregunta + respuesta + contexto     -> prosa integrada + cambios
POST /corregir       texto + ADN + focos                 -> propuestas mínimas
POST /citas/articulos  referencias[] o DOI[]             -> verificación Scite + APA 7
POST /citas/libros   datos de la página legal            -> verificación Koha/catálogos + APA 7
GET  /indicadores    (solo equipo CRAI)                  -> uso por programa, tipo de texto y nivel alcanzado
```

## Salvaguardas que deben mantenerse en el servidor

- Detector de muletillas de IA y control de cuántas palabras de la respuesta se conservan en la versión integrada (función `guard`).
- La IA nunca redacta párrafos nuevos por el autor: solo pregunta, sugiere arranques de máximo 12 palabras, integra respuestas del autor y propone correcciones mínimas.
- Bitácora y declaración de uso de IA para cada documento.

## Fases sugeridas

1. **Piloto (actual):** artifact en claude.ai con el equipo RIAA y los clubes de Tu Break Cultural.
2. **Servidor mínimo:** SSO, API de IA institucional y registro de uso; enlace desde las guías del CRAI (LibGuides).
3. **Integraciones:** Koha y Scite institucional; panel de indicadores para la dirección del CRAI.
