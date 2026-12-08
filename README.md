# Análisis académico

Panel de evaluación diagnóstica desarrollado en Laravel 12. Presenta métricas, distribución de logros y un mapa de respuestas por grado, sección y curso.

## Desarrollo local

Requisitos de la aplicación: PHP 8.2 o superior, Composer y Node.js 20.19+ o 22.12+.

1. Copia `.env.example` a `.env`. Para usar SQLite, crea el archivo vacío `database/database.sqlite`.
2. Ejecuta `composer install`, `php artisan key:generate` y `php artisan migrate`.
3. Ejecuta `npm ci` y `npm run build`.
4. Inicia el servidor con `php artisan serve` y abre `http://localhost:8000`. Ejecuta `composer test` para correr las pruebas.

## Docker Compose

1. Copia `.env.example` a `.env` y agrega `DB_PASSWORD` con una contraseña local propia. Usa `DB_DATABASE=laravel` y `DB_USERNAME=laravel`, o deja que Compose aplique esos valores por defecto.
2. Ejecuta `docker compose build`.
3. Si `APP_KEY` está vacío, ejecuta `docker compose run --rm --no-deps app php artisan key:generate --show` y guarda el resultado como `APP_KEY` en `.env`.
4. Ejecuta `docker compose run --rm app php artisan migrate` y luego `docker compose up -d`.
5. Abre `http://localhost:8000`. MySQL está disponible desde el equipo local en el puerto 3307.

Compose lee `.env` al iniciar los contenedores. El archivo se excluye del contexto de construcción. MySQL aplica las variables de inicialización al crear un volumen nuevo. Si ya existe un volumen, usa sus credenciales actuales o cambia la contraseña de la cuenta en MySQL y actualiza `.env`.

## Acceso al panel y credenciales

- `GET /` pasa por las capas web de Laravel y llega a `DashboardController`. La ruta es pública. El navegador recibe HTML y conjuntos de datos agregados. Los filtros se aplican en el navegador.
- El proyecto conserva el guard `web` de Laravel, el modelo `User` y las tablas para usuarios, sesiones y restablecimiento de contraseñas. El panel carece de inicio de sesión y de emisión de tokens de acceso. Laravel puede mantener una sesión anónima y un token CSRF para la protección de formularios.
- `APP_KEY` se usa para el cifrado de Laravel, incluidas las cookies. Guarda la clave y las credenciales de la base de datos en `.env` o en variables de entorno del servidor.
- Para conectar los datos en vivo, configura `ANALYTICS_DB_HOST`, `ANALYTICS_DB_PORT`, `ANALYTICS_DB_DATABASE`, `ANALYTICS_DB_USERNAME` y `ANALYTICS_DB_PASSWORD`. La aplicación consulta las vistas `vw_indicador_item` y `vw_indicador_estudiante` con esa cuenta. Usa una cuenta de solo lectura con acceso a ambas vistas. Si la conexión falla, el panel muestra datos de respaldo donde están disponibles.
- Configura un control de acceso en el despliegue antes de compartir por internet un panel conectado a datos académicos reales.

## Estructura

- `routes/web.php` registra la ruta del panel.
- `app/Http/Controllers/DashboardController.php` prepara la respuesta web.
- `app/Support/` consulta y agrega los datos, y prepara los datos de respaldo.
- `resources/views/` y `resources/js/` contienen la interfaz y el filtrado.
- `tests/Feature/` verifica la ruta y la agregación de datos.

[Autenticación en Laravel 12](https://laravel.com/docs/12.x/authentication) · [Sesiones en Laravel 12](https://laravel.com/docs/12.x/session)
