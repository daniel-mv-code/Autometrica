# Fase 5 — Cierre Residual, Resumen Final y Métricas (`100%` Resuelto)

- **Proyecto en SonarCloud:** `daniel-mv-code_Autometrica`
- **URL pública:** https://sonarcloud.io/project/overview?id=daniel-mv-code_Autometrica
- **Fecha de cierre:** 2026-12-04
- **Meta solicitada:** Resolver al menos el **85%** de los **156** problemas iniciales (mínimo **133**).
- **Resultado alcanzado:** **`100%`** (**`156` → `0`** problemas abiertos).

---

## 1. Comparativa Antes vs. Después en SonarCloud

| Métrica | Línea base inicial | Resultado final | Cambio |
| --- | --- | --- | --- |
| **Puerta de calidad (`Quality Gate`)** | `NOT_COMPUTED` | **`Passed` (`OK`)** | Aprobada |
| **Problemas totales abiertos** | **156** | **0** | **−156 (100% resuelto)** |
| **Vulnerabilidades** | `2` | **`0`** | −2 |
| **Bugs** | `46` | **`0`** | −46 |
| **Code Smells** | `108` | **`0`** | −108 |
| **Calificación de Seguridad** | **D** (`4.0`) | **A** (`1.0`) | +3 niveles |
| **Calificación de Fiabilidad** | **C** (`3.0`) | **A** (`1.0`) | +2 niveles |
| **Calificación de Mantenibilidad** | **A** (`1.0`) | **A** (`1.0`) | Mantenida en A |
| **Puntos de acceso de seguridad** | **A** (`0`) | **A** (`0`) | Mantenida en A |
| **Duplicaciones** | `3.9%` | **`3.7%`** | −0.2 pp |
| **Líneas de código (`ncloc`)** | `16,796` | `17,218` | +422 |

---

## 2. Evolución Paso a Paso por Fase

| Etapa | Commit | Problemas abiertos | Reducción acumulada | Hito principal |
| --- | --- | ---: | ---: | --- |
| **Fase 0 — Línea base** | `3070bf5` | **156** | 0.0% | Captura inicial y pruebas base |
| **Fase 1 — Seguridad y bloqueantes** | `8167caa` | **149** | 4.5% | `S6903`, `S2583`, `S5725`, `S3516`, `S3923`, `S6848`, `S1313`; Puerta de calidad **`Passed`** |
| **Fase 2 — Promesas en React** | `4c90727` | **105** | 32.7% | 44 promesas sin manejo (`S9383`); Fiabilidad **`C` → `A`** |
| **Fase 3 — Accesibilidad en formularios** | `e4b4d99` | **49** | 68.6% | 56+ etiquetas `<label>` asociadas (`S6853`); Duplicaciones **`3.7%`** |
| **Fase 4 — Modernización `Number.*`** | `9929930` | **2** | **98.7%** | 47 usos de `Number.parseInt`/`Number.parseFloat`/`Number.isNaN` (`S7773`); Mantenibilidad con **`0`** abiertos |
| **Fase 5 — Cierre residual** | `a42e010` | **0** | **100.0%** | `ordenesService.js:49` (`S6671`) y `email_service.py` (`S4830`); Seguridad **`D` → `A`** |

---

## 3. Detalle del Cierre Residual (Fase 5 — Commit `a42e010`)

Tras completar la Fase 4 quedaban únicamente **2 problemas abiertos**:
1. **[ordenesService.js](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/services/ordenesService.js#L49) (`javascript:S6671`):** en `FileReader.onerror` se rechazaba la promesa con el `ProgressEvent` en lugar de una instancia de `Error`. Se corrigió a `reject(new Error(reader.error?.message || 'Error al leer el archivo de imagen'))`.
2. **[email_service.py](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/backend/app/services/email_service.py#L128-L133) (`python:S4830`):** en la conexión STARTTLS (puerto 587) se construyó explícitamente el contexto TLS con `context = ssl.create_default_context()`, `context.check_hostname = True` y `context.verify_mode = ssl.CERT_REQUIRED` antes de pasarlo a `servidor.starttls(context=context)`.

---

## 4. Verificación Técnica Final

- **Backend (`pytest`):** `20 passed` en `1.35s` (`autometrica-full/backend/tests`).
- **Frontend (`vite build`):** `536 modules transformed`, `✓ built in 5.87s`.
- **SonarCloud (`sonar.exe` + web):** `0 issues`, `Quality Gate: Passed`, calificaciones **A / A / A**.

---

## 5. Capturas Finales en SonarCloud

### Descripción general final (`05_final_overview.png`)
![Descripción general final en SonarCloud](capturas/05_final_overview.png)

### Listado de problemas final (`05_final_issues.png`)
![Listado de problemas final en SonarCloud](capturas/05_final_issues.png)
