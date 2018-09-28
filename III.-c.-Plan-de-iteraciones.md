<u>Primera Iteración</u>

Duración aproximada: 2 semanas
	Para la primera iteración se iniciará a implementar el servidor empezando a conectar clientes a este por medio de sockets. El jugador podrá iniciar el juego para hacer una petición para participar de este. Este podrá dibujar segmentos de rectas entre puntos para unirlos mientras se turna con su contrincante. El servidor estará atento a las acciones que enviará el cliente para que se produzca una actualización. El estado de la malla será enviado cuando el cliente lo solicite, esto ocurrirá cuando se haya completado el segmento que desee el jugador, específicamente cuando suelte el mouse.	

<u>Segunda Iteración</u>

Duración aproximada: 1 semana
	Durante esta segunda iteración el servidor verificará que solo dos jugadores puedan estar en el juego para poder iniciarlo. Este podrá recibir peticiones de otros jugadores pero los ingresará en una cola. El jugador podrá generar figuras al unir segmentos para iniciar al generar puntos. El cliente podrá conocer el estado del juego en tiempo real.  Cuando se acaban los puntos, el juego termina, se da el ganador, estos jugadores salen de la cola  y los dos siguientes podrán iniciar un nuevo juego.

<u>Tercera Iteración</u>
Duración aproximada: 1 semana
	En la última iteración el jugador ganará puntos según la cantidad de segmentos por cada figura previamente formada. La figura cambiará de color y dentro de esta no se podrán generar más segmentos ni figuras. EL juego podrá leer através del cliente un archivo JSON para graficar lo que el servidor muestra en la malla. El servidor indicará a los jugadores cuando el juego termina para darle espacio a otros.
