# Creando tablas

## Restricciones (Constraints)

En _**PostgreSQL**_ existen 6 tipos de restricciones, en inglés _constraints_, que nos ayudan a tener control sobre la información en las tablas, un mensaje de error será lanzado si alguna restricción es violada cuando se inserta o actualiza una fila. Estas resctricciones son las siguientes: `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` y `EXCLUSION`.

Las restricciones pueden ser declaradas a nivel de columna donde es posible indicar más de un tipo, no existe un orden explícito en el que deban ser declaradas.

```
CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric NOT NULL CHECK (price > 0)
);
```

También es posible declarar las restricciones a nivel de tabla en cuyo caso deberá indicarse entre la declaración de las columnas, es recomendable hacer este tipo de declaración una vez definidas la totalidad de columnas de la tabla.

```
CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric NOT NULL,
    CHECK (price > 0)
);
```

Es posible definir un nombre para la restricción, esto ayuda a identificar el mensaje de error que es recibido al momento de incurrir en la restricción, en este caso se debe utilizar la palabra reservada `CONSTRAINT`.

```

CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric NOT NULL,
    CONSTRAINT positive_price CHECK (price > 0)
);
``` 

Diferencia de errores entre una restricción sin identificar y una con nombre:

```
ERROR:  new row for relation "products" violates check constraint "products_price_check"

ERROR:  new row for relation "products" violates check constraint "positive_price"
```

### Not Null

La restricción de tipo `NOT NULL` especifica que la columna de la tabla no acepta el valor `NULL`, con ello se evita que datos relevantes sean omitidos cuando se registra o se actualiza una fila en la tabla. La declaración de la restricción `NOT NULL` siempre se declara a nivel de columna y no es posible declararla con un nombre explicito.

```
CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric
);
```
No es necesario declarar cuando una columna puede recibir el valor `NULL`, _**PostgreSQL**_ asignará este valor en caso que no sea declarado explicitamente en las columnas que no tienen dicha restricción. 

### Check

La restricción de tipo `CHECK` permite especificar que el valor de una columna debe satisfacer una expresión lógica para poder insertar o actualizar la fila. Toma de ejemplo la definición de la siguiente tabla:

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0),
    discount_price numeric CHECK (discount_price > 0)
);
```
En este caso, tanto la columna `price` como la columna `discount_price` incluyen una restricción `CHECK` para evitar registrar valores negativos, cuando se inserte una nueva fila, _**PostgreSQL**_ validará la expresión lógica y deterinará si el registro será incluido en la tabla. Supongamos entonces que además de prevenir que los campos númericos sean negativos queremos evitar que `discount_price` sea mayor que el valor de la columna `price` entonces podremos declarar la restricción de la siguiente manera:

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric,
    CHECK (price > 0),
    discount_price numeric,
    CHECK (discount_price > 0 AND price > discount_price)
);
```
En este nuevo ejemplo las declaraciones de las restricciones están al nivel de la tabla, definir de una manera u otra es indistinto en _**PostgreSQL**_, dependerá del diseñador de la base de datos elegir la forma en la que las restricciones deberán ser definidas. Un último ejemplo de para este caso donde se combinan los dos tipos de declaración: 

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0),
    discount_price numeric CHECK (discount_price > 0),
    CONSTRAINT valid_discount CHECK (price > discount_price)
);
```
Se recomienda que las validaciones de tipo `CHECK` se hagan con información de la misma tabla, evite consultar columnas de otras tablas, en su lugar puede hacer uso de restricciones de tipo `FOREIGN KEY`. Recuerde que no es posible utilizar funciones definidas por el usuario dentro de la expresión lógica a validar.

### Unique

La restricción `UNIQUE` declara que el valor de una columna no deberá repetirse entre las filas de la tabla. Al igual que la restricción `CHECK` es posible declarar la restricción a nivel de campo o a nivel de tabla, a continuación un ejemplo:

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric,
    UNIQUE (product_no)
);
```
Es posible definir una restricción de tipo `UNIQUE` a partir de una combinación de valores de un grupo de columnas 

### Primary Key

### Foreign Key

### Exclusion

122689