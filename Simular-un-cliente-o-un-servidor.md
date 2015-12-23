Hasta tener un cliente o un servidor que funcione, es posible que sea necesario emular uno de los dos puntos. Para ello se puede usar el comando **netcat**, de la siguiente forma:

* netcat -l -p _puerto_ - De esta forma establecemos un servidor en _localhost_.
* netcat localhost _puerto_ - Establecer una conexión con el servidor.

Esto puede servirnos para realizar nuestras propias pruebas sin necesidad de tener que esperar a que el equipo del otro módulo termine su desarrollo.