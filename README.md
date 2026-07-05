# 🛰️ SATELLITE-TRACK v2.4

**Plataforma inteligente de mantenimiento predictivo para transporte de personal minero.**

> Prototipo funcional de software empresarial — nivel comercial.  
> Inspirado en SAP Fiori Dark · IBM Maximo · Microsoft Dynamics · Siemens Fleet.

---

## 🚀 Demo en vivo

**[▶ Abrir aplicación](https://TU-USUARIO.github.io/satellite-track/)**

> Reemplaza `TU-USUARIO` con tu nombre de usuario de GitHub después del despliegue.

---

## 📸 Capturas

| Dashboard Principal | Consola Prescriptiva | Reconfiguración |
|---|---|---|
| Monitoreo de flota en tiempo real con KPIs, tabla de activos, gráfico RUL y feed de eventos | Diagnóstico LSTM detallado con timeline de intervención y orquestación logística | Validación de prioridad por coordinador con justificación para auditoría ERP |

---

## ✨ Características

- **Dashboard de flota en tiempo real** — tabla de vehículos ordenada por prioridad, KPIs dinámicos, gráfico RUL sincronizado y feed de eventos prescriptivos
- **Consola de Control Prescriptivo** — análisis LSTM con 94.2% de accuracy, timeline de intervención, orquestación de taller y almacén vía API ERP SAP
- **Reconfiguración de Prioridad Operativa** — selección P1/P2/P3 con sugerencia de IA, justificación obligatoria para auditoría ERP
- **Consola de Telemetría Simulada** — inyección de señales en tiempo real con 8 códigos de error predefinidos (OBD-II) y soporte para códigos personalizados
- **Navegación SPA** — transiciones suaves sin recarga de página
- **Toast de confirmación** — apertura de Orden de Trabajo con número generado dinámicamente

---

## 🛠️ Stack Tecnológico

| Tecnología | Uso |
|---|---|
| HTML5 + CSS3 + JavaScript ES6+ | Base de la aplicación |
| [Inter](https://fonts.google.com/specimen/Inter) | Tipografía de UI |
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | Valores numéricos, IDs, códigos |
| [Tabler Icons](https://tabler.io/icons) v3.7.0 | Iconografía |
| CSS Custom Properties | Sistema de tokens de diseño |
| CSS Animations + Transitions | Microanimaciones |

> **Sin frameworks, sin bundler, sin dependencias npm.** Un solo archivo HTML portable.

---

## 📂 Estructura del Repositorio

```
satellite-track/
├── index.html          # Aplicación completa autocontenida
├── README.md           # Este archivo
├── CONTEXT.md          # Contexto técnico completo del proyecto
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions — deploy automático a Pages
```

---

## ⚡ Instalación y uso local

No requiere instalación. Solo abre el archivo en tu navegador:

```bash
# Opción 1 — Doble clic en el archivo
open index.html

# Opción 2 — Servidor local con Python
python3 -m http.server 8080
# Luego abre http://localhost:8080

# Opción 3 — Servidor local con Node.js
npx serve .
# Luego abre http://localhost:3000
```

> Requiere conexión a internet solo para cargar las fuentes tipográficas y los íconos desde CDN (Google Fonts + Tabler Icons).

---

## 🌐 Deploy en GitHub Pages

### Automático (recomendado)

El repositorio incluye un workflow de GitHub Actions que despliega automáticamente en cada push a `main`.

1. Ve a **Settings → Pages**
2. En **Source** selecciona **GitHub Actions**
3. Haz push a `main` — el deploy ocurre en ~30 segundos

### Manual

1. Ve a **Settings → Pages**
2. En **Source** selecciona **Deploy from a branch**
3. Selecciona la rama `main` y la carpeta `/ (root)`
4. Guarda — estará disponible en `https://TU-USUARIO.github.io/satellite-track/`

---

## 🖥️ Flujo de la Aplicación

```
Dashboard Principal
    ↓  [clic en "Ver" de BUS-089]
Consola de Control Prescriptivo
    ↓  [clic en "Ejecutar Desvío y Aperturar OT"]
Reconfiguración de Prioridad Operativa
    ↓  [clic en "Aplicar Cambio y Reordenar"]
Toast — OT creada correctamente
    ↓  [auto-retorno en 3s]
Dashboard — BUS-089 actualizado como PROGRAMADO
```

---

## 🔬 Consola de Telemetría

Abre el panel lateral con el botón **"Consola Telemetría"** (barra lateral o botón flotante) para simular señales entrantes:

| Campo | Descripción |
|---|---|
| Unidad | Selecciona una unidad existente o crea una nueva |
| Código de error | 8 códigos OBD-II predefinidos o código personalizado |
| Severidad | CRÍTICO / ALERTA / ESTABLE (auto-ajusta RUL y prioridad) |
| RUL (horas) | Vida útil restante estimada |
| Prioridad | P1 / P2 / P3 |
| Ruta | Itinerario del vehículo |

Al enviar la señal, el dashboard se actualiza en tiempo real: tabla, gráfico RUL, KPIs, estado de flota y feed de eventos.

---

## 📋 Roadmap

- [ ] Pantalla Inventario ERP
- [ ] Pantalla Gestión Taller
- [ ] Pantalla Reportes Analíticos
- [ ] Simulación automática de degradación RUL
- [ ] Exportación de OT a PDF
- [ ] Modo offline completo (fuentes incrustadas)
- [ ] Responsive mobile

---

## 📄 Licencia

MIT — libre para uso, modificación y distribución.

---

*Desarrollado con Claude Sonnet 4.6 · 2026*
