III. b. Distribución de Historias de Usuario

* El jugador quiere realizar una petición para jugar.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Baja
* El cliente quiere conectarse al servidor por un socket.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Baja
* El servidor recibe la petición e ingresa al jugador a una cola.
  * Criticalidad (Valor): Media
  * Frecuencia de Uso: Baja
* El servidor quiere verificar que hayan dos jugadores para iniciar el juego.
  * Criticalidad (Valor): Media
  * Frecuencia de Uso: Baja
* El servidor quiere escuchar las conexiones entrantes por un socket.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* El servidor quiere dibujar segmentos de recta para unir los puntos por turno.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* El jugador quiere formar figuras para generar puntos al unir segmentos.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Media
* La figura cambia de color para no ser reutilizada.
  * Criticalidad (Valor): Baja
  * Frecuencia de Uso: Media
* El jugador obtendrá puntos según la cantidad de segmentos por cada figura completada.
  * Criticalidad (Valor): Media
  * Frecuencia de Uso: Alta
* El servidor quiere enviar el estado de la malla cuando el cliente lo solicite (al soltar el mouse).
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* El cliente quiere enviar sus acciones al servidor para que este se actualice.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* El cliente quiere conocer el estado del juego en tiempo real.
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* El cliente quiere leer el archivo JSON para graficar lo que el servidor muestra en la malla.  * 
  * Criticalidad (Valor): Alta
  * Frecuencia de Uso: Alta
* Al terminar se crea un nuevo juego y se toman los primeros jugadores de la cola.
  * Criticalidad (Valor): Media
  * Frecuencia de Uso: Baja
* El servidor indica a los jugadores cuando el juego termina.
  * Criticalidad (Valor): Baja
  * Frecuencia de Uso: Baja
