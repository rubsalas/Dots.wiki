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
