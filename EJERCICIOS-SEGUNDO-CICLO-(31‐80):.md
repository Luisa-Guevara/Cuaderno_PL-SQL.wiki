## *Ejercicio 31*

### Código:

```sql
SELECT * FROM CLIENTEPLSQL;
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*)  de la tabla CLIENTEPLSQL, asi pudiendo extraer toda la información de los clientes como es su ID, nombre, dirección y teléfono.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/fff68920-2fec-44df-9991-73e8b52bea71)

***

## *Ejercicio 32*

### Código:

```sql
SELECT * FROM AUTOPLSQL;
```
### Explicación:

Sentencia que extrae la información de todas las columnas (*)  de la tabla AUTOPLSQL, asi pudiendo extraer toda la información de los autos como es su ID, marca, modelo y año de salida al mercado.

### Resultados:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/ea3a5e3a-b36e-4d6e-8f14-1fe51a4a09a1)

***
## *Ejercicio 33*

### Código:

```sql
SELECT * FROM ALQUILERPLSQL; 
```

### Explicación:

Sentencia que extrae la información de todas las columnas (*) de la tabla ALQUILERPLSQL, así pudiendo extraer toda la información de los alquileres, como su ID, el ID del cliente que hizo el alquiler, ID del auto alquilado, fecha de inicio y cuándo terminó el alquiler, además del ID de reserva.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/53adc467-bb1c-498a-9abc-407f16436126)

***

## *Ejercicio 34*

### Código:

```sql
SELECT c.nombre, a.marca, a.modelo 
FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente;
```

### Explicación:
La sentetencia une dos tablas, 'ClientePLSQL' y 'AlquilerPLSQL', para extraer información sobre los clientes y los autos que han sido alquilados por esos clientes. Sin embargo, parece que está generando un error debido a la referencia a una columna inexistente, "a.modelo". Esto puede deberse a que la información sobre los autos se encuentra en una tabla llamada 'AUTOPLSQL' que no está siendo incluida en la consulta.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/982e3e47-aaf3-4125-98ec-15a880a18b2a)

***

## *Ejercicio 35*

### Código:

```sql
SELECT a.marca, a.modelo, a.ano
FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 
```

### Explicación:
La sentencia selecciona y muestra la marca, modelo y año de los autos que han sido alquilados, tomando la información de las tablas 'AutoPLSQL' y 'AlquilerPLSQL' mediante la unión de ambas tablas a través de la columna 'id_auto'.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/71228d49-c502-483a-b13f-c2847e56b141)

***

## *Ejercicio 36*

### Código:

```sql
SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 
```

### Explicación:
Esta sentencia recupera todos los registros de la tabla 'AlquilerPLSQL' en los cuales el ID del cliente sea igual a 1. Sin embargo, en este caso, ninguno de los clientes tiene ese ID.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/4f055da3-929d-4ce1-bd44-a4c4aec66418)

***

## *Ejercicio 37*

### Código:

```sql
SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 
```

### Explicación:
Esta sentencia recupera todos los registros de la tabla 'AlquilerPLSQL' en los cuales el ID del auto sea igual a 1. Sin embargo, en este caso, ninguno de los autos tiene ese ID.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/98c9dbc0-13d3-4669-9129-1da70261c5d0)

***

## *Ejercicio 38*

### Código:

```sql
SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;
```

### Explicación:
Esta sentencia recupera todos los registros de la tabla 'AlquilerPLSQL' en los cuales el ID de la sucursal sea 1. Pero se presenta un error ya que esta tabla no cuenta con este atributo.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/9b0d4dcb-995f-45fa-8e72-dc96ae0efc0d)

***

## *Ejercicio 39*

### Código:

```sql
SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 
```

### Explicación:
Esta sentencia extrae información de la tabla 'AlquilerPLSQL', filtrando las columnas donde la fecha de inicio sea igual a '27-SEP-23'. Sin embargo, se genera un error de sintaxis debido a que el formato de fecha esperado es '27-SEP-23' en lugar de '2023-09-27', ya que se utiliza el formato (día-mes-año) en lugar de (año-mes-día).


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/fcd17311-214c-403e-8f1a-5bdde566833c)

***

## *Ejercicio 40*

### Código:

```sql
SELECT COUNT(*) FROM AlquilerPLSQL;
```

### Explicación:
Esta sentencia cuenta el número total de registros en la tabla 'AlquilerPLSQL' y devuelve ese valor como resultado.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/6807dc1c-8bf2-4b18-b60a-114144b6713b)

***

## *Ejercicio 41*

### Código:

```sql
SELECT c.nombre FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal 
WHERE s.nombre = 'Sucursal Central';
```

### Explicación:
La sentencia selecciona el nombre de los clientes que han realizado alquileres en la 'Sucursal Central'. Para lograrlo, la consulta combina información de tres tablas: 'ClientePLSQL', 'AlquilerPLSQL' y 'SucursalPLSQL'. Se filtran los registros en los que la sucursal del alquiler coincide con 'Sucursal Central', y luego se muestra el nombre de los clientes correspondientes. Pero esta sentencia presenta un error al unir 'AlquilerPLSQL' y 'SucursalPLSQL', dado que no tienen una llave foránea que las una.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/a07c80d9-f9f7-4db5-b752-978d2ae70b0d)

***

## *Ejercicio 42*

### Código:

```sql
SELECT a.marca, a.modelo FROM AutoPLSQL a
```

### Explicación:
Esta sentencia extrae la información del modelo y de la marca d elos autros registrados en la tabla 'AutoPLSQL' a la cuál se le pone el alias de 'a'.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/39d7c1ae-1e7c-453b-8843-a227b8fa97c6)

***

## *Ejercicio 43*

### Código:

```sql
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE al.id_cliente = 1 
AND al.fecha_inicio = '2023-09-27';
```

### Explicación:
Esta consulta seleccionará la marca y el modelo de autos alquilados por el cliente con ID 1 y cuya fecha de inicio sea el 27 de septiembre de 2023. Pero se presenta un error dado que  la sentenciano es válida como una única consulta SQL. La cláusula JOIN debe ser parte de una consulta completa que incluye una selección de columnas (mediante SELECT) o alguna otra operación. La cláusula WHERE también debe ir dentro de una consulta válida. Entonces es como si se estuvieran ejecutando fragmentos de código SQL sin un contexto adecuado.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/4e90242e-7152-44d6-8c92-77b794d1f3cf)


***

## *Ejercicio 44*

### Código:

```sql
SELECT * FROM AlquilerPLSQL 
WHERE fecha_fin - fecha_inicio > 7;
```

### Explicación:
Extrae la información de los alquileres que hayan durado mas de 7 dias.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/73daae04-e378-4b21-ba54-0cf98a62fa1f)

***

## *Ejercicio 45*

### Código:

```sql
SELECT c.nombre, COUNT(*) AS numero_alquileres 
FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

### Explicación:

Esta consulta seleccionará el nombre del cliente y la cantidad de alquileres, ordenará los resultados en orden descendente según el número de alquileres y luego seleccionará la fila con el valor más alto, el error se encuentra en que el comando 'LIMIT 1',  no es compatible con el sistema operativo qeu se esta utilizando que en este caso es Oracle.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/ae66e35d-0e8f-4a24-8d24-4172c44bf300)

***

## *Ejercicio 46*

### Código:

```sql
SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres 
FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;
```

### Explicación:

Esta consulta proporciona la marca y modelo del auto que ha sido alquilado con mayor frecuencia, basándose en los datos de la tabla 'AlquilerPLSQL'. De igual forma que en el ejercicio anterior, el error se encuentra en que el comando 'LIMIT 1',  no es compatible con el sistema operativo qeu se esta utilizando que en este caso es Oracle.


### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/8775f333-7e6f-428d-87cd-0685680cd034)
***

## *Ejercicio 47*

### Código:

```sql
SELECT s.nombre, COUNT(*) AS numero_alquileres 
FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal 
GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;
```

### Explicación:
Esta consulta busca el nombre de la sucursal y cuenta cuántos alquileres se han realizado en cada sucursal. Luego, ordena las sucursales en orden descendente según el número de alquileres y selecciona la primera fila (LIMIT 1), lo que significa que devuelve la sucursal con el mayor número de alquileres. Presenta el mismo error de compatibilidad del comando 'LIMIT 1' con Oracle.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/bba9e614-e68e-4ce3-8c50-9ff70595d983)

***

## *Ejercicio 48*

### Código:

```sql
SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres 
FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) 
ORDER BY numero_alquileres DESC LIMIT 1;
```

### Explicación:
Esta consulta calculará el mes con el mayor número de alquileres y mostrará ese resultado. Pero dado que anteriormente se mostros que 'LIMIT 1' no es compatible con Oracle, realice una modificación en el codigo con la misma funcionalidad pero que sea compatible con Oracle
'''sql
SELECT mes, numero_alquileres
FROM (
  SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres,
         RANK() OVER (ORDER BY COUNT(*) DESC) AS ranking
  FROM AlquilerPLSQL
  GROUP BY EXTRACT(MONTH FROM fecha_inicio)
)
WHERE ranking = 1;
'''

### Resultados:
- Código original:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/d2a9f4a6-e810-440e-941a-1614602919fd)

- Con la modificación que realice:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/a59c2f09-34b9-4126-8f82-2ab5659a84ff)

***

## *Ejercicio 49*

### Código:

```sql
SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, 
COUNT(*) AS numero_alquileres FROM AlquilerPLSQL 
GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio)
ORDER BY numero_alquileres DESC LIMIT 1;
```

### Explicación:
Esta consulta calculará el día de la semana y el número de alquileres para cada día, ordenará los resultados en orden descendente según el número de alquileres y seleccionará el día de la semana con el mayor número de alquileres. A causa de que 'LIMIT 1', no funciona, modifque el código para que fuera compatible y quedo asi.

'''sql
SELECT dia_semana, numero_alquileres
FROM (
  SELECT TO_CHAR(fecha_inicio, 'D') AS dia_semana, COUNT(*) AS numero_alquileres
  FROM AlquilerPLSQL
  GROUP BY TO_CHAR(fecha_inicio, 'D')
  ORDER BY numero_alquileres DESC
)
WHERE ROWNUM = 1;
'''
### Resultados:
- Código original:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/f6e07d2c-bbe1-4f6e-b7b8-d45c91f586d1)


- Con la modificación que realice:

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/393799fd-eda6-4d25-849e-1d8b31bee410)

***

## *Ejercicio 50*

### Código:

```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;
```

### Explicación:
Esta consulta selecciona todos los campos de la tabla 'AlquilerPLSQL', ordena los resultados en orden descendente según el precio y luego selecciona la primera fila utilizando ROWNUM. Esto te dará la fila con el precio más alto. Ya que ocasionaba error por el comando que no es compatible, se modifico de la siguiente forma.

'''sql
SELECT *
FROM (
  SELECT *
  FROM AlquilerPLSQL
  ORDER BY precio DESC
)
WHERE ROWNUM = 1;
'''
Pero cuando se hizo la modificación para que fuera compatible con la Base de Datos, se puede observar qeu existe otro problema y es que tratando de ordenar los precios información que no se encuentra en la tabla 'AlquilerPLSQL'
### Resultados:
- Original

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/c7022c64-39af-4d74-b760-32b968bb4bda)

- Modificado

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/da97f519-67db-41dc-ae8b-72e9aa90b1e2)

***

## *Ejercicio 51*

### Código:

```sql
SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;
```

### Explicación:

Esta consulta selecciona todos los campos de la tabla 'AlquilerPLSQL', ordena los resultados en orden ascendiente según el precio y luego selecciona la primera fila utilizando ROWNUM. Esto te dará la fila con el precio más alto. Ya que ocasionaba error por el comando que no es compatible, se modifico de la siguiente forma.

'''sql
SELECT *
FROM (
  SELECT *
  FROM AlquilerPLSQL
  ORDER BY precio ASC
)
WHERE ROWNUM = 1;
'''
Pero cuando se hizo la modificación para que fuera compatible con la Base de Datos, se puede observar qeu existe otro problema y es que tratando de ordenar los precios información que no se encuentra en la tabla 'AlquilerPLSQL'
### Resultados:

### Resultados:
- Original

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/511b0be0-b1f3-4fac-9224-527b54661913)

-Modificado

![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/bd58a69b-b242-42a0-b792-b25a582200ea)


