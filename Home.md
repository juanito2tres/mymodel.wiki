#1. REQUISITOS PARA LA INSTALACION

El proyecto está realizado en el sistema operativo Windows 7


##1.1.XAMPP


Descargue el instalador de xampp versión 7.0.13, 
que lo puede encontrar en la siguiente url:  https://www.apachefriends.org/download.html
 

##1.2.COMPOSER

Composer es una herramienta para gestionar las dependencias en PHP. 

Te permite declarar las librerías de las cuales tu proyecto depende o necesita y las instala en el proyecto por ti.

La página web para la descarga del instalador, es la siguiente:

https://getcomposer.org/download/

Para realizar la instalación del composer, recomendamos ver esta siguiente página web (ver solo el inciso 1):

https://styde.net/instalacion-de-composer-y-laravel-en-windows/


#2.DESCARGA DEL PROYECTO Y CONFIGURACION

**Paso 1**: ingresar a cliente **Git Bash**

**Paso 2**: si esta en Git Bash copiar el siguiente comando:

        git clone -b HDU-020 https://valkirea.visualstudio.com/_git/SCM


 Si pide credenciales anotar lo siguiente:

 email:  juanito_2tres@hotmail.com

 password: **Juanito23**  

 ó probar con el password: **TroyaTroya**       
 




**Paso 3**: ingresa el siguiente comando: 

             cd SCM/proyecto


**Paso 4**: luego escribir el comando:

            composer update


**Paso 5**: una vez termina la descarga escribir lo siguiente comando:

            php artisan serve


**Paso 6**: ingresar al navegador con lo siguiente:
             
                       http://localhost:8000/


##EN CASO DE PROBLEMAS HACER LO SIGUIENTE

Si tiene problema con 'SSL certificate problem: unable to get local issuer certificate' error. Rather obviously this applies to the system sending the CURL request (and no the server receiving the request).

    1) Descargar el último cacert.pem from 

                   https://curl.haxx.se/ca/cacert.pem


    2) copiar y pegar el archivo descargado cacert.pem en la carpeta xampp\php\ext


    3) dirigirse a la carpeta xampp\php y agregar en el archivo php.ini en la parte final del archivo lo siguiente:


                   [cURL]
                   curl.cainfo="C:\xampp\php\ext\cacert.pem"

    4) reiniciar el servidor apache



#3.USO DE LA APLICACION


##3.1. INGRESAR SUS DATOS


Una vez en el login  ingresar a **_Resgistrarme_** y colocar sus datos para poder ingresar a la página principal de la aplicación donde podrá gestionar sus datos.    


