# Practica 7 Electiva2: PHP, MySQL y Docker Compose

## Objetivo

Desplegar una aplicacion web Hola Mundo en PHP que consulta un mensaje guardado en MySQL. Docker Compose inicia la aplicacion Apache y la base de datos en contenedores separados.

## Requisitos

- Docker Desktop (incluye Docker Compose)
- Git (opcional, para clonar el repositorio)

## Iniciar el laboratorio

1. Clona el repositorio y entra en su carpeta:

   ```powershell
   git clone https://github.com/NikkoBan/Practica-7-Electiva2.git
   cd Practica-7-Electiva2
   ```

2. Crea el archivo local de variables y cambia ambos valores de ejemplo por contrasenas propias:

   ```powershell
   Copy-Item .env.example .env
   ```

   El archivo `.env` esta excluido de Git. No subas contrasenas reales al repositorio.

3. Construye la imagen e inicia los servicios:

   ```powershell
   docker compose up --build -d
   ```

4. Comprueba los contenedores y abre la aplicacion:

   ```powershell
   docker compose ps
   ```

   Visita [http://localhost:8080](http://localhost:8080). La pagina muestra el mensaje consultado en MySQL y el estado de conexion.

## Archivos principales

- `Dockerfile`: crea la imagen PHP 8.3 con Apache y la extension PDO MySQL.
- `src/index.php`: conecta con el servicio `db`, crea la tabla de ejemplo si hace falta y consulta el mensaje.
- `docker-compose.yml`: define la aplicacion, MySQL 8.4, la comprobacion de salud y el volumen persistente.
- `.env.example`: plantilla de configuracion; copia a `.env` y personaliza las contrasenas.

## Detener los servicios

```powershell
docker compose down
```

Para eliminar tambien los datos persistidos de MySQL (esto borra la base de datos del laboratorio):

```powershell
docker compose down -v
```
