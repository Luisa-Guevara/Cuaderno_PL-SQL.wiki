# *Ejercicio 12*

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
