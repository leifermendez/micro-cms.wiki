### Instalación en cPanel, Plesk (Hosting compartido)
> Sigue los siguientes pasos en orden para una instalacion exitosa. Se requiere conocimientos basicos de php y tener instalado __[composer](https://getcomposer.org/doc/00-intro.md)__  en tu maquina.

El primero paso es descargar el proyecto en formato `.zip` lo puedes hacer dando click en descargar

![](https://i.imgur.com/IqwqOKJ.png)

Segundo paso proceda a descomprimir el archivo en una carpeta, debe tener una estructura de archivo similar a esta. Como se puede observar __no existe la carpeta `vendor`__. 
![](https://i.imgur.com/4vCVNMe.png)

Tercer paso se debe instalar dependencias, es tan sencillo como escribir el siguiente comando
`composer install` es __importante__ que te encuentres ubicados en la carpeta del proyecto.
Este paso puede tardar algunos minutos dependiendo de tu velocidad de internet y debes cumplir con los requisitos del sistema __PHP 7.1 o superior__
![](https://i.imgur.com/awzYzA1.png)

Cuarto paso, una vez finalizada la instalación de las dependencias debes observar que ahora se creó carpeta nueva llamada vendor

![](https://i.imgur.com/yNOsmnl.png)

Quinto paso ahora debemos comprimir todos los archivos en un zip con la diferencia que tenemos la carpeta vendor
![](https://i.imgur.com/SV0Zr5D.png)

Sexto paso, en nuestro servidor ya sea cPanel, Plesk o cualquier otro debemos dirigirnos a nuestro gestor de archivos. En la siguiente imagen puedes obtener una referencia de Plesk.
Normalmente los servidores tienes archivos por defecto, si es tu caso debes borrarlos todos dejar vacío

![](https://i.imgur.com/4ZMfi1n.png)

Agarra y arrastre tu archivo .zip comprimido, luego lo debes descomprimir como se muestra en las imagenes
![](https://i.imgur.com/LwHd8Nn.png)
![](https://i.imgur.com/EZRIkIk.png)
![](https://i.imgur.com/Y3qGtoU.png)