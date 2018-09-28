1. El jugador quiere realizar una petición para jugar.
    * Se creará una ventana de espera para los dos primeros jugadores que iniciarán el juego sin estar en la cola.
    * Se creará otra ventana de espera para cuando hayan 3 o más jugadores.

2. El jugador quiere realizar una petición para jugar.
    * Se creará una ventana de espera para los dos primeros jugadores que iniciarán el juego sin estar en la cola.
    * Se creará otra ventana de espera para cuando hayan 3 o más jugadores.

3. El servidor recibe la petición e ingresa al jugador a una cola
    * El servidor recibe los datos del jugador e inserta estos datos a una cola manejada internamente por el mismo.
    * Cuando un jugador está en la cola, se le enviará un mensaje indicando que espere.

4. El servidor quiere verificar que hayan dos jugadores para iniciar el juego.
   * Cuando haya dos jugadores conectados al servidor inicia el juego.
   * Si se conectan más, estos pasan a una cola de espera hasta que el juego actual haya concluido.
   * Cuando el primer juego termina, el servidor saca a los jugadores participantes y comienza un juego nuevo para los 
     jugadores de la cola


5. El servidor quiere escuchar las conexiones entrantes por un socket
   * Se creará un thread que esté siempre recibiendo nuevas conexiones de clientes(jugadores).
 
6. El jugador quiere dibujar segmentos de recta para unir los puntos por turno
   * Los segmentos de recta se dibujarán cuando la aplicación detecte que se hizo click en dos puntos adyacentes uno del 
     otro.
   * Si se hace click en un punto y luego se hace click en otro punto no adyacente al primer punto no se creará una línea 
     y el jugador no perderá su turno.
   * Si se hace click en un punto y luego se vuelve a hacer click en ese mismo punto se cancelará la creación de una línea 
     asociada a ese punto y el jugador no perderá su turno.
   * Al crear una línea pasa a ser el turno del otro jugador

7. El jugador quiere formar figuras para generar puntos al unir segmentos.
   * Cuando la aplicación detecte que hay tres o más líneas que coinciden en alguno de los pares ordenados de sus extremos 
     (es decir, que estén formando una figura), se sumarán puntos al jugador responsable de crear el segmento que completa 
     la línea. 

8. La figura cambia de color para no ser utilizada nuevamente.
    * Una vez una figura es completada, el espacio entre las líneas en llenado y no se puede utilizar esa área de juego. 

9. El jugador obtendrá puntos según la cantidad de segmentos por cada figura completada.
    * Cada línea valdrá 3 puntos, mientras más líneas contenga la figura más puntos se sumarán al jugador

10. El servidor quiere enviar el estado de la malla cuando el cliente lo solicite (al soltar el mouse).
    * Se creará un archivo JSON donde se guardará el estado de la malla.
    * Este archivo será enviado y recibido a través del servidor a ambos clientes (jugadores).

11. El cliente quiere enviar sus acciones al servidor para que se actualice.
    * Cuando se complete una línea en la malla, el turno terminará para el cliente (jugador).
    * El archivo JSON será enviado a través del servidor para que la malla del otro cliente(jugador) sea actualizada.
    * El turno para el otro cliente(jugador) inicia ya con los cambios efectuados.

12. El cliente quiere conocer el estado del juego en tiempo real.
    * El servidor debe ser capaz de actualizar la malla en tiempo real, por lo que debe estar constantemente enviando y 
      recibiendo las acciones de cada jugador

13. El cliente quiere leer el archivo JSON para graficar lo que el servidor muestra en la malla
    * Una vez la aplicación del jugador recibe el archivo JSON del otro jugador por parte del servidor, dicho archivo se 
      lee y se efectúan los cambios que contenga sobre la malla

14. Al terminar, se crea un nuevo juego y se toman los primeros jugadores de la  cola.
    * El servidor borra la anterior malla y reinicia los puntajes a 0
    * Se crea una nueva malla limpia y se toman a los primeros dos jugadores en ingresar a la cola.

15. El servidor indica a los jugadores cuando el juego termina
    * El juego termina cuando ya no haya movimientos o cuando se complete un cierto número de puntos

