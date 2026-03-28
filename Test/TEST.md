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