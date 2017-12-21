# Proceso de Instalación

El siguiente documento describirá los pasos a seguir necesarios para instalar el proyecto para desarrollo o para despliegue en el servidor del usuario final.

## Requerimientos 

Los requerimientos mínimos para instalar el código fuente del proyecto son:

* Servidor Apache
* PHP v5.6+
* Base de datos MySQL

Si el código fuente va a instalarse con fines de desarrollo, se deben cumplir además con los siguientes requerimientos:

* NodeJS (NPM)
* Composer
* Ionic

## Para Desarrollo

Después de hacer clonar el código fuente del repositorio Git, abre la consola de comandos y navega a la carpeta `source/client2/` y teclea el comando:

`npm install`

Esto instalará todos los paquetes de software requeridos para ejecutar y desarrollar el frontend del sistema, los cuales se instalarán en la carpeta `source/client2/dev/node_modules/`. Después de que se haya terminado el proceso de instalación de NPM, navega a la carpeta principal y ejecuta el comando:

`composer install`

Esto instalará todos los paquetes de software requeridos para ejecutar y desarrollar el backend del sistema, los cuales serán instalados en la carpeta `external/`.

## Para Despliegue

Para poder instalar el código fuente en el servidor del usuario final, necesitarás una aplicación de transferencia por FTP, como [FileZilla](https://filezilla-project.org), por ejemplo. Usando esta aplicación, copia las carpetas `source/` y `external/`en el servidor. Así mismo, copia el archivo `.htaccess` en esta misma carpeta.

Después, crea una carpeta llamada `data/` y en ella debes crear la siguiente estructura:

```
data/
  documents/
    temp/
    manuals/
      [una carpeta por cada programa]
        [una carpeta por cada módulo]
          [una carpeta por cada bitácora]
            [una carpeta por cada zona]
              [copia aquí un documento PDF vacío para mostrar por defecto y nómbralo "actual_manual.pdf"]
  files/
    [copia aquí el mismo contenido en la carpeta local]
  images/
    [una carpeta por cada programa]
      [una carpeta por cada módulo]
        [una carpeta por cada bitácora]
  logos/
    [copia aquí el archivo llamado "default.png" de la carpeta local]
  signatures/
  stylesheets/
    [copia aquí el archivo llamado "app.css" de la carpeta local]
```

Una vez creada esta estructura, el siguiente paso es editar algunos de los archivos copiados al servidor de producción para configurarlos al nuevo ambiente. 

### Configurando el enrutamiento

Abre el archivo `.htaccess` en el servidor de producción y busca la línea de dice:

```apache
RewriteBase /espresso/
```

y cambialo por:

```apache
RewriteBase /
```

También cambia borra o comenta la línea que dice: 

```apache
RewriteRule ^tests/([a-zA-Z_-]+)$ tests/$1.html
```

Guarda el archivo tras realizar estos cambios. 

### Configurando el backend

Para hacer que el backend funcione en el nuevo servidor debes modificar algunos valores de configuración. Para ello, entra a la carpeta `source/server/config/` en el servidor de producción; aquí modificarás varios archivos. 

Primero, abre el archivo llamado `site_config.php` para su edición y sustituye la línea que dice:

```php
const SERVER_SERVICE_ROOT = '/espresso/services/';
```

por:

```php
const SERVER_SERVICE_ROOT = '/services/';
```

Guarda los cambios realizados en el archivo. Luego, abre el archivo `mail_config.php` para su edición y edita los valores de `HOST`, `PORT`, `SENDER_EMAIL` y `SENDER_PASSWORD`, para que correspondan con los valores del correo electrónico que se utilizará en el ambiente de producción para enviar correos electrónicos desde el sistema. Una vez modificados, guarda el archivo. 

Finalmente, abre el archivo `database_config.php` para su edición. Edita todos los valores en este archivo para que correspondan a los datos de la base de datos en el servidor de producción el cuál hará uso el sistema. Hay que asegurarse que los datos correspondan a una base de datos existente y que el usuario asignado tenga los permisos necesarios para usar la base de datos. En la siguiente sección se explicará cómo crear y popular las tablas en dicha base de datos. Una vez editados estos valores, guarda el archivo. 

### Editando las vistas HTML 

Los archivos HTML contienen enlaces que no corresponden al ambiente del servidor de producción, por lo que hay que editarlos. Estos archivos pueden editarse antes o después de ser subidos al servidor de producción. Los archivos a editar son: 

* `source/client/administrator/layouts/clients.html`
* `source/client/administrator/layouts/products.html`
* `source/client/administrator/layouts/suppliers.html`
* `source/client/common/layouts/login.html`
* `source/client/common/layouts/main.html`
* `source/client/common/scripts/config.js`
* `source/client/supervisor/layouts/manage-inventory.html`

En estos archivos, busca todas aquellas líneas que incluyan una instancia de: `/espresso/` y sustitúyelas con `/`. Guarda los cambios realizados. 

## Instalando la Base de Datos

Los pasos descritos a continuación describen el proceso de instalación de la base de datos tanto para propósitos de desarrollo como para despliegue en el servidor de producción. 

Antes de comenzar, asegúrate de que la base de datos fue creada previamente en el servidor y que los datos de conexión (credenciales de usuario, nombre de la base de datos y el nombre del host) de la base de datos descritos en el archivo de configuración de la base de datos almacenado en `/source/server/config/database_config.php` corresponden con aquellos de la base de datos a crear. Una vez creada la base de datos (utilizando una interfaz de administración como [PhpMyAdmin](https://www.phpmyadmin.net) o la línea de comandos), ejecuta los comandos almacenados en los archivos dentro de la carpeta `database/`. Estos archivos contienen los queries necesarios para crear las tablas necesarias y popularlas con los valores iniciales. 