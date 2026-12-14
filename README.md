<img width="2560" height="1280" alt="aegis-portada" src="https://github.com/user-attachments/assets/0e755c42-1312-463d-bd8c-024697459f96" />

# 🛡️ AEGIS | Cyber Threat Intelligence Platform

### Automated Threat Intelligence powered by n8n & Local AI

**AEGIS** es una plataforma de inteligencia de ciberamenazas
que automatiza la recopilación, clasificación, análisis y
distribución de noticias de seguridad informática.

El sistema combina automatización de procesos, inteligencia
artificial local e ingeniería de datos para transformar
información procedente de múltiples fuentes en alertas,
visualizaciones e informes ejecutivos.

**Desarrollado por:** Santiago Rodríguez Zaraza

**Versión:** 1.0  
**Tipo:** Proyecto personal de ingeniería de datos y automatización  
**Estado:** Prototipo funcional con validaciones pendientes

---

## 📌 1. Descripción del proyecto

Los profesionales de ciberseguridad deben revisar continuamente
numerosas fuentes de información para identificar vulnerabilidades,
ataques y amenazas emergentes.

Este proceso puede resultar repetitivo y consumir tiempo.

AEGIS aborda este problema mediante una arquitectura automatizada
que permite:

- Recopilar noticias de fuentes RSS especializadas.
- Identificar empresas y tecnologías mencionadas.
- Clasificar noticias según su nivel de riesgo.
- Enriquecer la información utilizando inteligencia artificial.
- Generar resúmenes ejecutivos.
- Almacenar los resultados de manera estructurada.
- Visualizar tendencias mediante un dashboard.
- Generar informes profesionales en PDF.
- Distribuir reportes automáticamente por correo electrónico.

El proyecto está diseñado como una demostración práctica
de integración de tecnologías y automatización de procesos.

---

## 🎯 2. Objetivos

### Objetivo principal

Desarrollar un sistema automatizado de inteligencia de
ciberamenazas capaz de recopilar, procesar y presentar
información relevante mediante herramientas accesibles
e inteligencia artificial local.

### Objetivos específicos

1. Automatizar la recopilación de noticias de ciberseguridad.
2. Normalizar información procedente de distintas fuentes.
3. Implementar clasificación basada en reglas.
4. Integrar un modelo de lenguaje ejecutado localmente.
5. Generar información estructurada mediante JSON.
6. Almacenar los resultados para su análisis posterior.
7. Construir visualizaciones de riesgos y amenazas.
8. Automatizar la elaboración de informes PDF.
9. Implementar mecanismos de gestión de errores.
10. Documentar las limitaciones y oportunidades de mejora.

---

## 🏗️ 3. Arquitectura del sistema

AEGIS utiliza tres workflows independientes desarrollados
en n8n.

### Workflow 1: Strategic Intelligence Platform

Responsable de recopilar, procesar y clasificar noticias.

```text
Fuentes RSS
    |
    v
Schedule Trigger
    |
    v
Lectura y combinación de noticias
    |
    v
Filtrado y normalización
    |
    v
Clasificación mediante JavaScript
    |
    +--------------------------+
    |                          |
    v                          v
Análisis con Ollama       Alertas prioritarias
    |                          |
    v                          v
Validación JSON           Deduplicación
    |                          |
    v                          v
Google Sheets             Telegram
```

La rama de inteligencia artificial enriquece las noticias,
mientras que la rama de alertas permite identificar
rápidamente registros prioritarios.

### Workflow 2: Automated PDF Reporting

Responsable de elaborar y distribuir informes ejecutivos.

```text
Schedule Trigger
       |
       v
Google Sheets
       |
       v
JavaScript
Generación de HTML
       |
       v
Convert to File
       |
       v
Gotenberg
HTML → PDF
       |
       v
Gmail
```

Este workflow funciona de manera independiente del
procesamiento de noticias.

### Workflow 3: Error Handler

Responsable de gestionar errores del workflow principal.

```text
Error Trigger
      |
      v
Identificación del error
      |
      v
Notificación por Telegram
```

Esta separación facilita el mantenimiento y la
identificación de problemas.

---

## 🧰 4. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| n8n Community | Orquestación de workflows |
| Docker | Ejecución de servicios en contenedores |
| Ollama | Ejecución local de modelos de lenguaje |
| llama3.2 | Análisis de noticias mediante IA |
| JavaScript | Transformación y clasificación de datos |
| RSS | Recopilación de noticias |
| Google Sheets | Almacenamiento estructurado |
| Looker Studio | Visualización de información |
| Telegram Bot API | Notificaciones y alertas |
| Gotenberg | Conversión de HTML a PDF |
| Gmail API | Distribución de informes |
| Google Cloud | Autenticación OAuth2 e integración de APIs |
| JSON | Intercambio de información estructurada |

---

## 🌐 5. Fuentes de información

AEGIS utiliza seis fuentes RSS:

1. CISA Advisories
2. The Hacker News
3. SecurityWeek
4. BleepingComputer
5. SANS Internet Storm Center
6. Xataka

Las fuentes proporcionan información sobre:

- Vulnerabilidades de seguridad.
- Ataques informáticos.
- Malware y ransomware.
- Incidentes de seguridad.
- Actualizaciones y parches.
- Noticias relevantes del sector tecnológico.

La información recopilada conserva referencias
a sus fuentes originales.

---

## 🤖 6. Inteligencia artificial local

AEGIS incorpora Ollama para enriquecer las noticias
mediante un modelo de lenguaje ejecutado localmente.

El análisis utiliza información como:

- Título de la noticia.
- Descripción disponible.
- Empresa detectada.
- Riesgo preliminar.
- Fuente de publicación.

### Información generada

El modelo produce seis campos:

| Campo | Descripción |
|---|---|
| resumen_ejecutivo | Síntesis de la noticia |
| tipo_amenaza | Categoría de amenaza |
| severidad_ia | Puntuación entre 0 y 100 |
| impacto_probable | Posibles consecuencias |
| accion_recomendada | Medida defensiva sugerida |
| justificacion | Explicación de la severidad |

### Ejemplo de salida

```json
{
  "resumen_ejecutivo": "Se ha identificado una vulnerabilidad que podría afectar a determinados sistemas.",
  "tipo_amenaza": "Vulnerabilidad de software",
  "severidad_ia": 85,
  "impacto_probable": "Posible compromiso de sistemas afectados.",
  "accion_recomendada": "Consultar las recomendaciones oficiales del fabricante.",
  "justificacion": "La vulnerabilidad podría representar un riesgo elevado."
}
```

**Nota:** este JSON es ilustrativo.

### Procesamiento estructurado

La integración utiliza:

- Basic LLM Chain.
- Structured Output Parser.
- Auto-fixing Output Parser.

Estos componentes permiten solicitar información
estructurada y tratar respuestas que no respetan
el formato esperado.

### Limitaciones de la IA

Las clasificaciones y recomendaciones generadas
por el modelo pueden contener errores.

Por ello, AEGIS no sustituye el análisis profesional
ni la verificación de información oficial.

---

## 🧠 7. Metodología de clasificación

AEGIS utiliza dos mecanismos complementarios.

### Clasificación basada en reglas

Implementada mediante JavaScript.

Permite identificar:

- Empresas mencionadas.
- Términos asociados a amenazas.
- Indicadores de gravedad.
- Categorías preliminares de riesgo.

Los niveles utilizados son:

- Crítico
- Alto
- Medio
- Bajo

### Clasificación mediante IA

Ollama proporciona una evaluación adicional de severidad
entre 0 y 100.

La combinación permite comparar la clasificación
determinista con el análisis contextual del modelo.

Las discrepancias entre ambos mecanismos constituyen
una oportunidad de evaluación y mejora.

---

## 💾 8. Modelo de datos

Los resultados se almacenan en Google Sheets.

Cada registro contiene doce campos principales:

| Campo | Descripción |
|---|---|
| titulo | Título original |
| enlace | URL de la noticia |
| empresa_detectada | Empresa identificada |
| riesgo | Clasificación por reglas |
| fuente | Medio de origen |
| fecha | Fecha de publicación |
| resumen_ejecutivo | Resumen generado por IA |
| tipo_amenaza | Categoría identificada |
| severidad_ia | Puntuación de severidad |
| impacto_probable | Posibles consecuencias |
| accion_recomendada | Recomendación generada |
| justificacion | Explicación del análisis |

El enlace se utiliza como identificador para
las operaciones de actualización e inserción.

---

## 📊 9. Dashboard de inteligencia

AEGIS incorpora un dashboard desarrollado en Looker Studio.

El dashboard presenta cuatro visualizaciones:

1. Noticias por empresa.
2. Distribución por nivel de riesgo.
3. Noticias por fuente.
4. Tipos de amenaza identificados.

Estas visualizaciones permiten explorar la información
almacenada sin consultar directamente la hoja de cálculo.

### Dashboard

![AEGIS Dashboard](images/dashboard.png)

---

## 📄 10. Generación automática de informes

AEGIS incorpora un workflow independiente para
elaborar informes ejecutivos en PDF.

### Proceso

1. Recuperar registros desde Google Sheets.
2. Calcular indicadores generales.
3. Ordenar noticias por prioridad.
4. Construir un documento HTML con JavaScript.
5. Convertir HTML a PDF mediante Gotenberg.
6. Enviar el documento como adjunto por Gmail.

### Contenido del informe

- Fecha de generación.
- Número de noticias analizadas.
- Cantidad de riesgos críticos.
- Cantidad de riesgos altos.
- Empresas con mayor actividad.
- Noticias clasificadas.
- Resúmenes ejecutivos.
- Posibles impactos.
- Acciones recomendadas.
- Enlaces a las fuentes.

El workflow está diseñado para ejecutarse mediante
un activador programado.

La disponibilidad del equipo local y los contenedores
es necesaria para ejecutar esta automatización.

---

## 📈 11. Resultados experimentales

Durante una ejecución documentada del proyecto
se obtuvieron los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Noticias analizadas | 27 |
| Riesgo crítico | 4 |
| Riesgo alto | 8 |
| Riesgo medio | 5 |
| Riesgo bajo | 10 |
| Noticias con severidad IA ≥ 90 | 13 |
| Fuentes RSS configuradas | 6 |
| Workflows desarrollados | 3 |
| Nodos n8n documentados | 33 |

Estos valores corresponden a una muestra de prueba
y no representan estadísticas acumuladas de producción.

### Hallazgos

Durante el análisis se identificaron:

- Diferencias entre reglas y clasificación de IA.
- Noticias poco relevantes que superaban determinados filtros.
- Recomendaciones generadas que requerían verificación.
- Problemas de deduplicación en las alertas de Telegram.

Estos resultados permiten identificar oportunidades
concretas de mejora.

---

## ⚠️ 12. Limitaciones conocidas

AEGIS es un prototipo funcional y no una plataforma
certificada de seguridad empresarial.

### Deduplicación de Telegram

Durante las pruebas se observaron mensajes repetidos.

Aunque se implementaron mecanismos de normalización
y deduplicación, su comportamiento todavía requiere
validación mediante ejecuciones repetidas.

### Calidad del análisis de IA

El modelo puede producir clasificaciones inconsistentes
o recomendaciones que necesiten revisión.

### Disponibilidad

El sistema utiliza infraestructura local.

Las ejecuciones automáticas dependen de la disponibilidad
de los servicios necesarios.

### Cobertura de fuentes

AEGIS analiza las fuentes RSS configuradas.

No pretende cubrir todas las amenazas existentes
ni sustituir plataformas especializadas de inteligencia.

### Evaluación pendiente

La precisión de las clasificaciones todavía debe
evaluarse formalmente mediante datos etiquetados.

---

## 🔐 13. Seguridad y privacidad

El proyecto utiliza:

- Inferencia de IA local.
- Credenciales administradas desde n8n.
- Autenticación OAuth2 para servicios de Google.
- Separación de workflows por responsabilidad.
- Referencias a fuentes originales.

Los archivos compartidos públicamente deben excluir:

- Tokens.
- Contraseñas.
- Secretos OAuth.
- Identificadores privados.
- Datos personales.
- Información sensible de configuración.

Los workflows publicados en este repositorio
deben revisarse y anonimizarse previamente.

---

## 🚀 14. Reproducción del proyecto

### Requisitos

- Docker Desktop o Docker Engine.
- n8n Community.
- Ollama.
- Modelo de lenguaje compatible.
- Gotenberg.
- Cuenta de Google con acceso a Sheets y Gmail.
- Credenciales OAuth2 configuradas.
- Bot de Telegram para las notificaciones.

### Configuración general

1. Preparar los servicios locales.
2. Importar los workflows de n8n.
3. Configurar las credenciales necesarias.
4. Seleccionar las fuentes RSS.
5. Configurar la hoja de Google Sheets.
6. Comprobar la conexión con Ollama.
7. Verificar la generación de PDF con Gotenberg.
8. Configurar los destinatarios autorizados.
9. Ejecutar pruebas controladas.
10. Publicar los workflows programados.

La reproducción exacta requiere adaptar credenciales,
identificadores y rutas al entorno de cada usuario.

---

## 🗂️ 15. Organización del repositorio

```text
AEGIS-Cyber-Threat-Intelligence/
│
├── README.md
│
├── workflows/
│   ├── aegis-main.json
│   ├── aegis-pdf-report.json
│   └── aegis-error-handler.json
│
├── docs/
│   ├── AEGIS_Informe_Tecnico.pdf
│   ├── architecture.md
│   ├── methodology.md
│   └── limitations.md
│
├── images/
│   ├── architecture.png
│   ├── dashboard.png
│   ├── pdf-report.png
│   └── workflow-main.png
│
└── examples/
    └── sample-output.json
```

Los archivos se incorporarán progresivamente,
después de revisar su contenido.

---

## 🛣️ 16. Próximas mejoras

- [ ] Validar definitivamente la deduplicación de Telegram.
- [ ] Evaluar la precisión de las clasificaciones de IA.
- [ ] Mejorar la identificación de empresas.
- [ ] Reducir noticias irrelevantes.
- [ ] Implementar controles adicionales de calidad.
- [ ] Validar la entrega programada de informes.
- [ ] Mejorar la observabilidad del workflow de reportes.
- [ ] Incorporar indicadores adicionales de amenazas.
- [ ] Evaluar alternativas de despliegue permanente.

---

## 👨‍💻 17. Autor

### Santiago Rodríguez Zaraza

Estudiante de Ciencia de Datos en el
Politécnico Grancolombiano y participante del
Bootcamp de Data Science de TripleTen.

Interesado en:

- Ciencia de Datos.
- Inteligencia Artificial.
- Ingeniería de Datos.
- Automatización.
- Machine Learning.
- Integración de sistemas.

**Proyecto diseñado y desarrollado como parte
de un portafolio profesional.**

---

## 📚 18. Documentación

La documentación técnica completa se encuentra en:

`docs/AEGIS_Informe_Tecnico.pdf`

Incluye:

- Arquitectura detallada.
- Explicación de los workflows.
- Metodología de clasificación.
- Resultados experimentales.
- Análisis crítico.
- Inventario de nodos.
- Limitaciones.
- Próximas mejoras.

---

## 📜 19. Créditos

AEGIS utiliza herramientas y servicios de terceros,
cuyas marcas pertenecen a sus respectivos titulares.

Las noticias utilizadas pertenecen a sus fuentes
originales y se incluyen con fines de análisis
y demostración técnica.

---

### 🛡️ AEGIS Cyber Threat Intelligence

**Transformando información de ciberseguridad en
inteligencia estructurada mediante automatización e IA local.**
