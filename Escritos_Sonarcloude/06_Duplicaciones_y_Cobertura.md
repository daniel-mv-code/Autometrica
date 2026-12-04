# Fase 6 — Reducción de Duplicaciones (≤ 2%) y Cobertura de Pruebas (≥ 80%) + CI/CD SonarCloud

- **Proyecto en SonarCloud:** `daniel-mv-code_Autometrica`
- **URL pública:** https://sonarcloud.io/project/overview?id=daniel-mv-code_Autometrica
- **Fecha:** 2026-12-04
- **Objetivos:**
  1. Reducir código duplicado desde **3.7%** (`740` líneas duplicadas) a **≤ 2.0%**.
  2. Alcanzar **≥ 80%** de cobertura de pruebas unitarias e integración tanto en **Backend** (`pytest --cov=app`) como en **Frontend** (`vitest run --coverage`).
  3. Configurar [`sonar-project.properties`](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/sonar-project.properties) y [`.github/workflows/sonarcloud.yml`](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/.github/workflows/sonarcloud.yml) para enviar los reportes `coverage.xml` y `lcov.info` a SonarCloud.

---

## 1. Refactorización de Código Duplicado (Commit `4f0c1dc` + Backend Email)

### Frontend (`autometrica-full/frontend/src`)
Se eliminaron los principales bloques duplicados reportados por SonarCloud (`653+` de `740` líneas en `src/pages/`):
- **Componentes compartidos creados:**
  - `src/components/PageHeroBanner.jsx`
  - `src/components/DetallePresupuestoModal.jsx`
  - `src/components/PresupuestosClienteTable.jsx`
  - `src/components/PasswordInput.jsx`
  - `src/components/AuthSplitLayout.jsx`
- **Utilidades compartidas creadas:**
  - `src/utils/citasHelpers.js` (`HORAS_CITA`, `formatearFechaLimpia`)
  - `src/utils/exportadores.js` (`descargarCSV`)
- **Páginas refactorizadas:** `PresupuestosCliente.jsx`, `PortalCliente.jsx`, `Facturacion.jsx`, `ServiciosCliente.jsx`, `Clientes.jsx`, `AuditLog.jsx`, `AgendaCitas.jsx`, `CitasCliente.jsx`, `Reportes.jsx`, `Login.jsx`, `RestablecerPassword.jsx`, `RecuperarPassword.jsx`, `Registro.jsx`, `RegistroMecanico.jsx`.

### Backend (`autometrica-full/backend/app/services/email_service.py`)
- Se extrajo la función compartida `_envolver_email_html(...)` para unificar la estructura y estilos HTML/CSS de los tres correos transaccionales (`enviar_correo_recuperacion`, `enviar_correo_bienvenida` y `enviar_correo_notificacion_estado`).

---

## 2. Cobertura de Pruebas Automatizadas (≥ 80%)

### Backend (`pytest` + `pytest-cov`)
- Se instaló `pytest-cov` en `requirements.txt` y se ampliaron las suites de pruebas en `autometrica-full/backend/tests/test_api_flujo_completo.py` y `test_dependencies_and_services.py`.
- Durante la ejecución de pruebas se detectaron y corrigieron errores reales en `usuarios_ctrl.py`, `mecanicos_ctrl.py`, `tipos_reparacion_ctrl.py` (`_get_orm_by_id`), `models.py` (`cascade="all, delete-orphan"`), `ordenes.py` (`validate=True` en base64) y `ordenes_service.py` (`cliente_usuario.correo`).
- **Resultado verificado:** **`30 passed`** — Cobertura total: **`88%`** (`coverage.xml`).

### Frontend (`Vitest` + `@vitest/coverage-v8` + Testing Library)
- Se configuraron `vitest`, `@vitest/coverage-v8`, `@testing-library/react`, `@testing-library/jest-dom` y `jsdom` en `package.json`, `vite.config.js` y `src/setupTests.js`.
- Se crearon 4 archivos de pruebas bajo `autometrica-full/frontend/src/__tests__/`:
  - `utilsAndServices.test.js`
  - `componentsAndContext.test.jsx`
  - `pagesPublicAndClient.test.jsx`
  - `pagesWorkshop.test.jsx`
- Durante las pruebas de interfaz se detectó y corrigió en `Inventario.jsx` la llamada indefinida `handleAbrirModal()` por `abrirModal()`.
- **Resultado verificado:** **`28 passed`** (`4` test files) — Cobertura total: **`83.23%`** (`coverage/lcov.info`).
- **Build de producción (`vite build`):** `✓ built`, `543 modules transformed`.

---

## 3. Configuración de SonarCloud CI (`sonar-project.properties` y GitHub Actions)

- **`sonar-project.properties`:** define `sonar.projectKey=daniel-mv-code_Autometrica`, `sonar.organization=daniel-mv-code`, rutas `sonar.sources`, `sonar.tests`, exclusiones de pruebas/generadores, `sonar.python.coverage.reportPaths=autometrica-full/backend/coverage.xml` y `sonar.javascript.lcov.reportPaths=autometrica-full/frontend/coverage/lcov.info`.
- **`.github/workflows/sonarcloud.yml`:** ejecuta en cada `push` a `main` y `pull_request` las pruebas backend (`pytest --cov=app --cov-report=xml`), las pruebas frontend (`npm run test:coverage` + `npm run build` + normalización de rutas `SF:` en `lcov.info`) y publica el análisis con `SonarSource/sonarqube-scan-action@v5`.
- **Activación final en la web:** desactivar **Automatic Analysis** en SonarCloud (*Administration → Analysis Method*) y agregar el secreto `SONAR_TOKEN` en GitHub (*Settings → Secrets and variables → Actions*).
