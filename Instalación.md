# Prerrequisitos
Antes de comenzar con la instalación de HealthCare, necesitás tener unas cuantas cosas...
1. [Git](https://git-scm.com). Con git podrás clonar el proyecto en una carpeta local. No es del todo necesario, pero es recomendable
2. [XAMPP](https://www.apachefriends.org/es/index.html). También puedes usar LAMPP o WampServer. Lo necesario aquí es PHP, un servidor WEB, y un sistema de BBDD.
3. [Composer](https://getcomposer.org). Necesitarás Composer para instalar librerías necesarias para el funcionamiento de la aplicación

# Instalación
1. Importa los archivos .sql en el SGBD. Primero el de estructura, y después el de datos. Puedes encontrar estos archivos en la raíz del repositorio.
2. Realiza una instalación de [CodeIgniter 3](https://codeigniter.com/download).
3. Ejecuta los siguientes comandos **en la carpeta raíz de CodeIgniter**.
    * `git init`
    * `git remote add origin https://github.com/Daext3r/HealthCare`
    * `git fetch origin`
    * `git checkout -b master --track origin/master -f`
* Nota: Como alternativa al paso anterior, puedes simplemente descargarte el repositorio y sobreescribir todos los archivos que sean necesarios, pero ten en cuenta que si deseas actualizar la aplicación, tendrás que descargarte de nuevo el repositorio y sobreescribir.
4. Entra en la carpeta `application` y ejecuta el siguiente comando desde una terminal: `composer install`.
5. Abre el archivo `config.php` y edita la clave `$config['application_key']`. Usa una clave segura.
6. En el archivo `config.php`, debes ajustar el valor de `config['base_url']` a la configuración de tu servidor. Por defecto está puesto el nombre del servidor y debería funcionar, pero puede ser necesario que lo cambies.
7. En el mismo archivo, modifica las claves `$config['local_profile_path']` y `$config['online_profile_path']` para ajustarlo a la configuración de este sistema. Estas claves son usadas para buscar la imagen de perfil de un usuario o usar una por defecto.
8. En el archivo `/assets/js/login.js` debes editar la linea en la que pone `localStorage.setItem("hc_base_url", "http://localhost/HealthCare/");` y el nombre del servidor si está en la red. Si estás trabajando en local para probar la aplicación, déjalo como está. 
9. Si has realizado todos los pasos correctamente ya deberías tener instalado HealthCare en tu equipo.
* Nota: Si lo deseas, puedes borrar el controlador y la vista por defecto de CodeIgniter, WelcomeMessage.