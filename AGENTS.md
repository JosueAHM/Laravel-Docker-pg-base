# AGENTS.md — Contexto para asistentes de IA

## Descripción del proyecto

Laravel 12 recién inicializado con `composer create-project laravel/laravel`.  
El único cambio respecto al scaffolding base es el driver de base de datos (SQLite → PostgreSQL) y la adición de `docker-compose.yml` para el servicio Postgres.

Nombre interno del proyecto: **godcorp** (visible en `docker-compose.yml`).

## Stack técnico

- **PHP** 8.2+
- **Laravel** 12
- **PostgreSQL** 15 (Docker)
- **Vite** + **Tailwind CSS**
- **Node.js** para assets

## Estructura actual

```
.
├── docker-compose.yml          # único archivo custom añadido
├── .env.example                # modificado: DB_CONNECTION=pgsql
├── app/
│   ├── Http/Controllers/Controller.php   # base vacía
│   ├── Models/User.php                    # default Authenticatable
│   └── Providers/AppServiceProvider.php   # vacío
├── routes/
│   ├── web.php                # GET / → welcome view
│   └── console.php            # inspire command
├── database/
│   └── migrations/            # 3 tablas: users, cache, jobs (default)
└── tests/                     # ExampleTest (boilerplate)
```

## Estado actual del código

- **0** controladores custom
- **1** modelo (`User` — default)
- **0** migraciones custom
- **0** comandos Artisan custom
- **0** middleware custom
- **0** rutas API
- Sin scaffolding de autenticación (no Breeze, Jetstream, UI ni Sanctum)

El proyecto está en su **estado inicial post-`create-project`** listo para empezar a desarrollar.

## Convenciones a seguir

| Aspecto           | Convención                      |
|-------------------|---------------------------------|
| Motor BD          | PostgreSQL (pgsql)              |
| Naming            | snake_case para tablas/cols     |
| Modelos           | singular, StudlyCase            |
| Controladores     | plural, StudlyCase, resource    |
| Migraciones       | siempre acompañadas de Model    |
| Relaciones        | eager loading por defecto       |

## Servicios Docker

```yaml
postgres:
  image: postgres:15
  container_name: godcorp_postgres
  ports: ["5432:5432"]
  env:
    POSTGRES_DB: godcorp
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: secret
```

## Comandos útiles

```bash
composer run setup   # instalación completa (dep, env, key, migrate, npm)
composer run dev     # servidor + queue + logs + vite
composer run test    # tests
```

## Archivos clave a modificar al agregar funcionalidad

| Funcionalidad         | Archivos involucrados                          |
|-----------------------|------------------------------------------------|
| Nuevo modelo/tabla     | Model, Migration, Factory, Seeder, Controller  |
| Nueva ruta            | routes/web.php o routes/api.php                |
| Nuevo comando Artisan | app/Console/Commands/                          |
| Middleware            | app/Http/Middleware/ + bootstrap/app.php       |
