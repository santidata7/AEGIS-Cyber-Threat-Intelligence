<img width="2560" height="1280" alt="aegis-portada" src="https://github.com/user-attachments/assets/0e755c42-1312-463d-bd8c-024697459f96" />

# 🛡️ AEGIS | Plataforma de Inteligencia de Ciberamenazas

**Vigilancia automatizada de fuentes abiertas, clasificación por reglas e inteligencia artificial local.**

[![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0-087EA4)](#) [![Estado](https://img.shields.io/badge/estado-prototipo%20funcional-F59E0B)](#) [![n8n](https://img.shields.io/badge/orquestaci%C3%B3n-n8n-EA4B71)](#)

**AEGIS** recopila noticias de ciberseguridad, identifica empresas y posibles amenazas, enriquece la información mediante un modelo de lenguaje local y transforma los resultados en registros estructurados, alertas, visualizaciones e informes PDF.

**Autor y desarrollador:** Santiago Rodríguez Zaraza  
**Versión:** 1.0  
**Ámbito:** Ingeniería de datos, automatización e IA aplicada  
**Estado:** Prototipo funcional. La deduplicación de Telegram y la operación programada sostenida requieren validación.

> **AEGIS no es un sistema de detección en tiempo real de ataques en redes ni sustituye a un analista de seguridad.** Trabaja con noticias y avisos publicados en fuentes abiertas.

## 🎬 Demostración y documentación

### [▶️ Ver la demostración completa de AEGIS en YouTube](https://youtu.be/54LOw-Z7WWQ)

**Duración:** 6 min 48 s. El vídeo presenta el proyecto y su funcionamiento.

- **Presentación del vídeo:** [`Video de AEGIS.pdf`](Video%20de%20AEGIS.pdf)
- **Informe técnico:** [`AEGIS_Informe_Tecnico.pdf`](AEGIS_Informe_Tecnico.pdf)

> Los enlaces a PDF anteriores presuponen que los archivos están en la raíz del repositorio. Si los has guardado en `docs/`, añade `docs/` al comienzo de la ruta.

---

## 📌 1. El problema y la solución

La información sobre vulnerabilidades, incidentes y campañas de ataque se publica en numerosos medios. Revisar manualmente las fuentes, comparar titulares y priorizar noticias requiere tiempo y puede producir omisiones.

AEGIS propone una cadena automatizada que:

1. Consulta **seis fuentes RSS**.
2. Combina, filtra y normaliza las noticias.
3. Identifica empresas y asigna un **riesgo preliminar por reglas JavaScript**.
4. Usa **Ollama** para generar un análisis contextual estructurado.
5. Guarda resultados en **Google Sheets**.
6. Presenta indicadores en **Looker Studio**.
7. Envía alertas prioritarias mediante **Telegram**, con deduplicación todavía en validación.
8. Genera un **informe PDF** mediante HTML y Gotenberg y lo envía por **Gmail**.

## 🎯 2. Objetivos

**Objetivo principal:** desarrollar un prototipo reproducible de inteligencia de ciberamenazas basado en fuentes abiertas, automatización de bajo coste e inferencia local.

**Objetivos específicos:**

- Integrar ingesta RSS, normalización y almacenamiento tabular.
- Comparar una señal de riesgo explicable por reglas con una evaluación contextual de IA.
- Producir salidas JSON consistentes, resúmenes e indicadores.
- Desacoplar alertas, informes y tratamiento de errores.
- Identificar y documentar errores de clasificación, duplicados y limitaciones operativas.

## 🏗️ 3. Arquitectura

AEGIS está organizado en **tres workflows de n8n**:

| Workflow | Función | Componentes principales |
|---|---|---|
| **Strategic Intelligence Platform** | Ingesta, clasificación, enriquecimiento, almacenamiento y alertas | RSS, JavaScript, Ollama, Google Sheets, Telegram |
| **Reporte PDF por Gmail** | Composición y distribución de informes | Schedule Trigger, Sheets, JavaScript, Gotenberg, Gmail |
| **Error Handler** | Notificación de errores del workflow principal | Error Trigger, Telegram |

### 3.1 Pipeline de noticias

1. **Schedule Trigger:** inicia la consulta programada.
2. **RSS + Merge:** recupera y reúne titulares de las fuentes.
3. **Filter + Edit Fields + JavaScript:** selecciona entidades, normaliza campos y asigna riesgo preliminar.
4. **Rama de IA:** procesa noticias con Basic LLM Chain, Ollama, Structured Output Parser y Auto-fixing Output Parser.
5. **Google Sheets:** almacena o actualiza registros utilizando el enlace como referencia.
6. **Rama de alertas:** filtra riesgos altos y críticos, normaliza enlaces y aplica controles de duplicación antes de Telegram.

Las alertas rápidas se basan en la señal por reglas; el análisis de IA añade contexto para el repositorio y los informes.

### 3.2 Workflow de reportes

| Paso | Operación |
|---|---|
| 1 | Activador programado |
| 2 | Lectura de filas de Google Sheets |
| 3 | JavaScript calcula KPI y construye HTML/CSS |
| 4 | Convert to File produce `index.html` |
| 5 | Gotenberg convierte el HTML a PDF |
| 6 | Gmail envía el PDF adjunto |

El workflow de reportes lee los datos ya consolidados, sin volver a ejecutar el análisis de noticias.

### 3.3 Gestión de errores

El tercer workflow recibe eventos de error del principal y prepara una notificación de diagnóstico por Telegram. La cobertura del workflow de reportes debe comprobarse por separado.

## 🧰 4. Pila tecnológica

| Herramienta | Papel en el sistema |
|---|---|
| **n8n Community** | Orquestación y programación de procesos |
| **Docker** | Ejecución local de n8n y Gotenberg |
| **Ollama / llama3.2** | Inferencia local para enriquecer noticias |
| **JavaScript** | Reglas, transformación de datos y generación de HTML |
| **RSS** | Ingesta de información pública |
| **Google Sheets** | Persistencia estructurada |
| **Looker Studio** | Dashboard de indicadores |
| **Telegram Bot API** | Alertas y notificaciones de errores |
| **Gotenberg / Chromium** | Renderizado de HTML a PDF |
| **Gmail API / Google Cloud OAuth2** | Distribución y autenticación |
| **JSON** | Contrato de salida del análisis |

## 🌐 5. Fuentes RSS

- **CISA Advisories**
- **The Hacker News**
- **SecurityWeek**
- **BleepingComputer**
- **SANS Internet Storm Center**
- **Xataka**

Las fuentes pueden publicar información sobre vulnerabilidades, incidentes, malware, parches y novedades tecnológicas. **AEGIS conserva el enlace de origen** para consulta y verificación. Una noticia publicada no constituye por sí sola una amenaza confirmada para una organización concreta.

## 🤖 6. Análisis con IA local

El modelo recibe, cuando están disponibles, el título, descripción, empresa detectada, riesgo preliminar y fuente. La salida esperada incluye:

| Campo JSON | Descripción |
|---|---|
| `resumen_ejecutivo` | Síntesis de la noticia |
| `tipo_amenaza` | Categoría principal |
| `severidad_ia` | Puntuación de 0 a 100 |
| `impacto_probable` | Consecuencias posibles |
| `accion_recomendada` | Medida defensiva sugerida |
| `justificacion` | Motivo de la puntuación |

**Ejemplo ilustrativo, no resultado de una ejecución:**

```json
{
  "resumen_ejecutivo": "Se informa de una vulnerabilidad que podría afectar a determinados sistemas.",
  "tipo_amenaza": "Vulnerabilidad de software",
  "severidad_ia": 85,
  "impacto_probable": "Posible exposición de sistemas afectados.",
  "accion_recomendada": "Consultar los avisos oficiales del fabricante.",
  "justificacion": "El titular describe un problema potencialmente grave."
}
```

El análisis se estructura mediante **Basic LLM Chain**, **Structured Output Parser** y **Auto-fixing Output Parser**. Las respuestas pueden contener errores o contradicciones y requieren revisión antes de tomar decisiones de seguridad.

## 🧠 7. Metodología de clasificación

AEGIS utiliza **dos señales complementarias**:

| Criterio | Reglas JavaScript | Modelo local |
|---|---|---|
| Resultado | Riesgo: Crítico, Alto, Medio o Bajo | Severidad: 0-100 y explicación |
| Ventaja | Rapidez y trazabilidad de palabras clave | Contexto y síntesis en lenguaje natural |
| Limitación | Falsos positivos, omisiones y coincidencias literales | Alucinaciones, inconsistencias y puntuaciones no calibradas |
| Uso principal | Priorización rápida y alertas | Enriquecimiento de registros e informes |

La discrepancia entre ambas señales se documenta como un hallazgo que debe investigarse, no como prueba automática de que una de ellas es correcta.

## 💾 8. Modelo de datos

Google Sheets almacena **12 campos principales**:

| Origen | Campos |
|---|---|
| RSS | `titulo`, `enlace`, `fecha` |
| Reglas / normalización | `empresa_detectada`, `riesgo`, `fuente` |
| IA | `resumen_ejecutivo`, `tipo_amenaza`, `severidad_ia`, `impacto_probable`, `accion_recomendada`, `justificacion` |

El enlace funciona como referencia para la actualización o inserción de registros. La deduplicación de alertas es un control adicional y su idempotencia aún no está demostrada.

## 📊 9. Dashboard e informes

### Looker Studio

El dashboard incorpora un indicador de recuento y cuatro visualizaciones:

- Noticias por fuente.
- Empresas mencionadas y distribución por riesgo.
- Proporción de niveles de riesgo.
- Tipos de amenaza más frecuentes.

### Informe PDF

El documento generado por el segundo workflow incluye:

- Fecha de generación y recuento de noticias.
- KPI de riesgos críticos y altos.
- Empresas con mayor actividad.
- Fichas por noticia con fuente, título, riesgo, severidad IA, resumen, impacto, acción recomendada y enlace.

El envío está diseñado para una programación diaria. La ejecución desatendida depende de que el equipo local, n8n y Gotenberg estén disponibles.

## 📈 10. Resultados de una ejecución documentada

**Muestra del informe técnico, no métricas acumuladas de producción:**

| Indicador | Resultado |
|---|---:|
| Noticias analizadas | **27** |
| Riesgo crítico | **4** |
| Riesgo alto | **8** |
| Riesgo medio | **5** |
| Riesgo bajo | **10** |
| Severidad IA ≥ 90 | **13** |
| Fuentes RSS configuradas | **6** |
| Workflows | **3** |
| Nodos documentados | **33** |

**Aprendizajes relevantes:**

- Se observaron diferencias entre la clasificación por reglas y la severidad de IA.
- Algunas noticias de escasa relevancia atravesaron los filtros.
- Algunas recomendaciones de IA necesitaron comprobación contra fuentes oficiales.
- Se observaron alertas repetidas en Telegram durante las pruebas.

## ⚠️ 11. Limitaciones y estado de validación

- **Telegram:** existen controles de deduplicación, pero se observaron duplicados y no se ha validado definitivamente la idempotencia.
- **IA:** el modelo puede producir errores, puntuaciones inconsistentes o recomendaciones contradictorias.
- **Cobertura:** solo se consultan las fuentes y entidades configuradas; no es una plataforma completa de inteligencia de amenazas.
- **Infraestructura:** la ejecución local no garantiza disponibilidad 24/7.
- **Programación:** debe comprobarse el historial de ejecuciones automáticas de la versión publicada.
- **Evaluación:** falta un conjunto etiquetado y una medición formal de calidad del modelo.

## 🔐 12. Seguridad y publicación responsable

- Inferencia del modelo en local.
- Credenciales gestionadas mediante n8n y OAuth2.
- No incluir en el repositorio tokens, contraseñas, secretos OAuth, identificadores de chat, datos personales ni cabeceras privadas.
- Revisar y anonimizar los exports JSON antes de publicarlos.
- Mantener atribución y enlaces a las noticias originales.

## 🚀 13. Reproducción conceptual

**Requisitos:** Docker, n8n Community, Ollama y modelo compatible, Gotenberg, acceso a Google Sheets/Gmail, OAuth2 y un bot de Telegram si se desean alertas.

1. Preparar la infraestructura local.
2. Importar los workflows exportados y revisados.
3. Crear las credenciales propias en n8n.
4. Configurar RSS, entidades vigiladas y hoja de datos.
5. Verificar la conectividad de Ollama y el formato JSON.
6. Probar Google Sheets, conversión HTML-PDF y Gmail con datos controlados.
7. Revisar alertas, duplicados y errores antes de activar las programaciones.

> Esta es una guía de alto nivel, no una instalación de un solo comando. Las rutas, credenciales y parámetros deben adaptarse a cada entorno. Los JSON de workflows se incorporarán cuando estén revisados y anonimizados.

## 🗂️ 14. Contenido del repositorio

**Material ya preparado para la presentación:**

- `README.md`: descripción y documentación de alto nivel.
- `AEGIS_Informe_Tecnico.pdf`: informe de arquitectura y resultados.
- `Video de AEGIS.pdf`: tarjeta de presentación con enlace/QR a la demostración.
- [Vídeo demostrativo de AEGIS](https://youtu.be/54LOw-Z7WWQ).

**Material previsto para completar la reproducibilidad, cuando se publique:**

- `workflows/aegis-main.json`
- `workflows/aegis-pdf-report.json`
- `workflows/aegis-error-handler.json`
- `images/architecture.png`, `images/dashboard.png`, `images/workflow-main.png`
- `examples/sample-output.json`

No se presupone que los archivos previstos ya existan en GitHub.

## 🛣️ 15. Hoja de ruta

- [ ] Validar la deduplicación de Telegram en ejecuciones repetidas.
- [ ] Verificar la entrega programada del PDF.
- [ ] Evaluar la precisión y consistencia de la IA con ejemplos etiquetados.
- [ ] Reducir noticias irrelevantes y mejorar la detección de empresas.
- [ ] Revisar la cobertura del gestor de errores.
- [ ] Publicar exports JSON seguros y capturas de arquitectura.
- [ ] Documentar una instalación reproducible y alternativas de despliegue permanente.

## 👨‍💻 16. Autor

**Santiago Rodríguez Zaraza**  
Estudiante de Ciencia de Datos en el **Politécnico Grancolombiano** y participante del **Bootcamp de Data Science de TripleTen**.

Proyecto personal centrado en ingeniería de datos, automatización, inteligencia artificial aplicada, visualización e integración de sistemas.

## 📜 17. Créditos

AEGIS integra tecnologías y servicios de terceros. Las marcas y los contenidos de las noticias pertenecen a sus respectivos titulares. El sistema procesa información pública y conserva enlaces a las fuentes originales.

---

**🛡️ AEGIS | Transformando noticias de ciberseguridad en información estructurada mediante automatización e IA local.**
