# Consultas Básicas:

## *Ejercicio 1*

### Código:

```sql
SELECT * FROM CLIENTEPLSQL;
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*)  de la tabla CLIENTEPLSQL, asi pudiendo extraer toda la información de los clientes como es su ID, nombre, dirección y teléfono.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/fff68920-2fec-44df-9991-73e8b52bea71)

***

## *Ejercicio 2*

### Código:

```sql
SELECT * FROM AUTOPLSQL;
```
### Explicación:

Sentencia que extrae la información de todas las columnas (*)  de la tabla AUTOPLSQL, asi pudiendo extraer toda la información de los autos como es su ID, marca, modelo y año de salida al mercado.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/ea3a5e3a-b36e-4d6e-8f14-1fe51a4a09a1)

***
## *Ejercicio 3*

### Código:

```sql
SELECT * FROM ALQUILERPLSQL; 
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*) de la tabla ALQUILERPLSQL, así pudiendo extraer toda la información de los alquileres, como su ID, el ID del cliente que hizo el alquiler, ID del auto alquilado, fecha de inicio y cuándo terminó el alquiler, además del ID de reserva.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/53adc467-bb1c-498a-9abc-407f16436126)

***

## *Ejercicio 4*

### Código:

```sql
SELECT * FROM SUCURSALPLSQL;
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*)  de la tabla SUCURSALPLSQL, asi pudiendo extraer toda la información de las sucursales como es su ID, nombre, cuidad y país.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/1e969d61-f2b2-47f9-bcbf-b3a0f231688f)

***
## *Ejercicio 5*

### Código:

```sql
SELECT * FROM RESERVAPLSQL;
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*) de la tabla RESERVAPLSQL, así pudiendo extraer toda la información de los clientes, como es su ID, ID del cliente que realizó la reserva, ID de la sucursal donde se realizó la reserva y la fecha de esta reserva.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/a238e99d-5b2f-4d75-9831-b7208af9815d)

***
***
# Filtros y Ordenamiento:
## *Ejercicio 6*

### Código:

```sql
SELECT * FROM CLIENTEPLSQL WHERE NOMBRE LIKE '%Juan%';
```

### Explicación:

Esta sentencia extrae todos los datos de todas las columnas (*) de la tabla CLIENTEPLSQL. Sin embargo, se filtra para mostrar solo los registros en los que el campo 'NOMBRE' contiene la palabra 'Juan', de modo que se obtiene toda la información dada, pero solo de los clientes de nombre 'Juan'. En este caso, encontramos 3 registros que cumplen con esta condición.


### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/12da3581-6d01-4aa9-9c10-19cd222ce252)

***
## *Ejercicio 7*

### Código:

```sql
SELECT * FROM AUTOPLSQL WHERE MARCA = 'Toyota';
```

### Explicación:

Esta consulta extrae toda la información de todas las columnas (*) de la tabla AUTOPLSQL. Sin embargo, se aplica un filtro para mostrar solamente los registros en los cuales la marca del auto es 'Toyota'. En este caso, no se encontraron registros que cumplan con esta condición.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/a765752a-e76c-42bb-93a7-570bd78ba80e)

***
## *Ejercicio 8*

### Código:

```sql
SELECT * FROM ALQUILERPLSQL WHERE FECHA_INICIO >= '14-MAY-22';
```

### Explicación:

Esta sentencia extrae todos los datos de todas las columnas (*) de la tabla ALQUILERPLSQL. Sin embargo, se filtra para mostrar solo las reservas realizadas el ´14-MAY-2023´ o después. Se encontraron 50 registros que cumplían esta condición.


### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/97c5e0b4-161e-4535-8f0f-71e985d5161f)

***
## *Ejercicio 9*

### Código:

```sql
SELECT * FROM SUCURSALPLSQL WHERE PAIS LIKE '%Madrid%';
```

### Explicación:

Esta sentencia extrae todos los datos de todas las columnas (*) de la tabla SUCURSALPLSQL. Sin embargo, se realiza un filtro para mostrar únicamente las sucursales cuyo campo 'CIUDAD' contenga la palabra 'Madrid', ya que su ubicación podría no ser exactamente 'Madrid', sino que podría tener alguna otra indicación adicional. Para este caso ningún registro cumplió con esta condición.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/b7b35e9b-ea8c-4938-9877-1758cbee6e57)

***
## *Ejercicio 10*

### Código:

```sql
SELECT * FROM RESERVAPLSQL WHERE ID_CLIENTE = '79';
```

### Explicación:

Esta sentencia recupera todos los datos de todas las columnas de la tabla RESERVAPLSQL. Sin embargo, se agrega una condición para extraer únicamente las reservas realizadas por el cliente con el ID '79'. En este caso se econtraron 15 reservas hechas por este cliente.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/99f9080b-ee05-4dcd-a7bf-68196a9ac725)

***
***
# Join y Relaciones:
## *Ejercicio 11*

### Código:

```sql
SELECT
ID_ALQUILER,
FECHA_INICIO,
FECHA_FIN,
CLIENTEPLSQL.NOMBRE AS Nombre_cliente,
AUTOPLSQL.MARCA AS Marca_auto
FROM ALQUILERPLSQL
INNER JOIN CLIENTEPLSQL ON ALQUILERPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
INNER JOIN AUTOPLSQL ON ALQUILERPLSQL.ID_AUTO = AUTOPLSQL.ID_AUTO;
```

### Explicación:

Este consulta se utiliza para recuperar información específica de una base de datos. Se seleccionan ciertas columnas, como 'ID_ALQUILER', 'FECHA_INICIO' y 'FECHA_FIN', de la tabla 'ALQUILERPLSQL'. Además, se obtiene información adicional de otras tablas al unirlas utilizando la cláusula INNER JOIN. Esto se logra al escribir el nombre de la tabla seguido de un punto y luego el nombre de la columna que se desea extraer. En este caso, se unen las columnas mencionadas anteriormente con la tabla 'ALQUILERPLSQL', lo que permite combinar datos de diferentes tablas para obtener resultados completos.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/8e1e4281-cc3b-4b51-8e60-5e2f7552c8f2)

***
## *Ejercicio 12*

### Código:

```sql
SELECT c.NOMBRE
FROM CLIENTEPLSQL c
JOIN RESERVAPLSQL r ON c.ID_CLIENTE = r.ID_CLIENTE
JOIN SUCURSALPLSQL s ON r.ID_SUCURSAL = s.ID_SUCURSAL
WHERE s.NOMBRE = 'Anderson-Cuevas';
```

### Explicación:

Este código SQL realiza una consulta que une tres tablas: 'CLIENTEPLSQL', 'RESERVAPLSQL' y 'SUCURSALPLSQL', utilizando las llaves foráneas que relacionan las tablas. Luego, filtra las reservas que corresponden a la sucursal 'Anderson-Cuevas' y selecciona el nombre de los clientes que realizaron estas reservas. En este caso solo dos clientes hicieron reserva en este lugar.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/4b3cce21-b016-4622-98f7-80d8c329a7fe)

***
## *Ejercicio 13*

### Código:

```sql
SELECT
    CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE,
    AUTOPLSQL.MARCA AS MARCA_AUTO,
    AUTOPLSQL.MODELO AS MODELO_AUTO,
    AUTOPLSQL.ANO AS ANO_AUTO
FROM
    ALQUILERPLSQL
    JOIN CLIENTEPLSQL ON ALQUILERPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
    JOIN AUTOPLSQL ON ALQUILERPLSQL.ID_AUTO = AUTOPLSQL.ID_AUTO;
```

### Explicación:

Este código SQL realiza una consulta que une tres tablas: 'CLIENTEPLSQL', 'AUTOPLSQL' y 'ALQUILERPLSQL', utilizando las llaves foráneas que relacionan las tablas. Luego, filtra los clientes que alquilaron los autos, para luego devolver el nombre del cliente junto con toda la información del auto alquilado.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/1761740e-c2fb-4ea9-89b2-e6ee5c9462a1)

***
## *Ejercicio 14*

### Código:

```sql
SELECT
    CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE,
    SUCURSALPLSQL.CIUDAD AS CIUDAD_SUCURSAL,
    RESERVAPLSQL.*
FROM
    RESERVAPLSQL
    JOIN CLIENTEPLSQL ON RESERVAPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
    JOIN SUCURSALPLSQL ON RESERVAPLSQL.ID_SUCURSAL = SUCURSALPLSQL.ID_SUCURSAL;
```

### Explicación:
Este código SQL realiza una consulta que une tres tablas: 'CLIENTEPLSQL', 'RESERVAPLSQL' y 'SUCURSALPLSQL', utilizando las llaves foráneas que relacionan las tablas. Luego, se hace la relación de los ID de los clientes y las ciudades de las sucursales para buscar los nombres y unirlos junto con todos los detalles de las reservas.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/98855c0c-d711-479b-a304-782b49f28e25)

***
## *Ejercicio 15*

### Código:

```sql
SELECT NOMBRE
FROM CLIENTEPLSQL
WHERE ID_CLIENTE NOT IN (SELECT ID_CLIENTE FROM RESERVAPLSQL);
```

### Explicación:

Esta sentencia extrae los nombres de los clientes, en donde su ID no se encuentra en la relación de la tabla 'CLIENTEPLSQL' con 'RESERVAPLSQL'. En este caso solo una cliente no realizo reservas.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/c519e072-1b4a-4482-a62f-509a0646626d)


***
***
# Agregación y Agrupamiento:

## *Ejercicio 16*

### Código:

```sql
SELECT MARCA, COUNT(*) AS CANTIDAD
FROM AUTOPLSQL
GROUP BY MARCA;
```

### Explicación:

Esta sentencia SQL utiliza la cláusula GROUP BY para agrupar los registros de la tabla "Auto" por la columna "MARCA." Luego, se utiliza la función de agregación COUNT(*) para contar cuántos registros hay en cada grupo, es decir, cuántos autos de cada marca. El resultado será una tabla de marcas junto con la cantidad de autos de cada una.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/9f118728-5c20-47a6-a730-d865a0028a59)

***
## *Ejercicio 17*

### Código:

```sql
SELECT AVG(30.4375 * (fecha_fin - fecha_inicio)) AS DuracionPromedioEnDias
FROM ALQUILERPLSQL;
```

### Explicación:

La función MONTHS_BETWEEN calcula la diferencia en meses entre dos fechas. En este caso, calcula la diferencia en meses entre la fecha de finalización y la fecha de inicio de cada alquiler y luego se calcula el promedio.Además este promedio se multiplica por 30.4375 (promedio de días por mes) para obtener el promedio aproximado pero en días.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/89a78354-9318-42e9-a978-f77d5b1a05b0)

***
## *Ejercicio 18*

### Código:

```sql
SELECT SUCURSALPLSQL.NOMBRE AS NOMBRE_SUCURSAL, COUNT(RESERVAPLSQL.ID_RESERVA) AS TOTAL_RESERVAS
FROM SUCURSALPLSQL
LEFT JOIN RESERVAPLSQL ON SUCURSALPLSQL.ID_SUCURSAL = RESERVAPLSQL.ID_SUCURSAL
GROUP BY SUCURSALPLSQL.NOMBRE;
```

### Explicación:

Esta consulta utiliza una operación JOIN para combinar las tablas de 'SUCURSALPLSQL' y 'RESERVAPLSQL'. Luego, agrupa los resultados por el nombre de la sucursal y utiliza la función COUNT para contar el número total de reservas realizadas en cada sucursal.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/f4651b9b-ed1b-4d38-b308-8d126b30b549)

***
## *Ejercicio 19*

### Código:

```sql
SELECT CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE
FROM CLIENTEPLSQL
JOIN ALQUILERPLSQL ON CLIENTEPLSQL.ID_CLIENTE = ALQUILERPLSQL.ID_CLIENTE
GROUP BY CLIENTEPLSQL.NOMBRE
ORDER BY COUNT(ALQUILERPLSQL.ID_ALQUILER) DESC
FETCH FIRST 1 ROW ONLY;
```

### Explicación:

Esta consulta realiza un JOIN entre las tablas de 'CLIENTEPLSQL' y 'ALQUILERPLSQL', agrupa los resultados por el nombre del cliente y cuenta la cantidad de alquileres realizados por cada cliente. Luego, se ordena en orden descendente por la cantidad de alquileres y se selecciona el primer cliente (el que ha realizado la mayor cantidad de alquileres).

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/531d2590-d493-43ca-9760-541b86e5e69a)

***
## *Ejercicio 20*

### Código:

```sql
SELECT AVG(ANO) AS PROMEDIO_ANO_AUTOS
FROM AUTOPLSQL;
```

### Explicación:

Esta consulta calcula el promedio de los años de los autos en la tabla 'AUTOPLSQL' utilizando la función AVG. No es necesario realizar una operación de unión (JOIN) en este caso, ya que simplemente estamos calculando el promedio de una columna específica en una sola tabla.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/12aff399-6436-4b7c-8791-bff425c39956)

***
***
# Subconsultas:
## *Ejercicio 21*

### Código:

```sql
SELECT DISTINCT CLIENTEPLSQL.NOMBRE
FROM CLIENTEPLSQL
INNER JOIN RESERVAPLSQL ON CLIENTEPLSQL.ID_CLIENTE = RESERVAPLSQL.ID_CLIENTE;
```

### Explicación:

Esta consulta extrae los nombres de los clientes que han realizado al menos una reserva utilizando una combinación (join) entre las tablas CLIENTEPLSQL y RESERVAPLSQL. La cláusula DISTINCT se utiliza para evitar la repetición de nombres

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/8460f5c2-80a4-42dc-8d9b-ce9e7343f2a0)

***
## *Ejercicio 22*

### Código:

```sql
SELECT *
FROM AUTOPLSQL
WHERE ID_AUTO NOT IN (SELECT ID_AUTO FROM ALQUILERPLSQL);
```

### Explicación:

Esta sentencia extrae todos los datos de la tabla AUTOPLSQL para los autos que no tienen un ID de auto correspondiente en la tabla de alquileres. Esto identifica los autos que aún no han sido alquilados.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/d60be11d-104c-4d58-a5db-51ebf91cf6b4)

***
## *Ejercicio 23*

### Código:

```sql
SELECT CLIENTEPLSQL.NOMBRE
FROM CLIENTEPLSQL
INNER JOIN ALQUILERPLSQL ON CLIENTEPLSQL.ID_CLIENTE = ALQUILERPLSQL.ID_CLIENTE
GROUP BY CLIENTEPLSQL.NOMBRE
HAVING COUNT(ALQUILERPLSQL.ID_AUTO) > 1;
```

### Explicación:
Esta consulta identifica los clientes que han alquilado el mismo auto más de una vez. Utiliza un JOIN entre las tablas CLIENTEPLSQL y ALQUILERPLSQL, agrupa por nombre de cliente y utiliza la cláusula HAVING para contar los alquileres de un mismo auto y seleccionar solo aquellos con un recuento mayor que 1.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/b1ddc533-26dd-41aa-9c53-096c1a19bd61)

***
## *Ejercicio 24*

### Código:

```sql
SELECT C.nombre AS nombre_cliente
FROM ClientePLSQL C
JOIN AlquilerPLSQL A ON C.id_cliente = A.id_cliente
JOIN ReservaPLSQL R ON A.id_reserva = R.id_reserva
JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal
WHERE C.direccion = S.ciudad;
```

### Explicación:

La consulta está recuperando el nombre de los clientes que han realizado alquileres en la misma ubicación geográfica. Para lograrlo, se combinan las tablas `ClientePLSQL`, `AlquilerPLSQL`, `ReservaPLSQL` y `SucursalPLSQL` mediante las cláusulas JOIN, relacionando a los clientes con sus alquileres y las sucursales correspondientes. Luego, en la cláusula WHERE, se compara la dirección de los clientes con la ciudad de la sucursal para encontrar aquellos clientes cuya dirección coincide con la ciudad de la sucursal donde hicieron los alquileres, lo que indica que viven en la misma ciudad donde alquilaron un auto.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/82cef6d7-4d52-404b-a5a5-2d1439762164)

***
## *Ejercicio 25*

### Código:

```sql
SELECT AUTOPLSQL.MARCA, AUTOPLSQL.MODELO
FROM AUTOPLSQL
INNER JOIN ALQUILERPLSQL ON AUTOPLSQL.ID_AUTO = ALQUILERPLSQL.ID_AUTO
INNER JOIN RESERVAPLSQL ON ALQUILERPLSQL.ID_RESERVA = RESERVAPLSQL.ID_RESERVA
WHERE ALQUILERPLSQL.ID_SUCURSAL = RESERVAPLSQL.ID_SUCURSAL;
```

### Explicación:

Esta consulta identifica los autos que han sido alquilados en la misma sucursal donde se realizó una reserva. Realiza JOINs entre las tablas AUTOPLSQL, ALQUILERPLSQL y RESERVAPLSQL, y luego filtra aquellos donde el ID de sucursal en la tabla de alquileres coincide con el ID de sucursal en la tabla de reservas.

### Resultados:



***
***
# Actualizaciones y Eliminaciones:

## *Ejercicio 26*

### Código:

```sql
UPDATE CLIENTEPLSQL
SET DIRECCION = '9409 Alvarado Ramp, Port Matthewberg, Virginia 82642'
WHERE ID_CLIENTE = '631';
```

### Explicación:
Esta consulta actualiza la dirección de un cliente específico en la tabla CLIENTEPLSQL, donde id_cliente_especifico debe reemplazarse por el ID del cliente que deseas actualizar. En este caso se hizo la actualización de la dirección de la cliente con ID 631 (Jennifer Brown).

### Resultados:
- Dirección original
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/7b449d5b-7bb3-4c8c-8435-2d37479d7dc1)
- Actualización

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/6d9a5f14-2cdd-4b37-b06c-4a3cf70cff69)


- Dirección actualizada
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/57e3f475-757e-4d98-9753-373e8f378f6c)

***
## *Ejercicio 27*

### Código:

```sql
DELETE FROM AUTOPLSQL
WHERE ID_AUTO = 14;
```

### Explicación:
Esta consulta elimina un auto específico de la tabla AUTOPLSQL, donde id_auto debe señalar el ID que se desea eliminar en este caso el '14'-

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/4d54a330-3a7d-4d33-bfd1-caea5359127e)
Hay un salto entre el ID 13 al 15, dado que se elimino el 14
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/1b49b609-2c52-45c0-948e-bcc11dc441fe) 
***
## *Ejercicio 28*

### Código:

```sql
UPDATE ALQUILERPLSQL
SET FECHA_FIN = 'Nueva Fecha'
WHERE ID_RESERVA = id_reserva_a_actualizar;
```

### Explicación:
Esta consulta marca una reserva como completada actualizando la fecha de fin en la tabla ALQUILERPLSQL, donde id_reserva_a_actualizar debe reemplazarse por el ID de la reserva que deseas marcar como completada.En este caso se hizo la actualización del alquiler con ID 583

### Resultados:
- Antes de actualizar
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/ea26f07b-9f4c-4303-9fbc-b60b5cc43de2)
- Después de actualizar la fecha de fin
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/90ddffce-350a-420e-8eab-9ff88ac1b5b9)


***
## *Ejercicio 29*

### Código:

```sql
DELETE FROM ALQUILERPLSQL
WHERE ID_CLIENTE = id_cliente_especifico;
```

### Explicación:
Esta consulta elimina todas las reservas realizadas por un cliente específico en la tabla ALQUILERPLSQL, donde id_cliente_especifico debe reemplazarse por el ID del cliente cuyas reservas deseas eliminar. En este caso fue el '844'.

### Resultados:
- Antes de eliminar
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/a54a6ff9-4aaf-49c6-9065-cb44daf58597)
- Se elimino y ahora la primera fila es
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/7e38673a-aff9-4d2c-ab90-a0669609f3ce)

***
## *Ejercicio 30*

### Código:

```sql
UPDATE AUTOPLSQL
SET ANO = nuevo_ano
WHERE ID_AUTO = id_auto_especifico;
```

### Explicación:
Esta consulta actualiza el año de un auto específico en la tabla AUTOPLSQL, donde nuevo_ano debe reemplazarse por el año que deseas asignar y id_auto_especifico debe ser reemplazado por el ID del auto que deseas actualizar. En este caso se actualizo el auto con el ID '2'.

### Resultados:
- Antes de la actualización
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/72a93665-0dab-496c-9196-c5df9c934c7f)

- Después de la actualización
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/c50e8ee7-f9b1-4973-be0e-c4d9bdb5a21e)
