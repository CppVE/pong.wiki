## Ideas

* diseño visual
* librería / framework
    * http://www.sfml-dev.org/
    * https://www.libsdl.org/
    * https://godotengine.org/
    * http://liballeg.org/
    * Escribir un *thin wrapper* para OpenGL y OpenAL (si alguien está interesado en esa parte)
    * http://www.raylib.com/

* referencias

https://es.wikipedia.org/wiki/Pong

## Características
* multiplataforma
* un jugador contra la computadora".
* multijugador (más de 2), un pong no convencional que no sea solamente 2 jugadores en un cuadrado, sino varios jugadores en un polígono. El siguiente enlace se limitó a 4 jugadores en el mismo cuadrado, pienso más bien en polígonos superiores. Por ejemplo en un hexágono 3 o 6 jugadores. 4 u 8 jugadores en un octágono, etc.  
http://www.html5gamedevs.com/topic/13472-four-player-pong-example-with-socketio/
* posibilidad de un pong para Telegram? (HTML5, Godot supuestamente exporta a HTML5)
* Pong3d 
http://www.html5gamedevs.com/topic/25536-3d-pong/
* Esto podría ser luego de la versión 1.0, pero el juego debería poderse jugar en línea (Usar sockets)
    * Si el juego va a ser en línea, me parece necesario que el gameplay sea determinístico, más información aquí http://gafferongames.com/networked-physics/deterministic-lockstep/
    * Establecer una manera de asegurarse que todos los clientes sean iguales, para evitar cheats, ej. incluir un checksum del binario en el proceso de build para esto.
* Establecer un *pipeline* que facilite a un artista poder visualizar cambios inmediatamente en el juego. Ej., un cambio en un shader, un cambio de un sprite.
* Establecer una manera que permita alterar parámetros del juego y que se puedan ver los resultados inmediatamente, ej. propiedades de elasticidad de la pelota, velocidad de movimiento.
* Veo que SFML no incluye tweens, sería bueno incorporarlos para algunos efectos visuales, ver esta charla https://www.youtube.com/watch?v=Fy0aCDmgnxg
* Uso de características modernas de C++, C++11 y C++14 por lo menos.
* Caida de objetos que puedan multiplicar la bola y/o aumentar tamaño. Llevar un Score con cada toque a ella.

## Sugerencias
* ver tutorial que se compartió en el grupo de juego Arkanoid, ahí ya se explica la pelota y la colisión con la "paleta", sirve de base para Pong también.
https://www.youtube.com/watch?v=_4K3tsKa1Uc
* escoger una licencia 
http://choosealicense.com/


## Metodología de Trabajo