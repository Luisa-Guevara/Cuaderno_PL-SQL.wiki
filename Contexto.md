### Cuaderno PL-SQL

Este cuaderno contiene un total de 100 ejercicios diseñados para abordar diversas áreas de aprendizaje en consultas SQL utilizando Oracle Developer. Se divide en tres secciones, y en cada ejercicio se muestra el código utilizado, su respectiva explicación y los resultados obtenidos. A continuación, se presenta el código DDL de la base de datos utilizada para los ejercicios:

```sql
-- Tabla de clientes

CREATE TABLE ClientePLSQL (
    id_cliente NUMBER PRIMARY KEY,
    nombre VARCHAR2(50),
    direccion VARCHAR2(100),
    telefono VARCHAR2(15)
);

-- Tabla de autos

CREATE TABLE AutoPLSQL (
    id_auto NUMBER PRIMARY KEY,
    marca VARCHAR2(50),
    modelo VARCHAR2(50),
    ano NUMBER
);

-- Tabla de alquileres

CREATE TABLE AlquilerPLSQL (
    id_alquiler NUMBER PRIMARY KEY,
    id_cliente NUMBER,
    id_auto NUMBER,
    fecha_inicio DATE,
    fecha_fin DATE,
    id_reserva NUMBER,
    FOREIGN KEY (id_cliente) REFERENCES ClientePLSQL(id_cliente),
    FOREIGN KEY (id_auto) REFERENCES AutoPLSQL(id_auto),
    FOREIGN KEY (id_reserva) REFERENCES ReservaPLSQL(id_reserva)
);

-- Tabla de sucursales

CREATE TABLE SucursalPLSQL (
    id_sucursal NUMBER PRIMARY KEY,
    nombre VARCHAR2(50),
    ciudad VARCHAR2(50),
    pais VARCHAR2(50)
);

-- Tabla de reservas

CREATE TABLE ReservaPLSQL (
    id_reserva NUMBER PRIMARY KEY,
    id_cliente NUMBER,
    id_sucursal NUMBER,
    fecha_reserva DATE,
    FOREIGN KEY (id_cliente) REFERENCES ClientePLSQL(id_cliente),
    FOREIGN KEY (id_sucursal) REFERENCES SucursalPLSQL(id_sucursal)
);
```

