# 🌿 Infografía Web EPM — Análisis de Gobernanza ESG

**Entrega académica — ACA 2, 2026**  
Curso: *Gobernanza en la Transición Energética*  
Universidad CUN — Maestría en Transición Energética  
Docente: Boris Reina Romero  
Estudiante: Orlando Manuel Ospino Hernández

---

## 📋 Descripción

Sitio web de infografía interactiva de una sola página (single-page) sobre el **análisis de gobernanza corporativa y criterios ESG** de **EPM (Empresas Públicas de Medellín)**, la mayor empresa de servicios públicos de Colombia.

El sitio presenta datos, gráficos y estructuras de gobernanza de forma visual, dinámica y responsiva, siguiendo la identidad visual oficial de EPM.

---

## 🗂️ Estructura del proyecto

```
infografia/
├── index.html   # Archivo único — HTML, CSS y JavaScript embebidos
└── README.md    # Este archivo
```

> El proyecto es un único archivo HTML autocontenido, sin dependencias locales.  
> Las únicas referencias externas son CDNs de acceso público.

---

## 📐 Secciones de la infografía

| # | Sección | Contenido |
|---|---------|-----------|
| 1 | **Hero** | Tagline EPM + 3 contadores animados de métricas clave |
| 2 | **Perfil EPM** | Descripción de la empresa + diagrama de estructura de gobernanza |
| 3 | **Inventario ESG** | 5 documentos ESG publicados (2022–2025) |
| 4 | **Marcos ESG** | Gráfico radar: adopción de GRI, SASB, TCFD, ONU, OCDE, ODS |
| 5 | **Materialidad** | Matriz scatter: 11 temas materiales (financiero vs. impacto) |
| 6 | **ODS** | 8 Objetivos de Desarrollo Sostenible priorizados por EPM |
| 7 | **Ética** | 4 mecanismos anticorrupción |
| 8 | **Métricas** | Dashboard con 6 indicadores financieros y sociales clave |
| 9 | **Footer** | Datos académicos y declaración de uso de IA |

---

## 🎨 Guía de identidad visual

| Token | Color | Uso |
|-------|-------|-----|
| Verde EPM | `#00A650` | Encabezados, valores, énfasis principal |
| Verde claro | `#72C02C` | Hover, acentos secundarios |
| Carbón | `#2C2C2C` | Nav, Hero, Ética cards, Footer |
| Blanco | `#FFFFFF` | Fondos de tarjetas |
| Gris claro | `#F5F5F5` | Fondo de secciones alternas |

Tipografía: **Inter** (Google Fonts)

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Versión / CDN | Propósito |
|------------|---------------|-----------|
| HTML5 | — | Estructura |
| CSS3 | — | Estilos, animaciones, responsividad |
| JavaScript (ES6+) | — | Interactividad, contadores, observers |
| **Chart.js** | CDN (`cdn.jsdelivr.net`) | Gráfico radar y matriz de materialidad |
| **Inter** | Google Fonts CDN | Tipografía corporativa |

---

## ✨ Funcionalidades interactivas

- **Contadores animados** — los 3 valores del Hero suben desde 0 con curva ease-out cúbica al cargar
- **Barra de progreso de scroll** — indicador verde de 3px debajo del nav
- **Nav activo** — el ítem del menú correspondiente a la sección visible se resalta automáticamente
- **Fade-in en scroll** — cada sección aparece con animación al entrar en la pantalla (Intersection Observer)
- **Smooth scroll** — navegación fluida al hacer clic en los links del nav
- **Hover effects** — microinteracciones en todas las tarjetas, nodos y contenedores de gráficos

---

## 🚀 Cómo usar

### Abrir localmente

Simplemente abre el archivo `index.html` en cualquier navegador moderno:

```bash
open index.html   # macOS
```

No requiere servidor local ni instalación de dependencias.

### Publicar en GitHub Pages

1. Sube el repositorio a GitHub
2. Ve a **Settings → Pages**
3. Selecciona la rama `main` y directorio raíz `/`
4. El sitio estará disponible en: `https://<usuario>.github.io/<repositorio>/`

---

## 📚 Fuentes de datos

- EPM. *Informe de Gestión y Sostenibilidad 2024*
- EPM. *Informe Anual de Gobierno Corporativo 2024*
- EPM. *Estrategia Climática TCFD 2024*
- EPM. *Código de Gobierno Corporativo* (versión actualizada 2025)
- GRI Standards 2021
- TCFD Recommendations 2023
- ONU – Agenda 2030 para el Desarrollo Sostenible

---

## 🤖 Declaración de uso de IA

Este trabajo fue elaborado con apoyo de herramientas de inteligencia artificial (**Claude**, **Perplexity**) como asistentes de investigación y redacción, bajo la supervisión y criterio académico del estudiante.

---

## 📬 Contacto

**Orlando Manuel Ospino Hernández**  
✉️ orlando.ospino@cun.edu.co  
🎓 CUN — Gobernanza en la Transición Energética, ACA 2 — 2026
