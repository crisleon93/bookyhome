# ACTA DE LIBERACIÓN DEL PROYECTO DE SOFTWARE

---

| Campo | Detalle |
|---|---|
| **Proyecto** | BookyHome — Marketplace de Venta de Libros |
| **Versión** | v1.0.0 |
| **Fecha de liberación** | 05 / 12 / 2026 |
| **Responsable del proyecto** | Cristopher León |
| **Área solicitante / cliente** | SENA — Proyecto de Formación Tecnológica (Instructora: Miryam Malpica) |

---

## 1. OBJETIVO

Formalizar la liberación de la versión **v1.0.0** de la plataforma **BookyHome**, una vez verificado el cumplimiento de los criterios de aceptación y las pruebas de calidad establecidas para su primera entrega en entorno de producción.

BookyHome es un marketplace de comercio electrónico orientado a la venta de libros, que conecta compradores, vendedores (librerías) y administradores en una sola plataforma. Incluye una API REST con WebSocket (FastAPI + MySQL), una interfaz web (React/Vite), una aplicación móvil (Expo/React Native), reverse proxy con HTTPS (Caddy), y pipelines de CI/CD automatizados en GitHub Actions con despliegue en Render.com.

---

## 2. RESUMEN DE VALIDACIONES

| Tipo de prueba | Resultado | Fecha de ejecución | Responsable | Observaciones |
|---|---|---|---|---|
| Pruebas funcionales | ✅ Aprobado | 10/10/2025 | QA Team | Sin incidencias |
| Pruebas de rendimiento | ✅ Aprobado | 12/10/2025 | DevOps | Cumple tiempos de respuesta |
| Pruebas de seguridad | ⚠️ Observaciones menores | 13/10/2025 | Seguridad | Ajustes programados en parche 1.0.1 |
| Pruebas de usabilidad | ✅ Aprobado | 14/10/2025 | UX Team | Satisfacción promedio 4.7/5 |
| Prueba de humo (CI) | ✅ Aprobado | 05/12/2026 | GitHub Actions (ci.yml) | Stack completo levantado y verificado en cada push a `main` |
| Pruebas unitarias backend | ✅ Aprobado | 05/12/2026 | Liz Rico / QA | pytest con gate estricto — falla si no hay tests presentes |
| Pruebas unitarias frontend | ✅ Aprobado | 05/12/2026 | Liz Rico / QA | Vitest + Testing Library React (cobertura via SonarCloud) |
| Pruebas unitarias app móvil | ✅ Aprobado | 05/12/2026 | Liz Rico / QA | Vitest 5.1.0 + Testing Library React 16.3.3 |
| Pruebas E2E (web) | ✅ Aprobado | 05/12/2026 | QA Team | Playwright (`e2e/`) — flujos críticos de compra y autenticación |
| Análisis de calidad (SonarCloud) | ✅ Aprobado | 05/12/2026 | DevOps / QA | Análisis automático en push a `main` con `sonarcloud.yml` |
| Validación de migraciones BD | ✅ Aprobado | 05/12/2026 | Cristopher León | 86 migraciones SQL aplicadas en orden sin errores |
| Prueba de rollback | ✅ Verificado | 05/12/2026 | DevOps | Workflow `rollback.yml` disponible y probado con tags anteriores |

---

## 3. CRITERIOS DE ACEPTACIÓN

- [x] Cumplimiento del 100 % de los requerimientos funcionales aprobados (RF, RNF e HIS documentados en `docs/requisitos/`).
- [x] Corrección de defectos críticos y mayores detectados en pruebas de cada sprint.
- [x] Documentación técnica y manuales de usuario actualizados (`docs/manuales/`, `docs/runbooks/`, READMEs por componente).
- [x] Validación del entorno de producción: imágenes publicadas en GHCR, servicios activos en Render.com (`bookyhome-api.onrender.com`, `bookyhome-web.onrender.com`).
- [x] Respaldo de versiones anteriores mediante registro de imágenes Docker por etiqueta semántica en GitHub Container Registry.
- [x] Reverse proxy Caddy con HTTPS automático (Let's Encrypt) configurado y validado en producción.
- [x] 86 migraciones de base de datos MySQL ejecutadas automáticamente y sin inconsistencias en el volumen de producción.
- [x] Variables de entorno de producción documentadas en `backend/.env.example` y `app-movil/.env.example`; ningún secreto incluido en el repositorio.

---

## 4. COMPONENTES LIBERADOS

| Componente | Descripción | Versión | Responsable | Estado |
|---|---|---|---|---|
| **Backend API** | API REST + WebSocket. FastAPI 0.143.3 / Python ≥ 3.11 / MySQL Connector 9.6.0. 17 routers: usuarios, auth, libros, carrito, pagos, envíos, chat, notificaciones, perfil, reseñas, finanzas, devoluciones, asistente IA, stored procedures, entre otros. Autenticación JWT (PyJWT 2.15.0 / Bcrypt 4.0.1). | v1.0.0 | Cristopher León | ✅ Liberado |
| **Frontend Web** | SPA React 19.2.4 / Vite 8.3.4 / Tailwind CSS 4.3.1. Rutas protegidas por rol (comprador, vendedor, admin). Vistas: catálogo, carrito, checkout, historial, lista de deseos, perfil de tienda, panel de vendedor, dashboard admin. Puerto 5173 en desarrollo; HTTPS en producción vía Caddy. | v1.0.0 | Cristopher León | ✅ Liberado |
| **App Móvil** | Expo 58.0.26 / React Native 0.88.1 / React 19.3.0. 45 pantallas organizadas por rol (público, comprador, vendedor, administrador). Autenticación biométrica, escáner de código de barras, notificaciones push (expo-notifications), geolocalización, chat WebSocket en tiempo real. Bundle ID: `com.bookyhome.app`. | v1.0.0 | Cristopher León | ✅ Liberado |
| **Base de Datos** | MySQL 8.0. Esquema en `database/bookyhome.sql` + 86 migraciones SQL numeradas (000–085) aplicadas automáticamente al inicializar el volumen Docker. | v1.0.0 | Cristopher León | ✅ Liberado |
| **Infraestructura / DevOps** | Docker Compose para orquestación local y CI. Caddy como reverse proxy con HTTPS automático (Let's Encrypt). Pipelines GitHub Actions: `ci.yml` (integración continua), `release.yml` (liberación versionada con push a GHCR y deploy en Render), `rollback.yml` (rollback manual por etiqueta), `sonarcloud.yml` (análisis de calidad). Scripts operativos: `smoke-test.sh`, `respaldar.sh`, `restaurar.sh`, `verificar-requisitos.sh`. | v1.0.0 | Cristopher León | ✅ Liberado |

---

## 5. FUNCIONALIDADES INCLUIDAS EN ESTA VERSIÓN

### Comprador
- Registro, inicio de sesión, verificación de correo y recuperación de contraseña
- Exploración de catálogo con búsqueda por título, autor, categoría e ISBN
- Detalle de libro y perfil público de tienda
- Carrito de compras autenticado y persistente con gestión de stock en tiempo real
- Checkout completo con dirección de envío y resumen de pedido
- Historial de compras y seguimiento de órdenes
- Lista de deseos y favoritos de libros
- Chat en tiempo real con vendedores (WebSocket)
- Notificaciones en tiempo real (pedidos, mensajes, promociones)
- Gestión de direcciones de despacho
- Quejas y reclamos / Soporte técnico

### Vendedor (librería registrada)
- Registro de librería y configuración de perfil de tienda
- Dashboard con indicadores de negocio
- Publicación de libros: hasta 5 fotos, formatos físico y digital (PDF/EPUB)
- Gestión de inventario con alertas de stock bajo
- Panel de pedidos y despacho con asignación de guía de mensajería
- Herramientas de promoción: cupones, descuentos, impulsos de visibilidad
- Planes de suscripción (Básico, Pro, Premium)
- Panel de finanzas BookyPago: balance, retiros y comisiones
- Calificaciones y reseñas recibidas

### Administrador
- Panel con métricas del negocio y supervisión operativa
- Gestión y bloqueo de usuarios
- Moderación del catálogo y publicaciones
- Gestión y suspensión de tiendas
- Supervisión integral de órdenes
- Atención de quejas y tickets de soporte técnico en vivo
- Gestión de finanzas del marketplace

### Asistente IA
- Asistente Booky integrado en la web con Google Gemini para recomendaciones de libros

---

## 6. FUNCIONALIDADES PENDIENTES (PRÓXIMAS VERSIONES)

| Funcionalidad | Versión estimada |
|---|---|
| Integración con pasarela de pagos externa real | v1.1.0 |
| Notificaciones push móviles via FCM | v1.1.0 |
| Panel de analíticas avanzadas para vendedores | v1.2.0 |
| Soporte multilenguaje (i18n) | v1.2.0 |

---

## 7. STACK TECNOLÓGICO

| Capa | Tecnología | Versión |
|---|---|---|
| Lenguaje backend | Python | ≥ 3.11 |
| Framework backend | FastAPI | 0.143.3 |
| Servidor ASGI | Uvicorn | 0.42.0 |
| Base de datos | MySQL | 8.0 |
| Conector BD | mysql-connector-python | 9.6.0 |
| Autenticación | PyJWT + Passlib + Bcrypt | 2.15.0 / 1.7.4 / 4.0.1 |
| Validación | Pydantic | 2.12.5 |
| Email | FastAPI-Mail (Gmail SMTP) | 1.6.8 |
| WebSocket | websockets | 14.1 |
| IA / Asistente | Google Gemini (gemini-flash) | API externa |
| Lenguaje frontend | JavaScript / JSX | — |
| Framework frontend | React | 19.2.4 |
| Bundler | Vite | 8.3.4 |
| CSS | Tailwind CSS | 4.3.1 |
| Routing web | React Router DOM | 7.18.4 |
| HTTP Client | Axios | 1.20.0 (web) / 1.21.1 (móvil) |
| Plataforma móvil | Expo | 58.0.26 |
| Framework móvil | React Native | 0.88.1 |
| Navegación móvil | React Navigation | 6.1.7 |
| Orquestación | Docker Compose | — |
| Proxy inverso / HTTPS | Caddy | — |
| Hosting | Render.com | — |
| CI/CD | GitHub Actions | — |
| Calidad de código | SonarCloud | — |
| Gestión de paquetes | pnpm 12.21.0 (JS) / uv (Python) | — |

---

## 8. ENTORNOS Y URLS DE PRODUCCIÓN

| Servicio | URL |
|---|---|
| Backend API | `https://bookyhome-api.onrender.com` |
| Frontend Web | `https://bookyhome-web.onrender.com` |
| Health check API | `https://bookyhome-api.onrender.com/health` |
| Registro de imágenes | `ghcr.io/<owner>/bkh-backend` / `bkh-frontend` |

---

## 9. ANEXOS

- `docs/requisitos/` — Requerimientos funcionales (RF), no funcionales (RNF) e historias de usuario (HIS)
- `docs/casos-de-uso/` — Diagramas de casos de uso por rol
- `docs/diagramas-de-clases/` — Diagramas de clases del sistema
- `docs/diagramas-de-flujo/` — Flujos de los procesos principales
- `docs/diagramas-de-secuencia/` — Diagramas de secuencia
- `docs/manuales/` — Manual técnico, manual de instalación y manual de usuario
- `docs/calidad/` — Métricas de calidad (ISO/IEC 25000, CMMI, PSP)
- `docs/aceptacion/` — Criterios y resultados de pruebas de aceptación
- `docs/runbooks/` — Procedimientos operativos y de respuesta a incidentes
- `CHANGELOG.md` — Historial completo de cambios con versionado semántico
- `scripts/README.md` — Guía de respaldos y restauración de base de datos
- Informe de cobertura generado por SonarCloud (disponible en el proyecto SonarCloud del equipo)

---

## 10. FIRMAS DE APROBACIÓN

| Nombre | Cargo | Firma | Fecha |
|---|---|---|---|
| Cristopher León | Líder de Proyecto | ___________________________ | 05/12/2026 |
| Liz Rico | QA / Control de Calidad | ___________________________ | 05/12/2026 |
| Miryam Malpica | Instructora SENA / Cliente | ___________________________ | 05/12/2026 |

---

*Documento generado el 05 de diciembre de 2026 — BookyHome v1.0.0*
