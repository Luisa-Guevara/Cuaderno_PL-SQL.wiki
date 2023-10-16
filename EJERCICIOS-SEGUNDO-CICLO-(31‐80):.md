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

Esta consulta seleccionará el nombre del cliente y la cantidad de alquileres, ordenará los resultados en orden descendente según el número de alquileres y luego seleccionará la fila con el valor más alto, el error se encuentra en que el comando 'LIMIT 1',no es compatible con

### Resultados:

***

## *Ejercicio 46*

### Código:

```sql

```

### Explicación:



### Resultados:

***

## *Ejercicio 47*

### Código:

```sql

```

### Explicación:



### Resultados:

***

## *Ejercicio 48*

### Código:

```sql

```

### Explicación:



### Resultados:

***

## *Ejercicio 49*

### Código:

```sql

```

### Explicación:



### Resultados:

***

## *Ejercicio 4*

### Código:

```sql

```

### Explicación:



### Resultados:

***

## *Ejercicio 4*

### Código:

```sql

```

### Explicación:



### Resultados:




