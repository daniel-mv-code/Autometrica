# Fase 2 — Manejo de Promesas en Frontend (`javascript:S9383`)

- **Estado:** Implementada y verificada localmente (pendiente de `git push` a `origin/main` para re-análisis en SonarCloud y captura web).
- **Problemas atacados en esta fase:** **44** (`BUG` / `MAJOR` — regla `javascript:S9383`: promesas sin `await`, `.catch()` ni `void`).
- **Reducción acumulada proyectada:** `9 + 44 = 53` de `156` problemas (~34.0%), mejorando la calificación de **Fiabilidad** hacia **A**.

---

## 1. Estrategia Aplicada

1. **Invocaciones dentro de `useEffect`:** se antepuso el operador `void` (por ejemplo, `void cargarDatos();`) en funciones `async` que ya encapsulan su propio manejo de errores (`try/catch/finally`).
2. **Invocaciones dentro de manejadores `async`:** se agregó `await` (por ejemplo, `await cargarDatos();`) dentro de los bloques `try`/`catch` para garantizar que la recarga asíncrona se complete de forma controlada antes de finalizar el flujo.
3. **Llamada `async` desde función síncrona (`Reparaciones.jsx`):** `void handleCambiarEstado(ordenId, 'En Reparación');` al iniciar el cronómetro, ya que `handleCambiarEstado` maneja sus propios errores.

---

## 2. Archivos Modificados (18 páginas, 44 puntos corregidos)

| Archivo | Ocurrencias | Funciones ajustadas |
| --- | ---: | --- |
| [AgendaCitas.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/AgendaCitas.jsx) | 5 | `useEffect` (`void cargarDatos()`), `handleCambiarEstado`, `handleEliminar`, `handleCrearCita` |
| [Facturacion.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Facturacion.jsx) | 4 | `useEffect` (`void cargarDatos()`), `handleCrearPresupuesto`, `handleGenerarFactura`, `handleRegistrarPago` |
| [GestionUsuarios.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/GestionUsuarios.jsx) | 4 | `useEffect` (`void cargarUsuarios()`), `handleSubmit`, `handleToggleActivo`, `handleEliminarUsuario` |
| [PortalCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/PortalCliente.jsx) | 4 | `useEffect` (`void cargarDatosCliente()`), `handleGuardarVehiculo`, `handleResponderPresupuesto`, `handleEnviarCalificacion` |
| [Reparaciones.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Reparaciones.jsx) | 4 | `useEffect` (`void cargarDatos()`), `handleIniciarCronometro`, `handleFinalizarCronometro`, `handleSubmit` |
| [CitasCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/CitasCliente.jsx) | 3 | `useEffect` (`void cargarDatos()`), `handleSubmit`, `handleCancelarPorCliente` |
| [Inventario.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Inventario.jsx) | 3 | `useEffect` (`void cargarInventario()`), `handleSubmit`, `handleEliminar` |
| [Proveedores.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Proveedores.jsx) | 3 | `useEffect` (`void cargarProveedores()`), `handleSubmit`, `handleEliminar` |
| [AuditLog.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/AuditLog.jsx) | 2 | `useEffect` (`void cargarAuditLogs()`), `handleSimularAuditoria` |
| [GestionVehiculos.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/GestionVehiculos.jsx) | 2 | `useEffect` (`void cargarDatos()`), `handleSubmit` |
| [PanelMecanico.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/PanelMecanico.jsx) | 2 | `useEffect` (`void cargarDatos()`), `handleGuardarServicio` |
| [ServiciosCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/ServiciosCliente.jsx) | 2 | `useEffect` (`void cargarOrdenes()`), `handleEnviarCalificacion` |
| [Clientes.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Clientes.jsx) | 1 | `useEffect` (`void cargarClientes()`) |
| [Historial.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Historial.jsx) | 1 | `useEffect` (`void cargarDatos()`) |
| [Login.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Login.jsx) | 1 | `useEffect` (`void cargarTalleres()`) |
| [PresupuestosCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/PresupuestosCliente.jsx) | 1 | `useEffect` (`void cargarPresupuestos()`) |
| [RegistroMecanico.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/RegistroMecanico.jsx) | 1 | `useEffect` (`void cargarTalleres()`) |
| [Reportes.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Reportes.jsx) | 1 | `useEffect` (`void cargarReportes()`) |

---

## 3. Verificación Técnica Local

- **Frontend (`vite build`):** compilación verificada tras los cambios de Fase 2.

---

## 4. Captura en SonarCloud (Pendiente de `git push`)

*Se agregará aquí `capturas/02_fase2_overview.png` tras sincronizar la rama `main` con GitHub.*
