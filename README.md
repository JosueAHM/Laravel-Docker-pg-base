# Laravel + PostgreSQL con Docker

Proyecto Laravel 12 con base de datos PostgreSQL orquestada con Docker Compose.

## Requisitos

- PHP 8.2+
- Composer
- Docker Desktop
- Node.js (opcional, para assets)

## Instalación

```bash
# 1. Clonar el repositorio
git clone <repo-url>
cd Laravel-Docker-pg-base

# 2. Instalar dependencias de PHP
composer install

# 3. Copiar y configurar variables de entorno
cp .env.example .env

# 4. Generar APP_KEY
php artisan key:generate

# 5. Levantar el contenedor de PostgreSQL
docker compose up -d

# 6. Ejecutar migraciones
php artisan migrate

# 7. (Opcional) Poblar la base de datos con datos de prueba
php artisan db:seed
```

## Scripts disponibles

```bash
# Iniciar servidor de desarrollo (Vite + Artisan + Queue + Logs)
composer run dev

# Ejecutar tests
composer run test
```

## Servicios

| Servicio    | Puerto |
|-------------|--------|
| PostgreSQL  | 5432   |
| Laravel     | 8000   |

## Variables de entorno (.env)

| Variable         | Valor por defecto |
|------------------|-------------------|
| DB_CONNECTION    | pgsql             |
| DB_HOST          | 127.0.0.1         |
| DB_PORT          | 5432              |
| DB_DATABASE      | godcorp           |
| DB_USERNAME      | postgres          |
| DB_PASSWORD      | secret            |
