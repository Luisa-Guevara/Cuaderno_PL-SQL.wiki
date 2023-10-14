# *Ejercicio 14*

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
