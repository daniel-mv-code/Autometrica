# Fase 3 — Accesibilidad en Formularios (`javascript:S6853`)

- **Estado:** Implementada, verificada y analizada en SonarCloud (commit `e4b4d99`).
- **Problemas atacados en esta fase:** **56** (`CODE_SMELL` / `MAJOR` — regla `javascript:S6853`: etiquetas `<label>` sin control de formulario asociado).
- **Resultado observado en SonarCloud:**
  - **Problemas abiertos:** `105` → **`49`** (`56` problemas cerrados en esta fase; `107` acumulados frente a los `156` iniciales, **68.6%**).
  - **Duplicaciones:** `3.8%` → **`3.7%`**.
  - **Puerta de calidad (`Quality Gate`):** **`Passed`**.

---

## 1. Estrategia Aplicada

Se asoció cada etiqueta `<label>` con su control de formulario (`<input>`, `<select>` o `<textarea>`) mediante pares únicos `htmlFor="..."` e `id="..."`, mejorando la accesibilidad (lectores de pantalla y foco al hacer clic sobre la etiqueta) sin modificar el diseño ni las clases CSS existentes.

---

## 2. Archivos Modificados (10 páginas, 57 etiquetas asociadas incluyendo contraseña en Usuarios)

| Archivo | Etiquetas en Sonar | Controles asociados (`htmlFor` / `id`) |
| --- | ---: | --- |
| [PortalCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/PortalCliente.jsx) | 9 | `portal-veh-placa`, `portal-veh-tipo`, `portal-veh-marca`, `portal-veh-modelo`, `portal-veh-anio`, `portal-veh-color`, `portal-veh-km`, `portal-calif-estrellas`, `portal-calif-comentario` |
| [GestionVehiculos.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/GestionVehiculos.jsx) | 8 | `vehiculo-cliente`, `vehiculo-placa`, `vehiculo-tipo`, `vehiculo-marca`, `vehiculo-modelo`, `vehiculo-anio`, `vehiculo-color`, `vehiculo-kilometraje` |
| [Facturacion.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Facturacion.jsx) | 7 | `presupuesto-vehiculo`, `presupuesto-cliente`, `presupuesto-mano-obra`, `presupuesto-descuento`, `presupuesto-observaciones`, `pago-monto`, `pago-metodo` |
| [Inventario.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Inventario.jsx) | 7 | `inv-codigo`, `inv-nombre`, `inv-categoria`, `inv-cantidad`, `inv-stock-minimo`, `inv-precio-compra`, `inv-precio-venta` |
| [Proveedores.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/Proveedores.jsx) | 6 | `prov-nombre`, `prov-nit`, `prov-contacto`, `prov-telefono`, `prov-correo`, `prov-direccion` |
| [PanelMecanico.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/PanelMecanico.jsx) | 5 | `serv-nombre`, `serv-descripcion`, `serv-precio-base`, `serv-tiempo`, `serv-mecanico` |
| [AgendaCitas.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/AgendaCitas.jsx) | 4 | `agenda-vehiculo`, `agenda-fecha`, `agenda-hora`, `agenda-motivo` |
| [CitasCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/CitasCliente.jsx) | 4 | `cita-cliente-vehiculo`, `cita-cliente-fecha`, `cita-cliente-hora`, `cita-cliente-motivo` |
| [GestionUsuarios.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/GestionUsuarios.jsx) | 4 (+1) | `usuario-nombre`, `usuario-correo`, `usuario-password`, `usuario-rol`, `usuario-telefono` |
| [ServiciosCliente.jsx](file:///c:/Users/SENA/Documents/Daniel_Mora_3407178/Autometrica/Autometrica/autometrica-full/frontend/src/pages/ServiciosCliente.jsx) | 2 | `serv-cli-estrellas`, `serv-cli-comentario` |

---

## 3. Verificación Técnica Local

- **Frontend (`vite build`):** compilación exitosa tras los cambios de Fase 3.

---

## 4. Captura en SonarCloud (Fase 3)

![Descripción general tras Fase 3 en SonarCloud](capturas/03_fase3_overview.png)
