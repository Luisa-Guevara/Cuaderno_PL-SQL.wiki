# *Ejercicio 17*

### Código:

```sql
SELECT AVG(30.4375 * (fecha_fin - fecha_inicio)) AS DuracionPromedioEnDias
FROM ALQUILERPLSQL;
```

### Explicación:

La función MONTHS_BETWEEN calcula la diferencia en meses entre dos fechas. En este caso, calcula la diferencia en meses entre la fecha de finalización y la fecha de inicio de cada alquiler y luego se calcula el promedio.Además este promedio se multiplica por 30.4375 (promedio de días por mes) para obtener el promedio aproximado pero en días.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/89a78354-9318-42e9-a978-f77d5b1a05b0)
