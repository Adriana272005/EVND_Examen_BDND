##### **TEST 01- 1. Validación de Registro de Usuarios**



**Nombre:** Reporte de Usuarios por Estatus

**Descripción:** Muestra cuántos usuarios hay en cada estado (Activo, Bloqueado, etc.)

**Objetivo:** Asegurar que los datos de acceso (email) sean realistas y tengan el formato correcto.



**Criterios de Aprobación:** Los correos deben contener "@" y tener un estatus "Activo".



**Estatus:** Exitoso



**Código SQL:**

SQL

SELECT estatus, COUNT(\*) AS total 

FROM usuarios 

GROUP BY estatus;

**Evidencias: "C:\\Users\\weila\\Downloads\\WhatsApp Image 2026-04-23 at 8.51.26 PM.jpeg"**

