  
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

  
# ***2) Node Js v 10.16.3***  
  
Para instalar Node Js debemos tener en cuenta la versión, puesto que obligatoriamente debe de ser la versión 10.16.3,esta descarga la podemos hacer [en este enlace.](https://nodejs.org/es/) Para descargar nvm en Windows podemos hacerlo desde este [repositorio de GitHub.](https://github.com/coreybutler/nvm-windows).
  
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

  
# ***4) php v7.2***  
  
Para descargar una versión anterior de php debemos ingresar en [este enlace](https://windows.php.net/download/) y seleccionar la versión que necesitamos. En este caso es la versión 7.2
  
* Cuando descargue el archivo comprimido, se debe descomprimir y cambiarle el nombre (con este formato: php7.8.3), posteriormente lo copiamos al disco local C: y posteriormente copiamos la dirección de nuestra carpeta php, para agregarla a la variables de entorno.
   
* Abrimos las variables de entorno de nuestro sistema operativo, en el apartado de variables del sistema buscamos la variable path y le damos editar, esto nos abre una nueva ventana emergente, ahí debemos darle nuevo y copiar la dirección de la carpeta php que creamos en el disco local C:.
   
* Desde el cmd ejecutamos el comando `php -v` para validar la versión que instalamos.
  
   
[![image](https://user-images.githubusercontent.com/108347770/177323921-c4d10c1c-ac4f-4f31-9a94-38a456f96bb7.png)](https://www.youtube.com/watch?v=pkevrpqefnw)
   
   
# ***5) Composer v 1.1***  
  
Para instalar composer lo podemos hacer desde su [página oficial](https://getcomposer.org/)  
Para usar una versión especifica de composer lo pueden hacer con el siguiente comando desde el cmd:  
~~~
composer self-update 1.10.22
~~~  
  
# ***6) .Net v5.0.408*** 
  
Para trabajr con .net debemos utilizar la v5.0 que se encuentra en [este enlace](https://dotnet.microsoft.com/en-us/download/dotnet/5.0), ejecutamos el instalador haciendo click en siguiente en todos los pasos.
   
     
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
   
## ***Bases de datos***
  
Las bases de datos se trabajan con [PostgreSQL V.10](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads), MySql y [DBeaver](https://dbeaver.io/download/) para manipularlas. A continuación, se deja un video donde se explica el procedimiento a seguir.  
Los archivos de mysql.bat y postgresql.bat que se muestran en el video los envía el líder de desarrollo.

  
# ***Errores frecuentes***
  
## Error 1416f086 SSL  
  
En el momento de ejecutar el composer, es importante ejecutar el comando composer diagnose para conocer el estado de la aplicación, en este paso es común encontrarse con el siguiente error:  
  
![image](https://user-images.githubusercontent.com/108347770/176926966-4d5aa59d-18e7-4870-824e-60f499f78419.png)
  
Una posible solución para este error 1416f086: SSL routines  es simular el certificado desde la carpeta del WampServer que se encuentra en nuestro disco local C:, esto se puede hacer agregando el siguiente archivo. A continuación se muestra el paso a paso:

Con este enlace puede descargar el archivo [cacert.pem](https://curl.haxx.se/ca/cacert.pem) que se muestra en el video
  
[![image](https://i9.ytimg.com/vi/SQ3A16zNH5w/mqdefault.jpg?sqp=CLCPnJYG&rs=AOn4CLB3Yp18bViQjGS3ukn0ToF5scLBAQ)](https://www.youtube.com/watch?v=Qm1-Xz4ccrU)
  
## Ajustar la memoria de php  
Sí en el momento de crear un nuevo proyecto de laravel, te sale un error que nos indica que se supero el límite de memoria asignado para php solo debemos ir al php.ini y buscar memory_limit y ajustarlo. 
  
## Paquetes composer/php  
![image](https://user-images.githubusercontent.com/108347770/177829195-c813265b-322a-4ac5-89a4-160038c14373.png)

