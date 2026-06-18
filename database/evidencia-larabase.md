# Evidencia de la base de datos larabase

## Creación de la base de datos y usuario

```sql
CREATE DATABASE larabase;
CREATE USER larauser IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON larabase.* TO larauser;
FLUSH PRIVILEGES;
```

## Conexión remota habilitada

Se cambió el `bind-address` de MariaDB de `127.0.0.1` a `0.0.0.0` y se otorgó acceso remoto al usuario:

```sql
CREATE USER IF NOT EXISTS 'larauser'@'%' IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON larabase.* TO 'larauser'@'%';
FLUSH PRIVILEGES;
```

## Tablas creadas por las migraciones de Laravel