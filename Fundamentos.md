# Desde lo básico
Lectura para recordar los fundamentos de las _queries_, quizá encuentres algo interesante aquí.

## Consultado tablas
Para obtener información de las tablas de nuestra base de datos es necesario consultar usando el comando `SELECT`, la sintaxis básica es:
```
SELECT
    select_list
FROM
    table_name;
```
* Donde `select_list` es una lista de uno o más columnas de la tabla `table_name`, es necesario que los nombres de las columnas estén separadas por una coma (`,`), si se requiere recuperar todas las columnas se puede usar el carácter comodín asterisco (`*`). Es posible que en lugar de una columna se indique un valor literal o una expresión que será evaluada al ejecutarse la _query_.
* `table_name` es el nombre de la tabla de la cual se extraerá la información, en algunos casos se podrá omitir para ejecutar expresiones.

Debes saber que _**PostgreSQL**_ evalúa la sentencia `FROM` antes de `SELECT` por lo que se inicialmente se busca la tabla `table_name` y luego se evalúa el `select_list`. El archivo [select_basic](https://github.com/codesmasher/ejemplo-postgresql/blob/development/querying/select_basic.sql) presenta de forma sencilla un ejemplo de uso del `SELECT`.

### Uso de alias en las columnas
Se puede agregar un _alias_ a las columnas resultantes de una _query_, existe tres sintaxis para hacerlo:
```
-- Usar AS (método recomendado)
SELECT column_name AS column_alias;

-- Dejar que Postgresql lo infiera
SELECT column_name column_alias;

-- Usar un alias con espacios en blanco 
SELECT column_name AS "column alias";
```

Los _alias_ te permiten cambiar el nombre de alguna columna del `select_list` esto es efectivo cuando, por ejemplo, dos o más tablas de la _query_ comparten el mismo nombre de una (o varias) columnas, otro caso es cuándo se incluye un valor literal o se evalúa una expresión. El archivo [select_column_alias](https://github.com/codesmasher/ejemplo-postgresql/blob/development/querying/select_column_alias.sql) contiene una revisión del query anterior donde se incluyen _alias_.

## Ordenar resultados
Cuando se consulta una tabla la sentencia `SELECT` devuelve las filas sin un orden específico, para ordenar los resultados se debe usar la sentencia `ORDER BY`.

El ordenamiento de los datos puede ser de manera ascendente, es decir de la '`A`' a la '`Z`' o del '`0`' al '`9`' o descendente, en sentido inverso. Para efectuar el ordenamiento de los datos es necesario incluir en el _query_ las expresiones que servirán para dicho fin, la sintaxis básica es:
```
SELECT
    select_list
FROM
    table_name
ORDER BY
    sort_expression1 [ASC | DESC],
    ...
    sort_expressionN [ASC | DESC];
```

En este caso `sort_expression` puede ser una columna o una expresión con la cual se ordenarán los datos, si lo requieres podrás usar más de una columna para el ordenamiento, solo hay que separar usando comas (`,`). Las palabras claves `ASC` y `DESC` indican el ordenamiento ascendente o descendente respectivamente, puedes omitir el uso de `ASC` ya que es el ordenamiento por defecto de _**PostgreSQL**_.

Cuando se incluye la sentencia `ORDER BY` _**PostgreSQL**_ ejecuta las consultas en el siguiente orden, primero revisa que exista la tabla indicada en el `FROM`, después evalúa las expresiones o los campos del `SELECT` y al final realiza el ordenamiento de acuerdo a lo indicado por el `ORDER BY`. En caso de utilizar _alias_ en las columnas, podrás referirte a ellos dentro del `ORDER BY`.

Cabe mencionar que las columnas indicadas para el ordenamiento pueden o no estar incluidas en el `SELECT` y viceversa. El archivo [select_order_by](https://github.com/codesmasher/ejemplo-postgresql/blob/development/querying/select_order_by.sql) contiene un ejemplo de cómo ordenar los resultados de un _query_. 

### El problema con los NULLs
Cuando se omite un valor en una columna de una tabla _**PostgreSQL**_ inserta en su lugar el valor `NULL`, este valor sirve para representar un valor nulo, que no es lo mismo a una cadena vacía `''` para el caso de los campos de texto o al número cero `0` en el caso de los numéricos.

En algunos casos podemos tener errores inesperados al no tomar en cuenta dichos valores nulos al momento de ordenar los datos.

Supongamos que, debemos obtener los datos de los clientes ordenados por la fecha de su última visita a nuestro negocio, de la fecha más reciente hasta la más antigua, en este ejemplo _**PostgreSQL**_ pondrá en primer lugar los clientes que no tienen su visita registrada, aquellos que su campo `last_update` es `NULL`. Esto ocurre debido a que por defecto el ordenamiento `DESC` colocará los valores `NULL` al principio.

El ordenamiento `ASC`coloca los valores `NULL` al final, el comportamiento por defecto puede ser modificado usando los comando `NULLS FIRST | NULLS LAST`. La sintaxis queda de la siguiente forma:
```
-- Valores NULL al principio
SELECT
    select_list
FROM
    table_name
ORDER BY
    sort_expression ASC NULLS FIRST;

-- Valores NULL al final
SELECT
    select_list
FROM
    table_name
ORDER BY
    sort_expression DESC NULLS LAST;
```

## Diferenciar entre filas
Puedes diferenciar los resultados de una consulta manteniendo grupos de valores únicos, esto se logra con la sentencia `DISTINCT`. La sentencia puede ser aplicada a una o más columnas en el `select_list` la sintaxis queda:
```
SELECT
    DISTINCT column1,
    ...,
    columnN
FROM
    table_name;
```

Entre más campos se incluyan en el `DISTINCT` se podrá limitar el número de filas que se obtiene por la `query`. Es recomendable utilizar `ORDER BY` para ordenar el resultado, el archivo [select_distinct](https://github.com/codesmasher/ejemplo-postgresql/blob/development/querying/select_distinct.sql) contiene un ejemplo de su uso.

### Ampliar la diferenciación
Existe una forma alternativa para usar la sentencia `DISTINCT`, su sintaxis es:
```
SELECT
    DISTINC ON(column1) column_alias,
    column2
FROM
    table_name
ORDER BY
    column1,
    column2;
```

En este caso es obligatorio utilizar la sentencia `ORDER BY` debido a que _**PostgreSQL**_ tomara los valores unicos de `column1` y únicamente un solo valor de `column2`.

La diferencia del uso entre la forma `DISTINCT ON` y la forma `DISTINCT` radica en la cantidad de valores que se obtendrá de la columna secundaria.