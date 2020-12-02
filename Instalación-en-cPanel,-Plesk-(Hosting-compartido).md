### Instalación en cPanel, Plesk (Hosting compartido)
> Si sabes comprimir y descomprimir archivos sigue los pasos! Sigue los siguientes pasos en orden para una instalacion exitosa. Se requiere tener instalado __[composer](https://getcomposer.org/doc/00-intro.md)__  en tu maquina.

__(Descargar) El primer__ paso es descargar el proyecto en formato `.zip` lo puedes hacer dando click en descargar

![](https://i.imgur.com/IqwqOKJ.png)

----

__(Descomprimir) Segundo__ paso proceda a descomprimir el archivo en una carpeta, debe tener una estructura de archivo similar a esta. Como se puede observar __no existe la carpeta `vendor`__. 

![](https://i.imgur.com/4vCVNMe.png)

----

__(Teclear) Tercer__ paso se debe instalar dependencias, es tan sencillo como escribir el siguiente comando
`composer install` es __importante__ que te encuentres ubicados en la carpeta del proyecto.
Este paso puede tardar algunos minutos dependiendo de tu velocidad de internet y debes cumplir con los requisitos del sistema __PHP 7.1 o superior__

![](https://i.imgur.com/awzYzA1.png)

----

__(Mirar) Cuarto__ paso, una vez finalizada la instalación de las dependencias debes observar que ahora se creó carpeta nueva llamada vendor

![](https://i.imgur.com/yNOsmnl.png)

----

__(Comprimir) Quinto__ paso ahora debemos comprimir todos los archivos en un zip con la diferencia que tenemos la carpeta vendor

![](https://i.imgur.com/SV0Zr5D.png)

----

__(Subir archivo) Sexto__ paso, en nuestro servidor ya sea cPanel, Plesk o cualquier otro debemos dirigirnos a nuestro gestor de archivos. En la siguiente imagen puedes obtener una referencia de Plesk.
Normalmente los servidores tienes archivos por defecto, si es tu caso debes borrarlos todos dejar vacío

![](https://i.imgur.com/4ZMfi1n.png)

Agarra y arrastre tu archivo .zip comprimido, luego lo debes descomprimir como se muestra en las imagenes
![](https://i.imgur.com/LwHd8Nn.png)

![](https://i.imgur.com/EZRIkIk.png)

![](https://i.imgur.com/Y3qGtoU.png)

__IMPORTANTE__ Recuerda crear el archivo __.env__ copiandote del .env.example donde deberas colocar la conexion de tu base de datos.

![](https://i.imgur.com/yqXTvVB.png)

----

__Último paso__ debes de apuntar tu servidor a la carpeta `public` :)

![](https://i.imgur.com/nW6JHUV.png)

----

__(Importar SQL Base de datos) Septimo__ paso, Acede a tu phpMyAdmin y procede a importar el SQL que contiene la estructura básica. ![micro-cms.sql](https://github.com/leifermendez/micro-cms/blob/main/micro-cms.sql)

