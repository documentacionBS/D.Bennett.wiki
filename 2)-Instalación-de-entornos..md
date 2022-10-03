  
En el siguiente apartado se explicara el proceso de instalación de todos los entornos expuestos en la introducción. 
```diff
- ES IMPORTANTE TENER EN CUENTA QUE ESTOS ENTORNOS SE DEBEN INSTALAR EN EL ORDEN EXPUESTO A CONTINUACIÓN: 
```
  
# ***1) WampServer***
  
Para descargar este software puede ingresar a la pagina oficial de [WampServer](https://www.wampserver.com/en/). Recuerde que debe de tener claro que versión ejecuta su ordenador.

[![image](https://user-images.githubusercontent.com/108347770/176199594-41f229c9-a356-45b8-b70b-95dcc17fe170.png)](https://www.youtube.com/watch?v=NE1yoxYR8Rw)

Si presenta el msvcr110.dll en el momento de correr WampServer, puede descargar los redistributables [en este enlace.](https://www.softpedia.com/get/System/System-Miscellaneous/VC-Redist-Installer.shtml)  
  
 Sí necesita agregar una versión diferente a WampServer puede realizar los siguientes pasos: 
  
* Descar el addon de la version que necesita con este enlace http://wampserver.aviatechno.net/files/php/wampserver3_x64_addon_php7.2.17.exe  
Sí necesita la versión 7.2.0 debe hacer el cambio en el php.exe del enlace, es decir que debería quedar así:  
http://wampserver.aviatechno.net/files/php/wampserver3_x64_addon_php7.2.0.exe  
* Ejecuta el instalador. 
* Debe de tener instalado el redistributable para Visual Studio que corresponda. En el caso de la versión 7.2.0 es del 2017.  
* También necesitamos agregar la versión 5.7.26 de MySql, esto lo podemos hacer de la misma manera que con php
https://sourceforge.net/projects/wampserver/files/WampServer%203/WampServer%203.0.0/Addons/Mysql/
https://sourceforge.net/projects/wampserver/files/WampServer%203/WampServer%203.0.0/Addons/Mysql/wampserver3_x64_addon_mysql5.7.26.exe/download

  
# ***2) Node Js v 10.16.3***  
  
Para instalar Node Js debemos tener en cuenta la versión, puesto que obligatoriamente debe de ser la versión 10.16.3,esta descarga la podemos hacer [en este enlace.](https://nodejs.org/es/) Para descargar nvm en Windows podemos hacerlo desde este [repositorio de GitHub.](https://github.com/coreybutler/nvm-windows)
  
A continuación se deja un video con los pasos a seguir:  
  
[![image](https://user-images.githubusercontent.com/108347770/177323799-c3af27ab-e08e-46b8-b4bd-885d4058f076.png)](https://www.youtube.com/watch?v=zw8j5lJmcqg)
  
# 3) ***Angular v8***  
  
La instalación de angular se hace directamente desde el cmd con los siguientes comandos:  
- Este comando nos va a instalar la última versión estable de angular:   
~~~ 
npm install -g @angular/cli
~~~  

- Sí deseamos una versión en específico se puede  hacer así:  
 
~~~
npm install -g @angular/cli@8
~~~  
  
- Así se ve la instalación desde el cmd:  
  
![image](https://user-images.githubusercontent.com/108347770/177549634-5959678d-dd79-4c5d-b586-0795742c2bb8.png)  
* Con `ng v` nos muestra la versión de angular y la versión de Node.
   
![image](https://user-images.githubusercontent.com/108347770/177549686-a0066463-6c32-40eb-b287-671c8f02bf4f.png)  
  
   
# ***4) Composer v 1.1***  
  
Para instalar composer lo podemos hacer desde su [página oficial](https://getcomposer.org/)  
Para usar una versión especifica de composer lo pueden hacer con el siguiente comando desde el cmd:  
~~~
composer self-update 1.10.22
~~~  
  
# ***5) .Net v5.0.408*** 
  
Para trabajr con .net debemos utilizar la v5.0 que se encuentra en [este enlace](https://dotnet.microsoft.com/en-us/download/dotnet/5.0), ejecutamos el instalador haciendo click en siguiente en todos los pasos.
   
     
# 6)DBeaver 
  
[Dbeaver](https://dbeaver.io/download/) es un software para administrar bases de datos es compatible con cualquier DB. Mediante este software se lleva el control de las diferentes bases de datos de BennettSoft.  
  
  
# ***CONFIGURACIÓN DEL AMBIENTE DE TRABAJO***
  
## Clonar repositorios de BitBucket.
Con la instalación de los entornos realizados anteriormente debemos comenzar a configurar el ambiente de trabajo de laravel, esta información se encuentra almacenada en unos repositorios de BitBucket.
Los repositorios los comparte el líder del área de desarrollo, pero en general lo que se debe hacer es [instalar GIT](https://git-scm.com/downloads), para poder clonar el repositorio desde el cmd, se crean las carpetas en el wamp y se clonan como se muestra en el video.

[Repositorio de Angular-Frontend](https://bitbucket.org/colegiobennett/bennettsoft-2.0-frontend/src/testing/)  
[Repositorio de Laravel-Backend](https://bitbucket.org/colegiobennett/bennettsoft-2.0-backend/src/testing/)  
[Repositorio de .Net](https://bitbucket.org/colegiobennett/bennettsoft-2-backend/src/testing/)  
[Repositorio de complementos de Angular,Laravel y .Net](https://github.com/documentacionBS/Add-environments)  
[![image](https://user-images.githubusercontent.com/108347770/177823495-74aa6ff0-5b85-4841-afc5-8d1b4d67277f.png)](https://youtu.be/SQ3A16zNH5w)  
  
## ***Agregar los entornos de trabajo a nuestro PC***  
  
Ya con los repositorios clonados, lo que basta es verificar que tengamos todo los componentes necesarios para que el código compile, recuerde que se trabaja con php, angular y .Net. Este proceso lo hacemos como se muestra en el video. 
   
[![image](https://user-images.githubusercontent.com/108347770/178983115-83d64e7f-ccc3-43cf-87b1-c7140a2f1bff.jpg)](https://youtu.be/Q1BB5NjSEPg)  
  

## ***Bases de datos***
  
Las bases de datos se trabajan con [PostgreSQL V.10](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads), MySql y [DBeaver](https://dbeaver.io/download/) para manipularlas. A continuación, se deja un video donde se explica el procedimiento a seguir.  
Los archivos de mysql.bat y postgresql.bat que se muestran en el video los envía el líder de desarrollo.
  

[![image](https://user-images.githubusercontent.com/108347770/178982811-575402a0-d83a-40ce-8b33-59302a813b4f.jpg)](https://youtu.be/MAZv5wdwsAk)
    
Código utilizado en DBeaver 
~~~ 
SELECT * FROM model_version mv ORDER BY id desc; 
 
SELECT * FROM person p ; 
/* 
 * UPDATE person SET password = "$2y$10$YM5f1awyHAYSrMpJqL20Be38cyKGvI9vp8PFWmy4b2ypRrtbNpdta" ;  -> Bennett2022* 
 */ 
 
SELECT * FROM mail_notification mn; 
/*  
 * UPDATE mail_notification SET status_id = 0; 
 */
~~~  
  
Sí no carga la información de la base de datos en DBeaver debe revisar que el parámetro que esta en set database corresponda a la base de datos que esta creando, sí esto no le funciona debe revisar su versión de MySql.  
  
## ***Prueba de ambiente local***  
  
Desde el DBeaver debemos ajustar las características que se muestran en el siguiente video:  
  
- Recuerde que debe validar que el usuario y el password de las bases de datos en DBeaver deben coincidir con las credenciales de configuración en los ambientes de trabajo.  
  
[![image](https://user-images.githubusercontent.com/108347770/193595601-64a23acc-2b5a-4acd-b487-24f010e23f39.png)](https://youtu.be/NAj2s2fdlJA)  
  
----
# ****Errores frecuentes***
  
## Error 1416f086 SSL  
  
En el momento de ejecutar el composer, es importante ejecutar el comando composer diagnose para conocer el estado de la aplicación, en este paso es común encontrarse con el siguiente error:  
   
```diff 
- [Composer\Downloader\TransportException] The "https://api.github.com/rate_limit" file could not be downloaded: SSL operation failed with code 1. OpenSSL Error messages:
error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
```  
   
Una posible solución para este error 1416f086: SSL routines  es simular el certificado desde la carpeta del WampServer que se encuentra en nuestro disco local C:, esto se puede hacer agregando el siguiente archivo. A continuación se muestra el paso a paso:

Con este enlace puede descargar el archivo [cacert.pem](https://curl.haxx.se/ca/cacert.pem) que se muestra en el video
  
[![image](https://user-images.githubusercontent.com/108347770/178982964-89f63bff-29d2-4980-be6a-18fb9f8f3527.jpg)](https://www.youtube.com/watch?v=Qm1-Xz4ccrU)
  
## Ajustar la memoria de php  
Sí en el momento de crear un nuevo proyecto de laravel, te sale un error que nos indica que se supero el límite de memoria asignado para php solo debemos ir al php.ini y buscar memory_limit y asignarle un valor de -1, esto hará que tenga un espacio de memoria ilimitado.  
  
## Paquetes composer/php  
  
![image](https://user-images.githubusercontent.com/108347770/177829195-c813265b-322a-4ac5-89a4-160038c14373.png)
  