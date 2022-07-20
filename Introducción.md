# Mis apuntes sobre Postgresql
Este repositorio tiene la finalidad de recopilar ejemplos prácticos de scripts de SQL para el RDBMS _**PostgreSQL**_, si encuentras alguno de utilidad no dudes en aplicarlos en tus proyectos.

## Instalación de PostgreSQL en Ubuntu Linux
Primero, ejecuta el siguiente comando para crear el archivo de configuración del repositorio:
```
$ sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```

Segundo, importa la llave de inicio del repositorio:
```
$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Tercero, actualiza la lista de paquetes: 
```
$ sudo apt-get update
```

Finalmente instalar el servidor de _**PostgreSQL**_
```
$ sudo apt-get install postgresql
```

O si se requiere una versión especifica del servidor puedes hacer la opción:
```
$ sudo apt-get install postgresql-12
```

## Conectarse al servidor por primera vez
Durante la instalación de _**PostgreSQL**_ se crea una cuenta de usuario denominada `postgres` asociada con el rol `postgres`. Deberas iniciar sesión con esta cuenta para continuar con la configuración del servidor.

Primero, cambia al usuario `postgres`:
```
$ sudo -i -u postgres
```

Posteriormente, ejecuta el comando `psql` con esto el _**prompt**_ de la terminal cambiara indicando que estamos conectados al servidor a la base de datos por defecto:
```
postgres=#
```

A partir de aquí será posible gestionar todo lo relacionado a _**PostgreSQL**_ como la creación de una nueva base de datos:
```
postgresql=# create database my_database;
``` 

Cambiarse de base de datos:
```
postgresql=# \c my_database
my_database=#
```

Ejecutar queries:
```
my_database=# select count(*) as total from my_table;
```

Entre otras cosas, se recomienda continuar con la lectura de estos apuntes para conocer temas sobre la administración del servidor o de como ejecutar correctamente las queries.

Para cerrar la conexión a la base de datos solo debes usar el comando:
```
my_database=# \q
```

### Restaurar una base de datos desde un archivo
La forma sencilla de instalar una base de datos es desde un archivo con el comando `pg_restore`, obviamente es necesario que la base ya exista previamente, el proceso para la creación de este tipo de archivo se encuentran en los demás documentos de esta wiki. Por lo pronto los pasos para restaurar una base de datos son los siguientes:

Primero, conectarse al servidor desde el usuario `postgres`:
```
$ sudo -i - u postgres
$ psql
postgresq=#
```

Crear la base de datos vacía y posteriormente desconectarse del servidor:
```
postgres=# create database my_database;
postgres=# \q
```

Ejecutar el comando `pg_restore` con la información del archivo que contiene la base de datos:
```
pg_restore --dbname=my_database --verbose my_database_dump.tar
```

***
Más contenido en desarrollo ...