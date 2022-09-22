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

La restricción de tipo `CHECK` permite especificar 

### Unique

### Primary Key

### Foreign Key

### Exclusion

122689