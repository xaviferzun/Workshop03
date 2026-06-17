<table border="0">
  <tr>
    <td>
      <strong>Universidad Técnica Nacional</strong><br>
      ISW-811 Aplicaciones Web – Software Libre<br>
      <strong>Docente:</strong> Misael Matamoros Soto<br>
      <strong>Estudiante:</strong> Xavier Fernández Zúñiga<br>
      <strong>Fecha de entrega:</strong> Junio 2026
    </td>
    <td align="right">
      <img src="images/UTN LOGO OFICIAL (Custom).png" width="100">
    </td>
  </tr>
</table>

# Workshop 03 – Instalación y configuración de Laravel

Para este taller seguí trabajando sobre el mismo servidor LAMP que configuré en el Workshop 02. La idea era agregar todo lo necesario para desarrollar con Laravel: Composer, Node.js, npm y el instalador de Laravel, crear un proyecto conectado a una base de datos MariaDB y dejarlo accesible desde el navegador mediante un virtual host de Apache bajo el dominio `larasite.local`.

Tuve varios contratiempos en el camino (falta de memoria en la VM, un error de permisos de Windows con symlinks, y un problema de conexión remota a MariaDB), así que los documento abajo junto con la solución que aplique a cada uno.

---

## 1. Verificación del ambiente base

Usé la misma máquina virtual Debian 12 del Workshop 02, ubicada en `~/ISW811/VMs/webserver`. Ya tenía Apache, PHP y MariaDB funcionando, y el directorio compartido `sites/` configurado entre mi máquina y la VM mediante las rutas `/vagrant/sites` y `~/sites`.

```bash
cd ~/ISW811/VMs/webserver
vagrant up
vagrant ssh
```

Antes de empezar verifiqué que los servicios siguieran activos:

```bash
php --version
systemctl status apache2
mysql --version
```

---

## 2. Instalación y verificación de Composer

Composer no venía instalado en mi VM, así que lo instalé manualmente descargando el instalador oficial, verificando su integridad con el hash, y colocándolo en una ruta global para poder usarlo como comando:

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
php composer-setup.php
rm composer-setup.php
sudo mkdir /opt/composer
sudo mv composer.phar /opt/composer/
sudo ln -s /opt/composer/composer.phar /usr/local/bin/composer
composer --version
```

![Instalación de Composer](images/composer-install.png)

![Versión de Composer](images/composer-version.png)

---

## 3. Instalación y verificación de Node.js y npm

Para Node.js usé NVM en lugar de instalar Node directamente, porque me permite cambiar de versión más fácilmente si lo necesito en otro proyecto:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 24
nvm use 24
nvm alias default 24
node -v
npm -v
```

Terminé con Node.js v24.16.0 y npm v11.13.0 instalados.

---

## 4. Instalación del Laravel Installer

Instalé el instalador global de Laravel vía Composer. El paso que más se me olvida cada vez es agregar la ruta de los binarios globales de Composer al PATH, porque sin eso el comando `laravel` no se reconoce:

```bash
composer global require laravel/installer
composer global config bin-dir --absolute
echo 'export PATH="$HOME/.config/composer/vendor/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
laravel --version
```

---

## 5. Creación del proyecto Laravel

Antes de crear el proyecto tuve que aumentar el timeout de Composer, porque la descarga de paquetes se estaba cortando:

```bash
cd ~/sites
composer config --global process-timeout 3000
laravel new larasite.local
```

Durante el asistente seleccioné estas opciones:

- Starter kit: **None**
- Testing framework: **Pest**
- Laravel Boost: **No**
- Base de datos: **MariaDB**
- Ejecutar migraciones ahora: **No**
- Ejecutar npm install: **Yes**

El primer intento de crear el proyecto falló a mitad de camino. Resultó que mi VM no tenía suficiente memoria para correr `npm install` sin que el proceso fuera cancelado (`Killed`). Tuve que editar el `Vagrantfile` y subir la memoria asignada a 2048 MB:

```ruby
config.vm.provider "virtualbox" do |vb|
  vb.memory = "2048"
end
```

![Vagrantfile con memoria aumentada](images/vagrantfile-memoria.png)

Después de eso recargué la VM y repetí la instalación, esta vez sin problemas:

```bash
vagrant reload
vagrant ssh
```

![Vagrant reload](images/vagrant-reload.png)

![Creación del proyecto Laravel](images/laravel-new.png)

![Proyecto Laravel creado](images/laravel-new-2.png)

---

## 6. Creación de la base de datos y usuario para Laravel

Cree la base de datos `larabase` y el usuario `larauser` con privilegios completos sobre ella, siguiendo exactamente los nombres que pedía el enunciado:

```sql
CREATE DATABASE larabase;
CREATE USER larauser IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON larabase.* TO larauser;
FLUSH PRIVILEGES;
EXIT;
```

---

## 7. Configuración del archivo .env

Edité el `.env` del proyecto para que apuntara a la base de datos que acababa de crear:
DB_CONNECTION=mariadb

DB_HOST=127.0.0.1

DB_PORT=3306

DB_DATABASE=larabase

DB_USERNAME=larauser

DB_PASSWORD=secret

Estas variables son las que usa Laravel internamente para construir la conexión a la base de datos cada vez que necesita leer o escribir algo, así que cualquier error de tipeo aquí impide que las migraciones corran.

---

## 8. Ejecución de migraciones de Laravel

Con el `.env` ya configurado, corrí las migraciones por defecto del proyecto:

```bash
cd ~/sites/larasite.local
php artisan migrate
```

Se crearon sin errores las tablas `users`, `cache`, `jobs` y las demás que vienen con Laravel desde cero.

---

## 9. Configuración del virtual host de Apache

Cree el archivo de configuración para que Apache sirviera mi proyecto Laravel bajo el dominio `larasite.local`:

```bash
sudo nano /etc/apache2/sites-available/larasite.local.conf
```

```apache
<VirtualHost *:80>
    ServerName larasite.local
    ServerAlias www.larasite.local

    ServerAdmin webmaster@localhost
    DocumentRoot /vagrant/sites/larasite.local/public
    DirectoryIndex index.php index.html

    <Directory /vagrant/sites/larasite.local/public>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/larasite_error.log
    CustomLog ${APACHE_LOG_DIR}/larasite_access.log combined
</VirtualHost>
```

El `DocumentRoot` apunta a la carpeta `public/` y no a la raíz del proyecto, porque esa es la única carpeta que Laravel espera que esté expuesta directamente al navegador. El resto del código (modelos, rutas, configuración) se mantiene fuera del alcance público por seguridad.

```bash
sudo a2ensite larasite.local.conf
sudo a2enmod rewrite
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl status apache2
```

El módulo `rewrite` ya lo había habilitado en el Workshop 02, así que en este paso ya estaba activo. `apache2ctl configtest` devolvió `Syntax OK` y el servicio quedó `active (running)`.

---

## 10. Configuración del archivo hosts

Para que el navegador de mi máquina pudiera resolver `larasite.local` hacia la IP de la VM, agregué esta línea al archivo hosts de Windows (`C:\Windows\System32\drivers\etc\hosts`):
192.168.56.10 larasite.local

El archivo hosts básicamente le dice a Wndows "cuando alguien pida este dominio, no vayas a internet a buscarlo, usa esta IP directamente", lo cual es justo lo que necesito para simular un dominio real apuntando a mi máquina virtual local.

---

## 11. Verificación del funcionamiento en el navegador

Al entrar a `http://larasite.local` me apareció la pantalla de bienvenida por defecto de Laravel, lo cual confirmó que todo el virtual host y la configuración del proyecto estaban funcionando correctamente.

![Laravel funcionando en el navegador](images/laravel-browser.png)

---

## 12. Evidencia con DBeaver

Instalé DBeaver Community para revisar visualmente la base de datos `larabase` y las tablas que generaron las migraciones.

Mi primer intento de conexión fallo porque MariaDB, por defecto, solo acepta conexiones desde `127.0.0.1` y yo estaba intentando conectarme desde DBeaver usando la IP `192.168.56.10`. Tuve que cambiar el `bind-address` a `0.0.0.0` en la configuración de MariaDB y darle permiso de acceso remoto a mi usuario `larauser`:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
# bind-address = 0.0.0.0

sudo systemctl restart mariadb

sudo mysql -e "CREATE USER IF NOT EXISTS 'larauser'@'%' IDENTIFIED BY 'secret'; GRANT ALL PRIVILEGES ON larabase.* TO 'larauser'@'%'; FLUSH PRIVILEGES;"
```

Después de ese ajuste, la conexión a `192.168.56.10:3306/larabase` se estableció sin problema.

![Conexión exitosa a DBeaver](images/dbeaver-conectado.png)

![Árbol de la conexión larabase](images/dbeaver-larabase.png)

![Tablas creadas por las migraciones de Laravel](images/dbeaver-tablas.png)

---

## 13. Error de symlinks en Windows

En algún punto, al correr `npm install`, me topé con un error de tipo `EPROTO: protocol error, symlink`. Investigando entendí que pasa porque Windows, por defecto, no deja a usuarios sin privilegios administrativos crear enlaces simbólicos, y npm los necesita para algunas dependencias.

![Error de symlink en npm install](images/npm-symlink-error.png)

### Cómo lo resolví

Primero tuve que habilitar la hrramienta `secpol.msc`, que en mi edición de Windows Home no viene disponible por defecto. La habilité usando DISM desde una CMD como administrador:
FOR %F IN ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~*.mum") DO (DISM /Online /NoRestart /Add-Package:"%F")
FOR %F IN ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~*.mum") DO (DISM /Online /NoRestart /Add-Package:"%F")

Después de reiiciar la computadora, entré a `secpol.msc` y me otorgué a mí mismo el permiso de "Crear vínculos simbólicos" desde Directivas locales - Asignación de derechos de usuario:

![Permiso de symlinks otorgado al usuario](images/usuario-symlinks.png)

Reinicié de nuevo y esta vez si pude correr la instalación de dependencias sin errores:

```bash
cd ~/sites/larasite.local
npm install
npm run build
```

---

## Conclusión

Este taller me permitió integrar un stack completo de desarrollo Laravel sobre el servidor LAMP previamente configurado, incluyendo la resolución de problemas y la restricción de conexión remota de MariaDB. El proyecto `larasite.local` quedó funcionando correctamente, accesible desde el navegador de la máquina anfitriona y verificable mediante DBeaver.