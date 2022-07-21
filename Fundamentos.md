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

Los _alias_ te permiten cambiar el nombre de alguna columna del `select_list` esto es efectivo cuando, por ejemplo, dos o más tablas de la _query_ comparten el mismo nombre de una (o varias) columnas, otro caso es cuándo se incluye un valor literal o se evalúa una expresión. El archivo [select_column_alias](https://github.com/codesmasher/ejemplo-postgresql/blob/development/querying/select_column_alias.sql) contiene una revisión del query anterior dónde se incluyen _alias_.

## Ordenar resultados

***
Más contenido en desarrollo ...