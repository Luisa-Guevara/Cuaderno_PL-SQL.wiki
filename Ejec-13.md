# *Ejercicio 13*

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
