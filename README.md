# 🧠 Compulsive Use Detector

> Algoritmo de IA para identificar patrones de uso compulsivo digital y sugerir descansos proactivos — antes de que el usuario se convierta en víctima del hábito.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude AI](https://img.shields.io/badge/Powered%20by-Claude%20AI-orange)](https://anthropic.com)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)

## ✨ Características

- **Evaluación adaptativa por preguntas** — El algoritmo evalúa dinámicamente patrones de uso a través de preguntas contextuales
- **Detección proactiva** — Identifica señales de alerta ANTES de que el uso se vuelva problemático
- **Score de riesgo en tiempo real** — Calcula un índice de compulsividad multidimensional
- **Recomendaciones personalizadas** — Sugiere descansos y ajustes según el perfil del usuario
- **Sin dependencias de backend** — Funciona 100% en el navegador
- **Powered by Claude AI** — Análisis inteligente y conversacional de patrones

## 🚀 Demo rápido

Abre `index.html` directamente en tu navegador — no requiere servidor.

```bash
git clone https://github.com/TU_USUARIO/compulsive-use-detector.git
cd compulsive-use-detector
open index.html  # macOS
# o
xdg-open index.html  # Linux
# o simplemente arrastra el archivo al navegador
```

## 🧩 Cómo funciona el algoritmo

### Dimensiones evaluadas

| Dimensión | Descripción | Peso |
|-----------|-------------|------|
| **Temporal** | Horas de uso, pérdida de noción del tiempo | 25% |
| **Conductual** | Comprobación compulsiva, uso sin propósito | 25% |
| **Emocional** | Ansiedad al desconectarse, estado de ánimo ligado al uso | 20% |
| **Social** | Impacto en relaciones, preferencia digital sobre presencial | 15% |
| **Fisiológico** | Sueño alterado, síntomas físicos | 15% |

### Niveles de riesgo

```
0-25   → 🟢 SALUDABLE     — Uso consciente y equilibrado
26-50  → 🟡 MODERADO      — Algunos patrones a observar
51-75  → 🟠 PREOCUPANTE   — Se recomiendan ajustes activos
76-100 → 🔴 CRÍTICO       — Intervención necesaria
```

### Flujo del algoritmo

```
Inicio
  ↓
Preguntas de evaluación por dimensión
  ↓
Cálculo de score ponderado
  ↓
¿Score > umbral de alerta temprana?
  ├─ SÍ → Intervención proactiva + recomendaciones
  └─ NO → Continúa evaluación
  ↓
Análisis conversacional con Claude AI
  ↓
Plan de descanso personalizado
```

## 📁 Estructura del proyecto

```
compulsive-use-detector/
├── index.html          # Aplicación principal (todo en un archivo)
├── README.md           # Este archivo
├── LICENSE             # MIT License
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Pages auto-deploy
```

## 🔧 Configuración de la API

La app usa la API de Anthropic. Para producción, configura tu clave:

1. Obtén tu API key en [console.anthropic.com](https://console.anthropic.com)
2. En `index.html`, busca la variable `API_KEY` y reemplaza el valor
3. **⚠️ Nunca subas tu API key al repositorio público** — usa variables de entorno o un backend proxy

## 🌐 Deploy en GitHub Pages

1. Sube el repositorio a GitHub
2. Ve a **Settings → Pages**
3. Selecciona la rama `main` y carpeta `/ (root)`
4. ¡Listo! Tu app estará en `https://TU_USUARIO.github.io/compulsive-use-detector`

O usa el workflow incluido en `.github/workflows/deploy.yml` para deploy automático.

## 📊 Algoritmo de preguntas adaptativas

El sistema ajusta las preguntas según las respuestas previas:

- Si detecta **alto uso temporal** → profundiza en consecuencias fisiológicas
- Si detecta **ansiedad por desconexión** → evalúa dependencia emocional
- Si detecta **uso nocturno** → prioriza recomendaciones de higiene del sueño
- Si el riesgo es bajo → termina antes para no generar fatiga de evaluación

## 🤝 Contribuir

1. Fork del repositorio
2. Crea tu branch: `git checkout -b feature/nueva-dimension`
3. Commit: `git commit -m 'Add: nueva dimensión de evaluación'`
4. Push: `git push origin feature/nueva-dimension`
5. Abre un Pull Request

## 📄 Licencia

MIT — libre para usar, modificar y distribuir.

---

*Desarrollado con ❤️ para el bienestar digital*
