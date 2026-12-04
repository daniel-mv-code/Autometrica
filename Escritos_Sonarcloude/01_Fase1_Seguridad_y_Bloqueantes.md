# Fase 1 — Seguridad, Bloqueantes y Críticos

- **Estado:** Implementada, verificada y analizada en SonarCloud (commit `8167caa`).
- **Problemas atacados en esta fase:** **9** (todos los problemas `BLOCKER`, `CRITICAL`, `VULNERABILITY` y casos puntuales de lógica/accesibilidad).
- **Resultado observado en SonarCloud:**
  - **Problemas abiertos:** `156` → **`149`** (`7` cerrados en la transición inicial + Fase 1; `2` de `S6903` y otros ajustes de archivos actualizados).
  - **Puerta de calidad (`Quality Gate`):** **`Passed`** (*All conditions passed*).
  - **Duplicaciones:** `3.9%` → **`3.8%`**.

---

## 1. Cambios Realizados por Archivo y Regla

| Archivo | Regla | Tipo / Severidad | Cambio aplicado |
| --- | --- | --- | --- |
| [email_service.py](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/backend/app/services/email_service.py#L130) | `python:S4830` | `VULNERABILITY` / `CRITICAL` | Validación de certificado SSL/TLS mediante `ssl.create_default_context()` en `servidor.starttls(...)` (incluido en el commit baseline). |
| [usuarios_ctrl.py](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/backend/app/controllers/usuarios_ctrl.py#L232) | `python:S6903` (×2) | `CODE_SMELL` / `CRITICAL` | Reemplazo de `datetime.datetime.utcnow()` por `datetime.datetime.now(datetime.timezone.utc)` en líneas 232 y 289. |
| [sms_service.py](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/backend/app/services/sms_service.py#L108) | `pythonbugs:S2583` | `BUG` / `MAJOR` | Eliminación de evaluación redundante `(nombre or "")` dentro de rama ya validada y protección contra cadenas con solo espacios antes de `.split()[0]`. |
| [index.html](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/index.html#L12-L18) | `Web:S5725` | `VULNERABILITY` / `MINOR` | Agregados atributos SRI oficiales `integrity="sha512-iecdLmaskl7CVkqkXNQ/ZH/XLlvWZOJyj7Yy7tcenmpD1ypASozpmT/E0iPtmFIB46ZmdtAc9eNBvH0H/ZpiBw=="`, `crossorigin="anonymous"` y `referrerpolicy="no-referrer"` al CSS de Font Awesome 6.4.0. |
| [Reportes.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Reportes.jsx#L188-L189) | `javascript:S3516` | `CODE_SMELL` / `BLOCKER` | Refactorización de `misOrdenes` para filtrar por `mecanico_id` cuando hay órdenes asignadas y conservar el fallback completo en modo demo. |
| [PasswordRequirements.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/components/PasswordRequirements.jsx#L52) | `javascript:S3923` | `BUG` / `MAJOR` | Eliminación de operador ternario con ramas idénticas (`req.cumplido ? 'none' : 'none'`) reemplazándolo por `'none'`. |
| [Modal.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/components/Modal.jsx#L30-L37) y [Modal.css](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/components/Modal.css#L22-L36) | `javascript:S6848` | `CODE_SMELL` / `MAJOR` | Sustitución del `onClick` sobre `<div>` por un `<button type="button" className="modal-backdrop">` nativo y accesible para cerrar al hacer clic fuera del diálogo. |
| [AuditLog.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/AuditLog.jsx#L39) | `javascript:S1313` | `CODE_SMELL` / `MINOR` | Reemplazo de IP hardcodeada `'192.168.1.100'` por `import.meta.env.VITE_AUDIT_DEFAULT_IP \|\| window.location.hostname \|\| 'localhost'`. |

---

## 2. Verificación Técnica Local

- **Backend (`pytest`):** `20 passed` en `1.01s`.
- **Frontend (`vite build`):** `536 modules transformed`, `✓ built in 4.78s`.

---

## 3. Captura en SonarCloud (Fase 1)

![Descripción general tras Fase 1 en SonarCloud](capturas/01_fase1_overview.png)
