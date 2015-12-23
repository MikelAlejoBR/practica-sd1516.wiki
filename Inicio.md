¡Bienvenido al a Wikipedia del repositorio! Aquí se pueden recoger trucos o facilidades para llevar a cabo el proyecto.

# Utilizar make para compilar
Es posible utilizar _gcc_ para compilar cada vez mediante consola, pero esto se puede convertir en algo tedioso e incluso peligroso si nos equivocamos al introducir los ficheros. Por ello existe un fichero _Makefile_ que nos ayudará en esta tarea. Cada equipo tendrá que modificar el fichero para que funcione, pero puede usar el ejemplo del equipo del Módulo 1 para completar el _Makefile_ -hay que incluir cada .c que se quiera compilar-. Después simplemente utilizando el comando `make moduloUno` se compilará el código correspondiente al primer módulo y se dejará el binario en la carpeta _bin_.

# Simular un cliente o un servidor
Hasta tener un cliente o un servidor que funcione, es posible que sea necesario emular uno de los dos puntos. Para ello se puede usar el comando **netcat**, de la siguiente forma:

* netcat -l -p _puerto_ - De esta forma establecemos un servidor en _localhost_.
* netcat localhost _puerto_ - Establecer una conexión con el servidor.

Esto puede servirnos para realizar nuestras propias pruebas sin necesidad de tener que esperar a que el equipo del otro módulo termine su desarrollo.