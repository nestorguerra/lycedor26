# 🩺 RehabTrack — Seguimiento Inteligente del Dolor

<p align="center">
  <img src="docs/banner.svg" alt="RehabTrack Banner" width="100%">
</p>

<p align="center">
  <strong>Aplicación web móvil para el seguimiento y manejo del dolor en pacientes de rehabilitación.</strong>
</p>

<p align="center">
  <a href="#características">Características</a> •
  <a href="#demo">Demo</a> •
  <a href="#instalación">Instalación</a> •
  <a href="#uso">Uso</a> •
  <a href="#tecnología">Tecnología</a> •
  <a href="#roadmap">Roadmap</a> •
  <a href="#licencia">Licencia</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/mobile--first-✓-success?style=flat-square" alt="Mobile First">
  <img src="https://img.shields.io/badge/PWA-ready-orange?style=flat-square" alt="PWA Ready">
</p>

---

## 🎯 ¿Qué es RehabTrack?

RehabTrack es una aplicación web progresiva (PWA) diseñada para mejorar la comunicación entre **pacientes en rehabilitación** y sus **profesionales sanitarios**, centrándose en el seguimiento objetivo del dolor y la adherencia al tratamiento.

### El problema que resuelve

- **Pacientes** que olvidan registrar su dolor o no saben comunicar su evolución
- **Médicos** que carecen de datos objetivos entre consultas
- **Falta de visibilidad** en adherencia a medicación y ejercicios
- **Alertas tardías** cuando el dolor se descontrola

---

## ✨ Características

### 👤 Vista Paciente

| Función | Descripción |
|---------|-------------|
| **Registro de dolor** | Escala visual analógica (EVA) 0-10 con slider interactivo |
| **Mapa corporal** | 9 zonas anatómicas seleccionables |
| **Tipo de dolor** | 8 categorías (punzante, ardor, eléctrico, sordo, etc.) |
| **Estado anímico** | Seguimiento emocional diario |
| **Medicación** | Tracker de tomas con porcentaje de adherencia |
| **Ejercicios** | Programa de rehabilitación con estado de completitud |
| **Gráficas** | Evolución semanal + patrones por hora del día |
| **Notas** | Campo libre para contexto adicional al profesional |

### 👨‍⚕️ Vista Profesional

| Función | Descripción |
|---------|-------------|
| **Panel de alertas** | Notificaciones automáticas por dolor severo o abandono |
| **Lista de pacientes** | Con badges de estado (alerta/vigilar/estable) |
| **Ficha detallada** | Tendencias, timeline, medicación y adherencia por paciente |
| **Notas clínicas** | Editor integrado con historial de notas |
| **Analítica global** | Distribución de dolor, ranking de adherencia |
| **Exportación** | Informes PDF y datos CSV |

---

## 🚀 Demo

### Demo en vivo

Puedes probar la app directamente abriendo `index.html` en cualquier navegador o desplegándola con GitHub Pages.

**URL GitHub Pages:** `https://[tu-usuario].github.io/rehabtrack/`

### Capturas

La app incluye:
- **Splash screen** animado
- **Selector de rol** (Paciente / Profesional)
- **Navegación por tabs** con transiciones suaves
- **Cambio de rol** instantáneo desde el header

---

## 📦 Instalación

### Opción 1: Abrir directamente

```bash
# Clonar el repositorio
git clone https://github.com/[tu-usuario]/rehabtrack.git

# Abrir en navegador
open rehabtrack/index.html
```

### Opción 2: Servidor local

```bash
# Con Python
cd rehabtrack
python3 -m http.server 8080

# Con Node.js
npx serve .

# Con PHP
php -S localhost:8080
```

Accede a `http://localhost:8080`

### Opción 3: GitHub Pages

1. Ve a **Settings** → **Pages** en tu repositorio
2. En **Source**, selecciona `main` branch y `/ (root)`
3. Tu app estará disponible en `https://[tu-usuario].github.io/rehabtrack/`

---

## 📱 Uso

### Como paciente

1. Selecciona **"Soy Paciente"** en la pantalla inicial
2. **Registra tu dolor** deslizando el slider
3. **Selecciona la zona** anatómica afectada
4. **Indica el tipo** de dolor que sientes
5. **Marca tu estado anímico** del día
6. **Añade notas** si quieres dar contexto
7. Pulsa **"Registrar entrada de dolor"**
8. Consulta tu **progreso** en la pestaña correspondiente
9. Marca las **medicaciones** tomadas y **ejercicios** completados

### Como profesional

1. Selecciona **"Soy Profesional"** en la pantalla inicial
2. Revisa las **alertas activas** del día
3. Consulta la **lista de pacientes** con su estado
4. Entra en la **ficha detallada** de cada paciente
5. Revisa **tendencias**, **timeline** y **adherencia**
6. Añade **notas clínicas** relevantes
7. Consulta la **analítica global** de tu cartera

---

## 🛠️ Tecnología

```
RehabTrack
├── HTML5 semántico
├── CSS3 (Custom Properties, Flexbox, Grid)
├── JavaScript Vanilla (ES6+)
├── Diseño Mobile-First (max-width: 430px)
├── Animaciones CSS + SVG
└── Zero dependencies (sin frameworks)
```

### Decisiones técnicas

- **Zero dependencies**: Sin React, Vue ni Angular. Máxima portabilidad y rendimiento.
- **Single file**: Todo en un `index.html` para facilitar despliegue.
- **Mobile-first**: Optimizado para móvil con `max-width: 430px`.
- **Tipografía premium**: Plus Jakarta Sans + DM Serif Display (Google Fonts).
- **Accesibilidad**: Contraste adecuado, tamaños de toque mínimos de 44px.

---

## 🗺️ Roadmap

### v1.0 — MVP ✅
- [x] Registro de dolor con EVA
- [x] Mapa corporal interactivo
- [x] Tipos de dolor
- [x] Seguimiento anímico
- [x] Tracker de medicación
- [x] Programa de ejercicios
- [x] Vista profesional con alertas
- [x] Ficha detallada de paciente
- [x] Gráficas de evolución

### v1.1 — Persistencia
- [ ] LocalStorage para datos de paciente
- [ ] Service Worker para modo offline (PWA)
- [ ] Exportación real a PDF

### v1.2 — Backend
- [ ] API REST (Node.js / Python)
- [ ] Base de datos (PostgreSQL / Firebase)
- [ ] Autenticación de usuarios
- [ ] Push notifications

### v2.0 — Inteligencia
- [ ] Predicción de crisis de dolor con ML
- [ ] Recomendaciones automáticas de tratamiento
- [ ] Integración con wearables (Apple Watch, Fitbit)
- [ ] Integración con historia clínica electrónica

---

## 📂 Estructura del proyecto

```
rehabtrack/
├── index.html          # Aplicación principal (SPA)
├── README.md           # Este archivo
├── LICENSE             # Licencia MIT
├── .gitignore          # Archivos excluidos de Git
├── CONTRIBUTING.md     # Guía de contribución
├── CHANGELOG.md        # Historial de cambios
└── docs/
    └── banner.svg      # Banner del README
```

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor, lee [CONTRIBUTING.md](CONTRIBUTING.md) antes de enviar un Pull Request.

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

---

## 👨‍💻 Autor

**NCompany** — Consultoría de IA e Innovación

- Web: [nestorguerra.com](https://nestorguerra.com)
- Email: nestor@ncompany.es

---

<p align="center">
  Hecho con ❤️ para mejorar la vida de pacientes en rehabilitación
</p>
