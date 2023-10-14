# *Ejercicio 16*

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
