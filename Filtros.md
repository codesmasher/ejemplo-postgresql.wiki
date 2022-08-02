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

