Es posible utilizar _gcc_ para compilar cada vez mediante consola, pero esto se puede convertir en algo tedioso e incluso peligroso si nos equivocamos al introducir los ficheros.

Por ello existe un fichero _Makefile_ que nos ayudará en esta tarea. Cada equipo tendrá que modificar el fichero para que funcione, pero puede usar el ejemplo del equipo del Módulo 1 para completar el _Makefile_ -hay que incluir cada .c que se quiera compilar-. 

Después simplemente utilizando, por ejemplo, el comando `make moduloUno`se compilará el código correspondiente al primer módulo y se dejará el binario en la carpeta _bin_.

El _Makefile_ puede llegar a ser un fichero muy complejo. Para más funcionalidades e información, se puede consultar el siguiente enlace: [A Simple Makefile Tutorial](http://www.cs.colby.edu/maxwell/courses/tutorials/maketutor/).