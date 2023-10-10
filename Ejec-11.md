# *Ejercicio 11*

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
