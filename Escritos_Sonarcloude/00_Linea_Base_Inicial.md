# Fase 0 — Línea Base Inicial de SonarCloud (`Autometrica`)

- **Proyecto en SonarCloud:** `daniel-mv-code_Autometrica`
- **URL pública:** https://sonarcloud.io/project/overview?id=daniel-mv-code_Autometrica
- **Fecha de registro:** 2026-12-04
- **Rama analizada:** `main`
- **Objetivo del plan:** Resolver al menos el **85%** de los **156** problemas iniciales (mínimo **133** problemas resueltos, quedando con **≤ 23** problemas abiertos).

---

## 1. Métricas Iniciales en SonarCloud

| Métrica | Valor inicial |
| --- | --- |
| **Estado de puerta de calidad (`Quality Gate`)** | `NOT_COMPUTED` (No calculado) |
| **Problemas totales abiertos (`violations`)** | **156** |
| **Vulnerabilidades (`vulnerabilities`)** | `2` |
| **Bugs (`bugs`)** | `46` |
| **Code Smells (`code_smells`)** | `108` |
| **Calificación de Seguridad (`security_rating`)** | **D** (`4.0`) |
| **Calificación de Fiabilidad (`reliability_rating`)** | **C** (`3.0`) |
| **Calificación de Mantenibilidad (`sqale_rating`)** | **A** (`1.0`) |
| **Duplicaciones (`duplicated_lines_density`)** | `3.9%` |
| **Líneas de código (`ncloc`)** | `16,796` |
| **Cobertura** | Sin datos reportados |

---

## 2. Distribución Inicial por Regla y Severidad

| Regla | Cantidad | Tipo | Severidad | Descripción |
| --- | ---: | --- | --- | --- |
| `javascript:S6853` | 56 | `CODE_SMELL` | `MAJOR` | Etiquetas `<label>` sin control de formulario asociado |
| `javascript:S9383` | 44 | `BUG` | `MAJOR` | Promesas sin `await`, `.catch()`, manejador de rechazo o `void` |
| `javascript:S7773` | 47 | `CODE_SMELL` | `MINOR` | Uso de `parseInt` (32), `parseFloat` (12) e `isNaN` (3) en lugar de `Number.*` |
| `python:S6903` | 2 | `CODE_SMELL` | `CRITICAL` | Uso de `datetime.datetime.utcnow` en `usuarios_ctrl.py` |
| `python:S4830` | 1 | `VULNERABILITY` | `CRITICAL` | Validación de certificado SSL/TLS deshabilitada en `email_service.py` |
| `pythonbugs:S2583` | 1 | `BUG` | `MAJOR` | Condición que siempre evalúa a verdadero en `sms_service.py` |
| `Web:S5725` | 1 | `VULNERABILITY` | `MINOR` | Recurso externo en `index.html` sin `integrity` y `crossorigin="anonymous"` |
| `javascript:S3516` | 1 | `CODE_SMELL` | `BLOCKER` | Función que siempre retorna el mismo valor en `Reportes.jsx` |
| `javascript:S3923` | 1 | `BUG` | `MAJOR` | Operación condicional con el mismo retorno en ambas ramas en `PasswordRequirements.jsx` |
| `javascript:S6848` | 1 | `CODE_SMELL` | `MAJOR` | Elemento interactivo no nativo en `Modal.jsx` |
| `javascript:S1313` | 1 | `CODE_SMELL` | `MINOR` | Dirección IP codificada (`192.168.1.100`) en `AuditLog.jsx` |
| **Total** | **156** | | | |

---

## 3. Verificación Técnica Inicial Local

Antes de iniciar las correcciones se validó que el proyecto compila y pasa su suite de pruebas:

- **Backend (`pytest`):** `20 passed` en `1.09s` (`autometrica-full/backend/tests`).
- **Frontend (`vite build`):** compilación exitosa (`536 modules transformed`, `✓ built in 4.84s`).

---

## 4. Capturas de Evidencia Inicial

### Descripción general (`00_inicial_overview.png`)
![Descripción general inicial en SonarCloud](capturas/00_inicial_overview.png)

### Listado de problemas (`00_inicial_issues.png`)
![Listado de problemas inicial en SonarCloud](capturas/00_inicial_issues.png)
