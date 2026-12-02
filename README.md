# docker-app

Imagen Docker de la web biblioteca-web (Apache + PHP 8.2) para desplegarla en cualquier servidor con Docker.
Autor/a: Arai · 2º DAW · Despliegue de Aplicaciones Web

## Requisitos

- Docker Engine
- Git

## Estructura

- `apache/Dockerfile`: imagen de la web con Apache, PHP 8.2 y la extensión pdo_mysql.
- `apache/biblioteca-web/`: la web; tiene su propio repositorio, por eso no está aquí y se clona aparte.

## Puesta en marcha

1. Clonar:

```
git clone https://github.com/AraiAres/docker-app.git
cd docker-app/apache
git clone https://github.com/AnaFlames/biblioteca-web.git
```

2. Construir y arrancar:

```
docker build -t my-php-image .
docker run -d --name my-php-container -p 8090:80 my-php-image
```

3. Abrir `http://<IP-del-servidor>:8090`.

## Puertos

| Servidor | Contenedor | Servicio |
|----------|------------|----------|
| 8090     | 80         | Apache (web) |

## Base de datos

- `<CARPETA>/Dockerfile`: imagen `<IMAGEN-BD>` a partir de `mysql:<VERSIÓN>`, con `<ARCHIVO>.sql`
en `/docker-entrypoint-initdb.d/` (se carga solo la primera vez, con el volumen vacío).
- Variables: `bd.env` (MYSQL_ROOT_PASSWORD, MYSQL_DATABASE, MYSQL_USER, MYSQL_PASSWORD) y
`web.env` (<VARIABLES-DE-LA-WEB>). No están en el repositorio: hay que crearlas.
- Volumen `<VOLUMEN>` en `/var/lib/mysql`. Red `<RED>`. MySQL no publica ningún puerto.
Arrancar, desde la raíz del repositorio:
```
cd <CARPETA> && docker build -t <IMAGEN-BD> . && cd ..
docker network create <RED>
docker volume create <VOLUMEN>
docker run -d --name <CONTENEDOR-BD> --network <RED> --env-file bd.env -v
<VOLUMEN>:/var/lib/mysql <IMAGEN-BD>
docker run -d --name <CONTENEDOR-WEB> --network <RED> --env-file web.env -p <PUERTO-SERVIDOR>:80
<IMAGEN-WEB>
```
Empezar de cero (se borran los datos): `docker rm -f <CONTENEDOR-BD>` y `docker volume rm <VOLUMEN>`.
