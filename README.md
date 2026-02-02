CRM Empresa – Proyecto en Laravel
Este proyecto consiste en un sistema CRM creado con Laravel, pensado para gestionar la información esencial de una empresa. Incluye módulos completos con operaciones CRUD para:

Clientes

Productos

Proveedores

Empleados

Facturas (vinculadas a clientes)

La aplicación permite añadir, modificar, eliminar y consultar datos de cada módulo mediante una interfaz sencilla construida con Bootstrap.

Requisitos para ejecutarlo
Para poner en marcha este proyecto necesitas:

PHP 8.1 o superior

Composer

MySQL o MariaDB

Laravel 10

Un servidor local (XAMPP, Laragon, WAMP, etc.)

Git para clonar el repositorio

Pasos de instalación
Clonar el repositorio:  
git clone https://github.com/TU_USUARIO/crm-empresa.git

Acceder al proyecto:  
cd crm-empresa

Instalar dependencias:  
composer install

Crear el archivo .env:  
cp .env.example .env

Generar la clave de la aplicación:  
php artisan key:generate

Configurar la base de datos en el archivo .env:

DB_DATABASE=crm_empresa
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_contraseña
Ejecutar las migraciones:  
php artisan migrate

Iniciar el servidor de desarrollo:  
php artisan serve

Abrir la aplicación en el navegador:  
http://127.0.0.1:8000

Autor
Proyecto desarrollado por Alejandro para la asignatura de Empresariales.

Licencia
Proyecto destinado exclusivamente a fines académicos.
