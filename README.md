# Applied Data Science Portfolio

> **Jose Lopez Pino** | Industrial Engineer → Data Scientist | Business Focus
> 🌍 Open to remote opportunities and relocation | Based in Chile 🇨🇱

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/ML-Scikit--Learn%20%7C%20XGBoost-F7931E?logo=scikitlearn&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-CRISP--DM%20%2B%20Lean-2E86AB)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## About

My Industrial Engineering background taught me one thing before data science did:
**start with the business problem, not the data.**

This portfolio applies that principle end-to-end — from problem framing to
deployment-ready ML systems. Every project follows a CRISP-DM + Lean structure,
filtered by one question at every phase: *does this analysis support a real
business decision?*

> 🎓 Bootcamp work: [bootcamp-data-science-portfolio](https://github.com/joselopezp/bootcamp-data-science-portfolio)

---

## 🚀 Featured Project

### [Fraud Detection System](projects/fraud-detection/) · FinTech · ✅ Complete

**Decision supported:** at what threshold should a transaction be flagged as fraudulent,
given that missing fraud costs 20x more than blocking a legitimate customer?

The project reframes fraud detection as a **cost minimization problem**, not a
classification problem — because a model that flags nothing scores 99.83% accuracy
and catches zero fraud.

| Metric | Naive baseline | This system |
|---|---|---|
| Fraud caught | 0 of 71 (0%) | **58 of 71 (81.7%)** |
| Expected Loss | USD 21,300 | **USD 4,320 (−79.7%)** |
| Legitimate blocked | 0 | 28 (reviewable manually) |

**Model:** Random Forest + `class_weight='balanced'` · calibrated threshold t\* = 0.0414
**Test set:** 42,721 transactions · 71 fraud cases (0.17% rate)
**Techniques:** cost-based threshold calibration · AUC-PR · Expected Loss · 9-model leaderboard

Two of four targets were not met (AUC-PR 0.7861 vs 0.85 · precision 0.6744 vs 0.70)
and both are documented with their cause in the executive summary rather than hidden.
Cost parameters are assumed values, not real institutional loss records — the
recommendation states this as the first calibration step before deployment.

📄 [Executive Summary (EN)](projects/fraud-detection/reports/executive_summary_EN.md) ·
[Resumen Ejecutivo (ES)](projects/fraud-detection/reports/executive_summary_ES.md) ·
6 notebooks covering the full CRISP-DM cycle

---

## 📂 Repository Structure

```
applied-data-science-portfolio/
├── projects/      ← End-to-end ML projects (CRISP-DM + Lean)
│   └── fraud-detection/
│       ├── notebooks/   ← 01 business → 06 deployment
│       ├── reports/     ← Executive summaries + figures
│       └── src/
└── requirements.txt
```

Each project starts with a Problem Statement Canvas, not a dataset, and ends with a
business-readable conclusion — not a metric.

---

## 🗺 Roadmap

This portfolio is built as a system, not a folder. What's coming, and in what order:

| Next | Focus | Status |
|---|---|---|
| Cost recalibration (fraud-detection) | Derive `cost_fn` from real transaction amounts instead of assumed values | 🔜 Next |
| IPSA Volatility ML | GJR-GARCH + ML benchmark on Chilean equity market — extends my thesis work | 🔜 Planned |
| `apps/` | Streamlit tools built on project outputs, for business stakeholders | 🔜 Planned |
| `cases/` | Consulting-style business cases — one decision, backed by data | 🔜 Planned |

Nothing is listed here as done until it is.

---

## 🛠 Tech Stack

**ML & Modeling**
Python · Scikit-learn · XGBoost · Statsmodels · SciPy · Imbalanced-learn

**Data & Visualization**
Pandas · NumPy · Matplotlib · Seaborn · Plotly

**Apps & Deployment**
Streamlit · Joblib · Git · GitHub

**Big Data & Cloud** *(bootcamp foundation)*
PySpark · Spark SQL · AWS EMR Serverless

**Methodology**
CRISP-DM · Lean · Problem Statement Canvas · Business-first framing

---

## 🧭 Methodology: CRISP-DM + Lean

Projects follow CRISP-DM as the primary structure — not because it was taught,
but because it forces the right question first: *what business decision does this support?*

Lean principles eliminate waste at every phase:
- No exhaustive EDA — only what informs the decision
- No over-engineered models — simplest model that solves the problem
- No technical-only output — every project ends with a business-readable conclusion

The analytical chain always runs:

```
Business Problem → Decision to Support → Data → Model → Business Impact
```

> Projects that start at "model" look junior.
> Projects that start at "business problem" look senior.

---

## Author

**Jose Lopez Pino**
Industrial Engineer → Data Scientist | Business Focus

Industrial Engineering in Chile is a 5.5-year professional degree that combines
business disciplines — strategy, finance, marketing, economics, operations and
technology management — with rigorous quantitative training in statistics,
probability, optimization, linear algebra and operations research.

That foundation built one thing above all: structured analytical thinking aimed
at real decisions, not academic exercises.

My thesis tested it early. I built a GJR-GARCH model to forecast the volatility of
IPSA stocks (Santiago Stock Exchange) — applying statistical rigor to real financial
markets before data science was part of my vocabulary.

[![GitHub](https://img.shields.io/badge/GitHub-joselopezp-181717?style=flat&logo=github)](https://github.com/joselopezp)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jose--lopez--pino-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/jose-lopez-pino/)
[![Bootcamp](https://img.shields.io/badge/Bootcamp-Portfolio-4CAF50?style=flat&logo=github)](https://github.com/joselopezp/bootcamp-data-science-portfolio)

📧 jose.lopez.pino@gmail.com

[🇪🇸 Versión en Español](#portafolio-de-ciencia-de-datos-aplicada)

---

## License

This portfolio is licensed under the [MIT License](LICENSE).

© 2026 Jose Lopez Pino

---
---

# Portafolio de Ciencia de Datos Aplicada

> **Jose Lopez Pino** | Ingeniero Civil Industrial → Científico de Datos | Enfoque en Negocios
> 🌍 Disponible para oportunidades remotas y reubicación | Basado en Chile 🇨🇱

---

## Acerca de

Mi formación en Ingeniería Civil Industrial me enseñó algo antes que la ciencia de datos:
partir del problema de negocio, no de los datos.

Este portafolio aplica ese principio de extremo a extremo, desde el encuadre del problema
hasta sistemas de machine learning listos para despliegue. Cada proyecto sigue un enfoque
CRISP-DM + Lean, guiado por una pregunta constante en cada fase:
*¿este análisis habilita una decisión de negocio real?*

> 🎓 Trabajo del bootcamp: [bootcamp-data-science-portfolio](https://github.com/joselopezp/bootcamp-data-science-portfolio)

---

## 🚀 Proyecto Destacado

### [Sistema de Detección de Fraude](projects/fraud-detection/) · FinTech · ✅ Completo

**Decisión que apoya:** ¿en qué umbral debe marcarse una transacción como fraudulenta,
si no detectar fraude cuesta 20 veces más que bloquear a un cliente legítimo?

El proyecto reencuadra la detección de fraude como un **problema de minimización de costo**,
no de clasificación — porque un modelo que no marca nada obtiene 99.83% de accuracy
y detecta cero fraude.

| Métrica | Línea base ingenua | Este sistema |
|---|---|---|
| Fraude detectado | 0 de 71 (0%) | **58 de 71 (81.7%)** |
| Expected Loss | USD 21,300 | **USD 4,320 (−79.7%)** |
| Legítimas bloqueadas | 0 | 28 (revisables manualmente) |

**Modelo:** Random Forest + `class_weight='balanced'` · umbral calibrado t\* = 0.0414
**Set de prueba:** 42,721 transacciones · 71 casos de fraude (tasa 0.17%)
**Técnicas:** calibración de umbral por costo · AUC-PR · Expected Loss · leaderboard de 9 modelos

Dos de cuatro objetivos no se cumplieron (AUC-PR 0.7861 vs 0.85 · precision 0.6744 vs 0.70)
y ambos están documentados con su causa en el resumen ejecutivo, no ocultos.
Los parámetros de costo son valores asumidos, no registros reales de pérdida — la
recomendación lo declara como primer paso de calibración antes de desplegar.

📄 [Executive Summary (EN)](projects/fraud-detection/reports/executive_summary_EN.md) ·
[Resumen Ejecutivo (ES)](projects/fraud-detection/reports/executive_summary_ES.md) ·
6 notebooks que cubren el ciclo CRISP-DM completo

---

## 📂 Estructura del Repositorio

```
applied-data-science-portfolio/
├── projects/      ← Proyectos ML end-to-end (CRISP-DM + Lean)
│   └── fraud-detection/
│       ├── notebooks/   ← 01 negocio → 06 despliegue
│       ├── reports/     ← Resúmenes ejecutivos + figuras
│       └── src/
└── requirements.txt
```

Cada proyecto parte de un Problem Statement Canvas, no de un dataset, y termina con una
conclusión legible para el negocio — no con una métrica.

---

## 🗺 Roadmap

Este portafolio está construido como un sistema, no como una carpeta. Lo que viene, y en qué orden:

| Siguiente | Foco | Estado |
|---|---|---|
| Recalibración de costos (fraud-detection) | Derivar `cost_fn` de montos reales de transacción en vez de valores asumidos | 🔜 Próximo |
| IPSA Volatility ML | GJR-GARCH + benchmark ML sobre el mercado accionario chileno — extiende mi Memoria de Título | 🔜 Planificado |
| `apps/` | Herramientas Streamlit sobre los outputs de los proyectos, para stakeholders de negocio | 🔜 Planificado |
| `cases/` | Casos de negocio estilo consulting — una decisión, respaldada por datos | 🔜 Planificado |

Nada aparece aquí como terminado hasta que lo esté.

---

## 🛠 Stack Tecnológico

**ML y Modelado**
Python · Scikit-learn · XGBoost · Statsmodels · SciPy · Imbalanced-learn

**Datos y Visualización**
Pandas · NumPy · Matplotlib · Seaborn · Plotly

**Apps y Despliegue**
Streamlit · Joblib · Git · GitHub

**Big Data y Cloud** *(base del bootcamp)*
PySpark · Spark SQL · AWS EMR Serverless

**Metodología**
CRISP-DM · Lean · Problem Statement Canvas · Enfoque business-first

---

## 🧭 Metodología: CRISP-DM + Lean

Los proyectos siguen CRISP-DM como estructura principal — no porque fue enseñado, sino
porque fuerza la pregunta correcta primero: *¿qué decisión de negocio apoya este análisis?*

Los principios Lean eliminan el desperdicio en cada fase:
- Sin EDA exhaustivo — solo lo que informa la decisión
- Sin modelos sobreingeniados — el modelo más simple que resuelve el problema
- Sin output solo técnico — cada proyecto termina con una conclusión legible para el negocio

La cadena analítica siempre corre:

```
Problema de Negocio → Decisión a Apoyar → Datos → Modelo → Impacto de Negocio
```

> Los proyectos que parten del "modelo" se ven junior.
> Los proyectos que parten del "problema de negocio" se ven senior.

---

## Autor

**Jose Lopez Pino**
Ingeniero Civil Industrial → Científico de Datos | Enfoque en Negocios

La Ingeniería Civil Industrial en Chile es una carrera profesional de 5,5 años que combina
disciplinas de negocio — estrategia, finanzas, marketing, economía, operaciones y gestión
tecnológica — con una rigurosa formación cuantitativa en estadística, probabilidad,
optimización, álgebra lineal e investigación de operaciones.

Esa base desarrolló principalmente una cosa: un pensamiento analítico estructurado,
enfocado en decisiones reales, no en ejercicios académicos.

Mi Memoria de Título lo puso a prueba temprano. Construí un modelo GJR-GARCH para pronosticar
la volatilidad de acciones del IPSA (Bolsa de Santiago) — aplicando rigor estadístico a
mercados financieros reales antes de que Ciencia de Datos fuera parte de mi vocabulario.

[![GitHub](https://img.shields.io/badge/GitHub-joselopezp-181717?style=flat&logo=github)](https://github.com/joselopezp)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jose--lopez--pino-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/jose-lopez-pino/)
[![Bootcamp](https://img.shields.io/badge/Bootcamp-Portfolio-4CAF50?style=flat&logo=github)](https://github.com/joselopezp/bootcamp-data-science-portfolio)

📧 jose.lopez.pino@gmail.com

---

## Licencia

Este portafolio está licenciado bajo la [Licencia MIT](LICENSE).

© 2026 Jose Lopez Pino
