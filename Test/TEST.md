#  Test de Simulación de Compras

##  Descripción
Este documento contiene una serie de pruebas para simular procesos de compra dentro del sistema:

**Carrito → Detalle → Pedido → Transacción financiera**

---

##  Test 01 – Generar 1 compra completa

###  Paso 1: Ejecución
Se ejecutó el siguiente procedimiento:

```sql
CALL sp_simular_carrito(1, NULL, CURDATE());
```
![Verificación de datos](images/test01.png)
###  Paso 2: Verificación de integridad
Se comprobó la existencia de los registros vinculados en la base de datos.

![Verificación de datos](images/test01_1.png)

![Verificación de datos](images/test01_2.png)

![Verificación de datos](images/test01_3.png)

![Verificación de datos](images/test01_4.png)


---

##  Test 02 – Generar 10 compras (Perfumería)

Generar 10 compras de productos de la categoría **Perfumería**.

![Perfumería](images/test02.png)

---

##  Test 03 – Generar 100 compras (Año 2026)

Generar 100 compras en el año **2026**.

![Compras 2026](images/test03.png)

---

##  Test 04 – Generar 1000 compras (Ropa para mujer)

Generar 1000 compras de la categoría **Ropa para mujer**.

![Ropa mujer](images/test04.png)

---

## Test 05 – Generar 500 compras de la categoría (Ropa para hombre)

### Paso 1: Ejecución
Se generaron 500 compras de la categoría **Ropa para hombre** mediante el procedimiento almacenado correspondiente.

### Paso 2: Evidencia
Se verificó que los registros fueron creados correctamente en la base de datos.

![Ropa para hombre](Test/images/Test_5.png)

---

## Test 06 – Generar 10,000 compras en general

### Paso 1: Ejecución
Se generaron 10,000 compras en general para simular un volumen alto de transacciones.

### Paso 2: Evidencia
Se comprobó la correcta inserción de los registros.

![Test 06](Test/images/Test_6.png)

---

## Test 07 – Consulta integral (Vista)

### Objetivo
Generar una vista que muestre:

- Nombre completo del comprador
- Fecha de sesión
- Duración de la sesión
- Fecha de creación del carrito
- Total de productos del carrito
- Monto estimado del carrito
- Fecha del pedido
- Total de productos del pedido
- Estatus del pedido
- Fecha de pago
- Importe del pago
- Origen del pago
- Tiempo total del proceso de compra

### Evidencia

![Vista](Test/images/Test_7.png)

---

## Test 08 – Línea de tiempo

### Objetivo
Dado el **ID de un carrito**, mostrar el orden de selección de productos en función del tiempo.

### Evidencia

![Test 08](Test/images/Test_8.png)

---

## Test 09 – Métricas de tiempo

### Objetivo
Generar una consulta que calcule:

- Duración de la sesión
- Tiempo de selección de productos
- Tiempo de aprobación del pago

### Evidencia

![Test 09](Test/images/Test_9.png)

---

## Test 10 – Visualización

### Objetivo
Generar una visualización que muestre los pagos por origen.

### Evidencia

![Test 10](Test/images/Test_10.png)

---
