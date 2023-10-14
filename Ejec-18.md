# *Ejercicio 18*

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
