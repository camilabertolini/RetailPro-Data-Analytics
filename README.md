
# RetailPro | Proyecto de Data Analytics

## 1. Descripción del proyecto

RetailPro es un proyecto académico desarrollado en el marco de la formación en Data Analytics de Coderhouse.

El proyecto tiene como finalidad analizar el desempeño comercial de una empresa distribuidora de productos tecnológicos mediante el uso de consultas SQL sobre una base de datos relacional.

A través de diferentes módulos, se aborda la creación y validación de una base de datos, la elaboración de consultas orientadas a responder preguntas de negocio y la aplicación de técnicas avanzadas de consulta e integración de datos.

## 2. Objetivos del proyecto

### Objetivo general

Analizar el desempeño comercial de una empresa distribuidora de productos tecnológicos mediante consultas SQL, con el propósito de obtener información relevante para la toma de decisiones.

### Objetivos específicos

- Diseñar e implementar una base de datos relacional.
- Garantizar la integridad de los datos mediante claves primarias y foráneas.
- Validar la carga inicial de los registros.
- Analizar la facturación y el desempeño comercial de los productos.
- Identificar clientes recurrentes.
- Identificar clientes y productos sin ventas registradas.
- Integrar información de diferentes tablas mediante consultas SQL.
- Comparar la facturación entre distintos períodos.

## 3. Herramientas utilizadas

| Herramienta | Aplicación en el proyecto |
|---|---|
| Microsoft SQL Server | Gestión de la base de datos relacional. |
| SQL Server Management Studio (SSMS) | Desarrollo y ejecución de scripts SQL. |
| SQL | Creación, manipulación, validación y consulta de datos. |
| GitHub | Organización, documentación y control de versiones del proyecto. |

## 4. Estructura del repositorio

```text
RetailPro-Data-Analytics/
│
├── README.md
│
├── Modulo-3/
│   ├── README.md
│   └── ventas_tech_db.sql
│
├── Modulo-4/
│   ├── README.md
│   └── m4_consultas_negocio.sql
│
└── Modulo-5/
    ├── README.md
    └── m5_consultas_joins.sql
```

El archivo README.md principal proporciona una descripción general del proyecto y las instrucciones necesarias para reproducirlo.

Cada módulo cuenta con su propio archivo README.md y el script SQL correspondiente.

## 5. Base de datos

**Nombre:** `Ventas_Tech_DB`

La base de datos está compuesta por cuatro tablas relacionadas, que permiten almacenar y consultar información comercial.

| Tabla | Descripción | Registros iniciales |
|---|---|---:|
| `categorias` | Categorías de los productos. | 4 |
| `clientes` | Información de los clientes. | 5 |
| `productos` | Información de los productos tecnológicos. | 6 |
| `ventas` | Registros de las operaciones comerciales. | 10 |
| **Total** | | **25** |

Los registros iniciales de ventas corresponden a marzo de 2024.

La estructura utiliza claves primarias y foráneas para establecer relaciones entre las tablas y preservar la integridad referencial de los datos.

## 6. Desarrollo del proyecto

### Módulo 3 — Ingeniería de Datos

**Script:** [`ventas_tech_db.sql`](Modulo-3/ventas_tech_db.sql)

Este módulo constituye la base estructural del proyecto. Su objetivo es preparar la base de datos sobre la cual se desarrollan los análisis posteriores.

Incluye:

- Creación de las cuatro tablas.
- Definición de claves primarias y foráneas.
- Carga de los registros iniciales.
- Validación de los datos incorporados.

La correcta ejecución de este módulo es un requisito para realizar las consultas de los módulos siguientes.

[Ver documentación del Módulo 3](Modulo-3/README.md)

### Módulo 4 — Consultas SQL de negocio

**Script:** [`m4_consultas_negocio.sql`](Modulo-4/m4_consultas_negocio.sql)

Este módulo se centra en la elaboración de consultas SQL orientadas al análisis comercial y a la obtención de información relevante para la toma de decisiones.

| Consulta | Objetivo |
|---|---|
| Resumen ejecutivo mensual | Obtener una visión general del desempeño comercial mensual. |
| Top 5 productos por facturación | Identificar los cinco productos con mayor facturación. |
| Clientes recurrentes | Identificar clientes con más de una venta registrada. |
| Comparación respecto del promedio | Comparar la facturación de los productos respecto del promedio de facturación por producto. |

[Ver documentación del Módulo 4](Modulo-4/README.md)

### Módulo 5 — Consultas avanzadas

**Script:** [`m5_consultas_joins.sql`](Modulo-5/m5_consultas_joins.sql)

Este módulo profundiza el análisis mediante la integración de información de distintas tablas y la utilización de operaciones avanzadas de SQL.

| Consulta | Operación SQL | Objetivo |
|---|---|---|
| Integración de información comercial | `INNER JOIN` | Relacionar ventas, clientes, productos y categorías. |
| Clientes sin ventas | `LEFT JOIN` | Identificar clientes que no poseen ventas registradas. |
| Productos sin ventas | `LEFT JOIN` | Identificar productos que no poseen ventas registradas. |
| Facturación por quincena | `UNION ALL` | Comparar la facturación correspondiente a cada quincena. |

[Ver documentación del Módulo 5](Modulo-5/README.md)

## 7. Instrucciones de ejecución

### 7.1. Requisitos previos

Para reproducir el proyecto es necesario contar con:

- Microsoft SQL Server 2016 o posterior, instalado y disponible.
- SQL Server Management Studio (SSMS).
- Acceso a los archivos SQL del repositorio.
- Permisos suficientes para crear una base de datos, crear y eliminar tablas, insertar registros y ejecutar consultas.

### 7.2. Obtener los archivos del repositorio

Descargar o clonar el repositorio desde GitHub, conservando su estructura de carpetas y archivos.

Abrir SQL Server Management Studio y establecer una conexión con una instancia de Microsoft SQL Server.

### 7.3. Crear la base de datos

El script del Módulo 3 comienza con la instrucción `USE Ventas_Tech_DB` y no incluye una instrucción `CREATE DATABASE`.

Por este motivo, es necesario crear previamente la base de datos si todavía no existe.

Abrir una nueva ventana de consulta en SSMS y ejecutar:

```sql
IF DB_ID(N'Ventas_Tech_DB') IS NULL
BEGIN
    CREATE DATABASE Ventas_Tech_DB;
END;
GO

USE Ventas_Tech_DB;
GO
```

Esta instrucción permite crear la base de datos únicamente cuando no existe y establecerla como contexto de trabajo.

### 7.4. Ejecutar los scripts SQL

Los scripts deben ejecutarse en el siguiente orden:

| Orden | Módulo | Archivo |
|---:|---|---|
| 1 | Módulo 3 | `Modulo-3/ventas_tech_db.sql` |
| 2 | Módulo 4 | `Modulo-4/m4_consultas_negocio.sql` |
| 3 | Módulo 5 | `Modulo-5/m5_consultas_joins.sql` |

#### Paso 1 — Ingeniería de Datos

1. Abrir el archivo `ventas_tech_db.sql` en SSMS.
2. Verificar que la base de datos `Ventas_Tech_DB` exista.
3. Ejecutar el script completo.
4. Comprobar que las tablas y los registros se hayan creado correctamente mediante las instrucciones de validación de la sección 8.

> [!WARNING]
> El script del Módulo 3 utiliza `DROP TABLE IF EXISTS` antes de crear las tablas. Su reejecución puede eliminar las tablas existentes y los datos almacenados en ellas.
> Se recomienda utilizar una base de datos destinada exclusivamente al proyecto académico y evitar su ejecución sobre bases de datos que contengan información que se desee conservar.

#### Paso 2 — Consultas SQL de negocio

1. Abrir el archivo `m4_consultas_negocio.sql` en SSMS.
2. Verificar que el contexto de ejecución sea `Ventas_Tech_DB`.
3. Ejecutar las consultas del módulo.
4. Revisar los resultados obtenidos para cada consulta de negocio.

#### Paso 3 — Consultas avanzadas

1. Abrir el archivo `m5_consultas_joins.sql` en SSMS.
2. Verificar que el contexto de ejecución sea `Ventas_Tech_DB`.
3. Ejecutar las consultas del módulo.
4. Revisar los resultados de las operaciones de integración, identificación de registros sin ventas y comparación temporal.

## 8. Validación de los datos

Una vez ejecutado el script del Módulo 3, se recomienda realizar las siguientes comprobaciones antes de continuar con los análisis.

### 8.1. Verificación de la existencia de las tablas

Ejecutar la siguiente consulta:

```sql
USE Ventas_Tech_DB;
GO

SELECT
    TABLE_SCHEMA,
    TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
    AND TABLE_NAME IN (
        'categorias',
        'clientes',
        'productos',
        'ventas'
    )
ORDER BY TABLE_NAME;
```

El resultado esperado es la identificación de las cuatro tablas que conforman la base de datos:

- categorias
- clientes
- productos
- ventas

### 8.2. Validación de la cantidad de registros

Ejecutar las siguientes consultas:

```sql
SELECT COUNT(*) AS total_categorias
FROM categorias;

SELECT COUNT(*) AS total_clientes
FROM clientes;

SELECT COUNT(*) AS total_productos
FROM productos;

SELECT COUNT(*) AS total_ventas
FROM ventas;
```

Los resultados esperados después de la carga inicial son:

| Tabla | Cantidad esperada |
|---|---:|
| categorias | 4 |
| clientes | 5 |
| productos | 6 |
| ventas | 10 |
| **Total** | **25** |

Si las cantidades obtenidas no coinciden con los valores esperados, se deberá revisar la ejecución del script del Módulo 3 antes de continuar con los módulos siguientes.

### 8.3. Verificación del contenido de las tablas

Para inspeccionar los registros incorporados, ejecutar:

```sql
SELECT * FROM categorias;

SELECT * FROM clientes;

SELECT * FROM productos;

SELECT * FROM ventas;
```

Estas consultas permiten revisar el contenido de cada tabla y comprobar que los diez registros iniciales de ventas correspondan a marzo de 2024.

### 8.4. Verificación de claves primarias y foráneas

Para comprobar la existencia de las restricciones de integridad referencial definidas en la base de datos, ejecutar:

```sql
SELECT
    TABLE_NAME,
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE CONSTRAINT_TYPE IN ('PRIMARY KEY', 'FOREIGN KEY')
    AND TABLE_NAME IN (
        'categorias',
        'clientes',
        'productos',
        'ventas'
    )
ORDER BY TABLE_NAME, CONSTRAINT_TYPE;
```

Esta consulta permite verificar las claves primarias y foráneas definidas en las tablas del proyecto.

Una vez completadas las validaciones, se podrá continuar con las consultas correspondientes a los módulos 4 y 5.

### 8.5. Resultados comerciales esperados

Al ejecutar las consultas de los módulos 4 y 5 sobre los datos iniciales del proyecto, se esperan los siguientes resultados de referencia:

| Indicador | Resultado esperado |
|---|---:|
| Período analizado | Marzo de 2024 |
| Registros de ventas | 10 |
| Facturación total | $6.444,00 |
| Ticket promedio por registro | $644,40 |
| Producto líder en facturación | ID 1 — Laptop Pro 15 |
| Facturación del producto líder | $3.600,00 |
| Clientes sin ventas | 0 |
| Productos sin ventas | 0 |

Estos indicadores permiten comprobar la reproducibilidad de los análisis comerciales realizados con los registros iniciales.

## 9. Alcance y limitaciones del proyecto

RetailPro aborda distintas etapas de un proyecto de análisis de datos mediante SQL:

- Ingeniería y estructuración de datos.
- Carga y validación de registros.
- Consultas orientadas a preguntas de negocio.
- Integración de información mediante relaciones entre tablas.
- Comparación de indicadores comerciales.

El alcance de los análisis se encuentra limitado a los registros disponibles en la base de datos. La carga inicial contiene diez ventas correspondientes a marzo de 2024, por lo que los resultados deben interpretarse dentro de ese contexto.

### Limitaciones técnicas y metodológicas

- La agrupación mensual utiliza `MONTH(fecha_venta)` y no distingue entre años. Si se incorporan ventas de otros años, será necesario ampliar el criterio de agrupación.
- La comparación por quincena utiliza el día del mes y no distingue entre meses ni años.
- La cantidad de pedidos se calcula mediante `COUNT(*)`, que contabiliza registros de ventas. Su interpretación como cantidad de pedidos requiere que cada registro represente un pedido individual.
- Las consultas de clientes y productos sin ventas devuelven cero registros con los datos iniciales, debido a que todos los clientes y productos poseen ventas registradas. Este resultado no representa un error en las consultas.
- Los datos disponibles no permiten establecer tendencias comerciales ni evaluar la estacionalidad.

## 10. Autora

**Camila Bertolini**

Proyecto académico de Data Analytics — Coderhouse.

