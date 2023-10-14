# *Ejercicio 15*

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
