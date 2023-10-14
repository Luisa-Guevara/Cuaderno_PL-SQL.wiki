## *Ejercicio 9*

### Código:

```sql
SELECT * FROM SUCURSALPLSQL WHERE PAIS LIKE '%Madrid%';
```

### Explicación:

Esta sentencia extrae todos los datos de todas las columnas (*) de la tabla SUCURSALPLSQL. Sin embargo, se realiza un filtro para mostrar únicamente las sucursales cuyo campo 'CIUDAD' contenga la palabra 'Madrid', ya que su ubicación podría no ser exactamente 'Madrid', sino que podría tener alguna otra indicación adicional. Para este caso ningún registro cumplió con esta condición.

### Resultados:
![image](https://github.com/Luisa-Guevara/Cuaderno_PL-SQL/assets/98427122/b7b35e9b-ea8c-4938-9877-1758cbee6e57)
