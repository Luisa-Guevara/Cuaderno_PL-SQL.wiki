# *Ejercicio 19*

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
