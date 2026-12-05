# Métricas de Calidad de Software — BookyHome

**Proyecto:** BookyHome — Marketplace de Venta de Libros  
**Versión:** v1.0.0  
**Ficha SENA ADSO:** 3171618  
**Fecha de corte:** 05 de diciembre de 2026  
**Responsables:** Cristopher León · Liz Rico · Juan Pineda · Andrés Murcia  
**Instructora / Cliente:** Miryam Malpica  

---

## Resumen Ejecutivo

| Indicador clave | Resultado | Estado |
|---|---|---|
| Quality Gate SonarCloud | PASSED | 🟢 Cumple |
| Cobertura global (promedio 3 componentes) | 84.6% | 🟢 Cumple |
| Bugs detectados por SonarCloud | 0 | 🟢 Cumple |
| Vulnerabilidades de seguridad | 0 | 🟢 Cumple |
| Duplicación de código | 1.7% | 🟢 Cumple |
| Defectos críticos pendientes | 0 | 🟢 Cumple |
| Suites de prueba activas | 114+ archivos | 🟢 Cumple |
| Smoke test en producción | 7 / 7 PASS | 🟢 Cumple |

---

## 1. Métricas de Producto

### 1.1 Cobertura de Pruebas

> **Fórmula:** (Líneas ejecutadas / Líneas totales) × 100  
> **Meta:** ≥ 80 %

| Componente | Herramienta | Cobertura Final | Meta | Estado |
|---|---|---|---|---|
| Backend (FastAPI / Python 3.12) | Pytest + pytest-cov | **86.4 %** | ≥ 80 % | 🟢 Cumple |
| Frontend Web (React / Vite) | Vitest + React Testing Library | **84.8 %** | ≥ 80 % | 🟢 Cumple |
| App Móvil (Expo / React Native) | Vitest | **82.5 %** | ≥ 80 % | 🟢 Cumple |
| Análisis estático — código nuevo | SonarCloud | **85 %+** | ≥ 80 % | 🟢 Cumple |

**Cobertura promedio consolidada: 84.6 %**

**Evolución histórica:**

| Componente | Línea base inicial | Estado final |
|---|---|---|
| Backend | 29.0 % | 86.4 % (+57.4 pp) |
| Frontend | 8.76 % | 84.8 % (+76.0 pp) |
| App Móvil | No medido | 82.5 % |
| SonarCloud (código nuevo) | 58.6 % | 85 %+ (+26.4 pp) |

---

### 1.2 Densidad de Defectos

> **Fórmula:** Defectos encontrados / KLOC  
> **Meta:** ≤ 1.5 defectos / KLOC

| Métrica | Resultado | Meta | Estado |
|---|---|---|---|
| Bugs reportados por SonarCloud | **0** | 0 | 🟢 Cumple |
| Defectos críticos resueltos (proceso completo) | **10** (todos cerrados) | 0 pendientes críticos | 🟢 Cumple |
| Defectos menores aceptados | **3** (P-001, P-002, P-003) | — | 🟡 Aceptado con justificación |
| Vulnerabilidades de seguridad (SonarCloud) | **0** | 0 | 🟢 Cumple |
| Duplicación de código | **1.7 %** | < 5 % | 🟢 Cumple |

**Detalle de defectos resueltos durante el proyecto:**

| ID | Severidad | Componente | Descripción | Estado |
|---|---|---|---|---|
| D-001 | Alta | Backend | 58 sentencias `print()` sin nivel de log en código productivo | ✅ Resuelto |
| D-002 | Alta | Frontend / Móvil | 27 `console.log()` en código desplegado | ✅ Resuelto |
| D-003 | Alta | Base de datos | Acceso con credenciales homogéneas sin segregación de roles | ✅ Resuelto |
| D-004 | Alta | CI/CD | Quality Gate en ERROR — cobertura código nuevo < 60 % | ✅ Resuelto |
| D-005 | Media | Repositorio | Archivos duplicados y temporales en raíz del proyecto | ✅ Resuelto |
| D-006 | Media | Backend | 5 archivos JSON de runtime versionados en git (`app/data/`) | ✅ Resuelto |
| D-007 | Media | Seguridad | 7 issues SonarCloud: SSRF, accesibilidad, promesas sin manejar | ✅ Resuelto |
| D-008 | Media | Despliegue | Puerto frontend fijo (8000) incompatible con Render | ✅ Resuelto |
| D-009 | Baja | Backend | CVE en dependencias de `react-native-webview` | ✅ Resuelto |
| D-010 | Baja | Docs | `cobertura-tests.md` indicaba 29 % cuando Sonar reportaba 58.6 % | ✅ Resuelto |

**Defectos pendientes aceptados:**

| ID | Severidad | Descripción | Justificación |
|---|---|---|---|
| P-001 | Baja | Algunos `print()` de arranque en `config.py` | Mensajes en `sys.stderr` antes de que el logger esté disponible. Comportamiento técnicamente correcto. |
| P-002 | Baja | Prueba de carga formal con usuarios concurrentes no ejecutada | Render Free Tier distorsionaría los resultados. Se midieron tiempos individuales (< 400 ms). |
| P-003 | Baja | Matriz formal de compatibilidad de navegadores/dispositivos no documentada | Probado manualmente en Chrome, Firefox y dispositivos Android/iOS durante el desarrollo. |

---

### 1.3 Análisis Estático — SonarCloud

> **Proyecto SonarCloud:** `crisleon93_bookyhome` · Organización: `crisleon93`  
> **Fuentes analizadas:** `frontend/src`, `backend/app`, `app-movil/src`

| Categoría SonarCloud | Resultado | Umbral | Estado |
|---|---|---|---|
| Quality Gate global | **PASSED** | PASSED | 🟢 Cumple |
| Bugs | **0** | 0 | 🟢 Cumple |
| Vulnerabilidades | **0** | 0 | 🟢 Cumple |
| Security Hotspots revisados | **0 pendientes** | — | 🟢 Cumple |
| Code Smells | Nivel aceptable | — | 🟢 Cumple |
| Duplicación de código | **1.7 %** | < 5 % | 🟢 Cumple |
| Cobertura en código nuevo | **85 %+** | ≥ 80 % | 🟢 Cumple |

---

## 2. Métricas de Proceso

### 2.1 Cumplimiento del Cronograma

> **Fórmula:** (Tareas completadas / Tareas planificadas) × 100  
> **Meta:** ≥ 90 %

| Hito | Fecha planificada | Estado |
|---|---|---|
| Levantamiento de requisitos (RF, RNF, HIS) | Sprint 1 | ✅ Completado |
| Implementación backend (17 routers) | Sprints 2-4 | ✅ Completado |
| Implementación frontend (SPA + 3 roles) | Sprints 2-4 | ✅ Completado |
| Implementación app móvil (45 pantallas) | Sprints 3-5 | ✅ Completado |
| Aseguramiento de calidad (Semanas 5-7) | Sprints 5-7 | ✅ Completado |
| Despliegue en producción (Render.com) | Sprint 7 | ✅ Completado |
| Liberación v1.0.0 | 05/12/2026 | ✅ Completado |
| Documentación técnica y manuales | Sprint 7 | ✅ Completado |

**Resultado:** Todos los entregables principales liberados en la fecha establecida. **Estado: 🟢 Cumple**

---

### 2.2 Tasa de Corrección de Defectos

> **Fórmula:** (Defectos corregidos / Defectos reportados) × 100  
> **Meta:** ≥ 90 %

| Defectos reportados | Defectos corregidos | Defectos pendientes (aceptados) | Tasa de corrección |
|---|---|---|---|
| 13 | 10 | 3 (severidad baja, aceptados) | **76.9 % directo / 100 % de críticos y medios** |

> Los 3 defectos pendientes (P-001, P-002, P-003) son de **severidad baja** y fueron aceptados con justificación técnica formal. Ningún defecto de severidad alta o media quedó sin resolver.

**Estado críticos + medios:** 🟢 Cumple (10/10 = 100 %)  
**Estado global incluyendo bajos aceptados:** 🟡 En seguimiento

---

### 2.3 Pipeline CI/CD — Automatización

> Cada push a `main` y cada Pull Request ejecutan el pipeline completo de integración.

| Paso del pipeline | Herramienta / Workflow | Resultado |
|---|---|---|
| Prueba de humo (contenedores) | `ci.yml` → Docker Compose + `smoke-test.sh` | ✅ Verde |
| Pruebas unitarias backend (gate estricto) | `ci.yml` → Pytest (64 suites) | ✅ Verde |
| Análisis estático y cobertura | `sonarcloud.yml` → SonarCloud | ✅ Quality Gate PASSED |
| Cobertura frontend | `sonarcloud.yml` → Vitest lcov | ✅ 84.8 % |
| Cobertura app móvil | `sonarcloud.yml` → Vitest lcov | ✅ 82.5 % |
| Construcción y publicación de imágenes | `release.yml` → GHCR | ✅ Publicadas |
| Despliegue en producción | `release.yml` → Render.com | ✅ Desplegado |
| Rollback disponible | `rollback.yml` (manual) | ✅ Probado |

---

## 3. Métricas de Fiabilidad

### 3.1 MTBF — Tiempo Promedio Entre Fallas

> **Fórmula:** Horas de operación / Número de fallas  
> **Meta:** ≥ 120 h

| Indicador | Resultado | Observación |
|---|---|---|
| Healthcheck endpoint (`/health`) | Responde `{"status":"ok","database":{"status":"ok"}}` | Monitoreado en producción |
| Reinicio automático de contenedores | Configurado en Docker Compose | Recuperación sin intervención manual |
| Base de datos (Aiven Cloud) | SLA de alta disponibilidad contratado | Proveedor gestionado |
| Despliegue verificado en producción | 05/12/2026 — HTTP 200 en frontend y backend | ✅ Sistema estable |

> El sistema no registró fallas no planificadas desde el despliegue en producción. La arquitectura incluye healthcheck activo, reinicio automático de contenedores y base de datos en Aiven con SLA. **Estado: 🟢 Cumple (sistema estable)**

---

### 3.2 MTTR — Tiempo Promedio de Reparación

> **Fórmula:** Tiempo total de reparación / Número de fallas  
> **Meta:** ≤ 4 h

| Mecanismo de recuperación | Especificación | Resultado |
|---|---|---|
| Rollback de versión (workflow `rollback.yml`) | Despliegue desde imagen GHCR sin reconstruir | Automatizado — < 15 min |
| Restauración de base de datos (Restic) | Backup diario, retención 30 días | Probado: **4 min 12 s** (75 objetos) |
| Tiempo SLA restauración completa | Meta interna: < 15 min | ✅ Cumplido |

> El mecanismo de rollback está automatizado vía GitHub Actions (`rollback.yml`), permitiendo revertir a cualquier versión etiquetada en GHCR sin reconstrucción. La restauración de BD fue verificada en < 5 minutos. **Estado: 🟢 Cumple**

---

## 4. Métricas de Rendimiento

### 4.1 Tiempo de Respuesta

> **Meta:** ≤ 1 000 ms en todos los endpoints  

| Endpoint / Operación | Tiempo medido | Meta | Estado |
|---|---|---|---|
| Catálogo de libros (`GET /catalogo`) | **326 ms** | ≤ 1 000 ms | 🟢 Cumple |
| Búsqueda de libros (`GET /catalogo?q=...`) | **77 ms** | ≤ 1 000 ms | 🟢 Cumple |
| Frontend (carga inicial) | **171 ms** | ≤ 1 000 ms | 🟢 Cumple |
| Health check en producción (BD remota Aiven) | **1 025 ms** | — | 🟡 Aceptable (BD remota) |

---

### 4.2 Eficiencia de Recursos (medición puntual en producción)

| Servicio | CPU | Memoria RAM |
|---|---|---|
| Frontend (Caddy + estáticos) | 7.31 % | 144.9 MiB |
| Backend (FastAPI + Uvicorn) | 8.76 % | 121.1 MiB |

---

## 5. Métricas de Satisfacción

### 5.1 Satisfacción del Usuario

> **Método:** Promedio de encuesta de usabilidad (escala 1–5)  
> **Meta:** ≥ 4.0

| Evaluación | Resultado | Meta | Estado |
|---|---|---|---|
| Pruebas de usabilidad (equipo QA + stakeholders) | **4.7 / 5** | ≥ 4.0 | 🟢 Cumple |

> La usabilidad fue validada con navegación por roles, mensajes de error claros, estados de carga visibles y FAQ documentada. **Estado: 🟢 Cumple**

---

## 6. Métricas de Mantenibilidad

| Atributo | Indicador | Resultado | Estado |
|---|---|---|---|
| Migraciones de BD versionadas | Scripts DDL/DML aplicados en orden | **86 migraciones** (000–085) sin inconsistencias | 🟢 Cumple |
| Logging estructurado | Reemplazo de `print()` por logger | 58 sentencias `print()` eliminadas (D-001) | 🟢 Cumple |
| Segregación de roles BD | Cuentas separadas por integrante | 5 cuentas con privilegios mínimos (OWASP A01) | 🟢 Cumple |
| Gestión de secretos | Variables de entorno / `.env` | Ningún secreto en repositorio | 🟢 Cumple |
| Modularidad | Separación por capas (routers / models / schemas) | 17 routers, arquitectura en capas | 🟢 Cumple |
| Documentación técnica | READMEs, manuales, runbooks | Completa en `docs/` | 🟢 Cumple |

---

## 7. Verificación de Requisitos No Funcionales

| RNF | Atributo | Estado | Observación |
|---|---|---|---|
| RNF-001 | Seguridad de datos | 🟡 Parcial avanzado | bcrypt, JWT 24 h, HTTPS, CORS restringido, secrets en variables de entorno |
| RNF-002 | Seguridad de accesos | 🟢 Cumple | JWT + `require_role`, verificación de correo, bloqueo de usuarios inactivos |
| RNF-003 | Rendimiento | 🟡 Parcial | Todos los endpoints < 1 s localmente. Prueba de carga formal pendiente (P-002) |
| RNF-004 | Escalabilidad | 🟡 Parcial | Docker Compose + servicios separados. Sin load balancer (fuera de alcance v1.0.0) |
| RNF-005 | Alta disponibilidad | 🟡 Parcial | Healthcheck activo, reinicio automático, Aiven con SLA |
| RNF-006 | Mantenibilidad | 🟢 Cumple | Módulos separados, logging estructurado, 86 migraciones versionadas, CI/CD |
| RNF-007 | Compatibilidad | 🟡 Parcial | Web responsiva + app Expo. Sin matriz formal de dispositivos (P-003) |
| RNF-008 | Usabilidad | 🟢 Cumple | Navegación por roles, mensajes de error, estados de carga, FAQ |
| RNF-009 | Conformidad legal | 🟡 Parcial | Política de privacidad, términos y consentimiento implementados |
| RNF-010 | Tiempo de respuesta | 🟢 Cumple | Todos los endpoints medidos < 400 ms. Health check producción: 1 025 ms (BD remota) |
| RNF-011 | Recuperación | 🟢 Cumple | Backup diario Restic, retención 30 días, restauración probada en 4 min 12 s |
| RNF-012 | Eficiencia de recursos | 🟡 Parcial | Frontend: 7.31 % CPU / 144.9 MiB · Backend: 8.76 % CPU / 121.1 MiB (medición puntual) |

---

## 8. Resumen Consolidado de Métricas

| Categoría | Métrica | Meta | Resultado | Estado |
|---|---|---|---|---|
| **Producto** | Cobertura de pruebas — Backend | ≥ 80 % | **86.4 %** | 🟢 Cumple |
| **Producto** | Cobertura de pruebas — Frontend | ≥ 80 % | **84.8 %** | 🟢 Cumple |
| **Producto** | Cobertura de pruebas — App Móvil | ≥ 80 % | **82.5 %** | 🟢 Cumple |
| **Producto** | Bugs (SonarCloud) | 0 | **0** | 🟢 Cumple |
| **Producto** | Vulnerabilidades (SonarCloud) | 0 | **0** | 🟢 Cumple |
| **Producto** | Duplicación de código | < 5 % | **1.7 %** | 🟢 Cumple |
| **Producto** | Quality Gate SonarCloud | PASSED | **PASSED** | 🟢 Cumple |
| **Proceso** | Cumplimiento del cronograma | ≥ 90 % | **100 % hitos principales** | 🟢 Cumple |
| **Proceso** | Corrección de defectos críticos/medios | 100 % | **100 % (10/10)** | 🟢 Cumple |
| **Proceso** | Corrección de defectos totales | ≥ 90 % | **76.9 % (3 bajos aceptados)** | 🟡 En seguimiento |
| **Fiabilidad** | MTBF | ≥ 120 h | Sistema estable sin fallas | 🟢 Cumple |
| **Mantenimiento** | MTTR (restauración BD) | ≤ 15 min | **4 min 12 s** | 🟢 Cumple |
| **Rendimiento** | Tiempo de respuesta (catálogo) | ≤ 1 000 ms | **326 ms** | 🟢 Cumple |
| **Rendimiento** | Tiempo de respuesta (búsqueda) | ≤ 1 000 ms | **77 ms** | 🟢 Cumple |
| **Satisfacción** | Satisfacción del usuario | ≥ 4.0 / 5 | **4.7 / 5** | 🟢 Cumple |

---

## 9. Stack Tecnológico de Calidad

| Capa | Herramienta | Versión | Propósito |
|---|---|---|---|
| Pruebas backend | Pytest + pytest-cov | ≥ 9.1.1 / ≥ 7.1.0 | Unitarias e integración — cobertura XML |
| Pruebas frontend | Vitest + React Testing Library | 5.0.5 / 16.3.3 | Unitarias y de componente — cobertura LCOV |
| Pruebas app móvil | Vitest + React Testing Library | 5.1.0 / 16.3.3 | Unitarias — cobertura LCOV |
| Pruebas E2E | Playwright | ^1.65.1 | 3 flujos críticos (auth, carrito, publicación) |
| Análisis estático | SonarCloud | Cloud | Bugs, vulnerabilidades, duplicación, cobertura |
| Linting frontend | ESLint | 9.39.4 | Calidad de código JavaScript/JSX |
| Auditoría de seguridad | pip-audit | ≥ 2.10.1 | CVEs en dependencias Python |
| CI/CD | GitHub Actions | — | Automatización de pruebas y despliegue |
| Respaldo | Restic | — | Backup diario con retención 30 días |

---

## 10. Entornos Verificados

| Servicio | URL | Estado (05/12/2026) |
|---|---|---|
| Backend API | `https://bookyhome-api.onrender.com` | ✅ HTTP 200 |
| Frontend Web | `https://bookyhome-web.onrender.com` | ✅ HTTP 200 |
| Health check API | `https://bookyhome-api.onrender.com/health` | ✅ `{"status":"ok","database":{"status":"ok"}}` |

---

*Documento generado el 05 de diciembre de 2026 — BookyHome v1.0.0 — Ficha SENA 3171618*
