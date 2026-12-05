# Rodados del Sudeste — gestor de vehículos en PHP

Aplicación web para una concesionaria ficticia: los usuarios se registran e inician sesión, y pueden cargar, editar y eliminar vehículos guardados en una base de datos MySQL/MariaDB.

## Funcionalidades

- Registro, inicio y cierre de sesión de usuarios
- Contraseñas guardadas con hash (`password_hash`)
- Roles de usuario (admin / usuario)
- ABM de vehículos: alta, edición y baja
- Listo para correr en Docker

## Tecnologías

PHP 8.2 · PDO · MySQL/MariaDB · HTML · Docker

## Cómo correrlo

Con Docker:

```bash
docker build -t rodados .
docker run -p 8080:80 rodados
```

Después entrá a http://localhost:8080.

Sin Docker: importá `database.sql` en phpMyAdmin (XAMPP) y copiá los archivos a `htdocs`.

---

Hecho por Felipe Dominguez como evaluación de la escuela.
