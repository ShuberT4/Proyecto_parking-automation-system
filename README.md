# 🅿️ Parking Automation System (PAS)

Sistema web de gestión y automatización de parqueaderos desarrollado como proyecto formativo para el programa **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** del **Servicio Nacional de Aprendizaje (SENA)**.

---

## 📋 Descripción del Proyecto

**Parking Automation System (PAS)** optimiza el control operativo, administrativo y financiero de un parqueadero mediante el registro digital de ingresos y salidas de vehículos, asignación de cupos en tiempo real, cálculo automático de tarifas en pesos colombianos (COP) y trazabilidad de auditoría por usuario.

### Funcionalidades Principales
- **Gestión de Usuarios y Roles:** Control de acceso diferenciado (Administrador y Operario) con políticas de seguridad y auditoría.
- **Control de Entradas y Salidas:** Registro con marca de tiempo exacta, validación de placa y tipo de vehículo (automóvil, motocicleta, bicicleta, etc.).
- **Administración de Cupos:** Monitoreo de disponibilidad y ocupación por zona o tipo de vehículo.
- **Tarifación Automática:** Cálculo dinámico del valor a pagar según el tiempo de permanencia y la tarifa vigente en COP.
- **Trazabilidad y Cumplimiento:** Registro de eventos en `log_auditoria` y cumplimiento de protección de datos personales (Ley 1581 de 2012).

---

## 🛠️ Tecnologías y Herramientas

- **Frontend:** HTML5, CSS3, JavaScript, Vue.js, Bootstrap
- **Backend:** Python / Java
- **Base de Datos:** MySQL Server 8.0 (`parking_automation_system`)
- **Modelado y Diseño:** MySQL Workbench (Modelo EER), Dia Diagram Editor, Draw.io (UML)
- **Control de Versiones:** Git & GitHub

---

## 🗄️ Estructura de la Base de Datos

El esquema relacional `parking_automation_system` está normalizado hasta Tercera Forma Normal (3FN) y se compone de las siguientes entidades principales:

| Tabla | Descripción |
| :--- | :--- |
| `rol` | Define los perfiles y permisos dentro del sistema. |
| `usuario` | Almacena las credenciales y datos básicos del personal autorizado. |
| `tipo_vehiculo` | Clasifica las categorías de vehículos permitidos en el parqueadero. |
| `vehiculo` | Registra los vehículos ingresados y su placa asociada. |
| `cupo` | Controla los espacios físicos disponibles y su estado actual. |
| `tarifa` | Establece los valores por fracción, hora o día según el tipo de vehículo. |
| `registro` | Documenta cada movimiento de entrada, salida y cobro realizado. |
| `log_auditoria` | Guarda el historial de acciones críticas para garantizar integridad y seguridad. |

---

## 📁 Estructura del Repositorio

```text
Proyecto_parking-automation-system/
├── database/          # Scripts SQL, modelo EER (.mwb) y diccionario de datos
├── backend/           # Lógica de negocio, API y conexión a MySQL
├── frontend/          # Vistas, componentes en Vue.js y estilos con Bootstrap
├── docs/              # Diagramas UML (Casos de uso, Clases, Paquetes) y documentación
├── .gitignore         # Archivos y carpetas excluidos del control de versiones
└── README.md          # Documentación principal del proyecto
