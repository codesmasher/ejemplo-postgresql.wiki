# Limitando resultados
Consejos para reducir el número de filas resultantes de una _query_, echa un ojo, puedes encontrar algo valioso aquí.
## Sentencia WHERE
Usar `WHERE` dentro de un `SELECT` reduce el número de filas obtenidas por un _query_, su sintaxis es

```
SELECT
    select_list
FROM
    table_name
WHERE
    condition_list
ORDER BY
    sort_expressions;
```

`condition_list` es una serie de expresiones que son evaluadas de forma lógica, es decir, deberán devolver un valor `TRUE`, `FALSE` o `UNKNOWN`. Las expresiones estarán separadas entre ellas usando los operadores `AND` y `OR`.

Solo las filas que satisfagan las expresiones del `condition_list` serán incluidas en el resultado de la _query_. _**PostgreSQL**_ evalua la sentencia `WHERE` después que la sentencia `FROM`, luego la sentencia `SELECT` y la sentencia `ORDER BY` al final. Por esta razón no es posible usar los alias de las columas, al contrario de los alias de las tablas.

Además de la sentencia `SELECT`, `WHERE` puede ser utilizada por las sentencias `UPDATE` y `DELETE` para actualizar y eliminar filas respectivamente.

La siguiente tabla lista los operadores lógicos utilizados dentro de la sentencia `WHERE` para filtrar los datos:

| Operador | Descripción |
| --- | --- |
| = | Igual |
| > | Mayor que |
| < | Menor que |
| >= | Mayor o igual que |
| <= | Menor o igual que |
| <> or != | No igual (diferente que) |
| AND | Operador lógico AND |
| OR | Operador lógico OR |
| IN | Devuelve `TRUE` si un valor coincide con cualquier valor en una lista |
| BETWEEN | Devuelve `TRUE` si el valor se encuentra dentro de un rango de valores |
| LIKE | Devuelve `TRUE` si un valor coincide con un patrón |
| IS NULL | Devuelve `TRUE` si un valor es `NULL` |
| NOT | Negar el resultado de otros operadores |

## Sentencia `LIMIT`
Para reducir el número de filas devueltas en un _query_ se puede utilizar la sentencia `LIMIT`. Su ejecución puede estar acompañada de la sentencia `OFFSET` y su sintaxis básica es la siguiente:
```
SELECT
    select_list
FROM
    table_name
LIMIT row_count OFFSET row_to_skip;
```
El valor indicado en `row_count` deberá se un número entero, en caso de indicar un valor decimal _**PostgreSQL**_ redondeara al entero más cercano, una cadena de texto o un boleano devolverá un error y un valor `NULL` devolverá todas las filas de la tabla.

Tomando en cuenta que el indice de las filas de una tabla comienza en `0`, `row_to_skip` colocará el cursor de la tabla en la fila indicada por el valor entero dado. `OFFSET` aplica todas las recomendaciones de `LIMIT` en su declaración.

Se recomienda usar `ORDER BY` antes de aplicar `LIMIT` ya que el resultado puede variar significativamente, con ello la sintaxis queda de la siguiente manera:
```
SELECT
    select_list
FROM
    table_name
ORDER BY
    sort_expressions
LIMIT row_count OFFSET row_to_skip;
```

