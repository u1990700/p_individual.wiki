i. Introducció:

El joc que hi ha en aquest repositori és un joc de cartes dissenyat amb Phaser 3.0 i Javascript. Té dos modes de joc, un que consisteix a fer una partida i acabar-la al moment i l'altre més extens que és un mode infinit on s'anirà fent punts fins que el comptador arribi a 0.

ii. Descripció del disseny del joc:

El joc té un disseny senzill, en el que els menús són intuïtius. El mode 1 que és el normal que jugues i s'acaba la partida té un disseny amb un fons per destacar les cartes i on boto per guardar la partida. El mode 2 és l'infinit on s'ha decidit que es reduirà el temps 10 segons per ronda fins a un màxim de 10 per augmentar la seva dificultat; tot i això, cal sumar el sistema de puntuació.

iii. Descripció de les parts més rellevants:

Per a aquesta implementació cal destacar que els dos modes de joc són quasi paral·lels amb modificacions, la creació de comptadors i de cartes de manera progressiva dins del memoryinf.js i el sceneInf.js és el que més destacaria. El rànquing amb les respectives puntuacions.

iv. Conclusions i problemes trobats:

Els problemes principals han sigut guardar i carregar partida, a causa dels dos modes de joc caldria fer una altra sessionStorage o implementar una nova base de dades. Treballar amb Phaser 3.0 és complicat, la documentació del mateix hauria de ser prou, això no obstant, moltes funcions depenen d'altres llibreries o tenir el Phaser configurat en servidor i molts altres problemes que ha causat.
És possible que quan es vulgui jugar al mode de joc 2 no carregui. Cal aplicar les opcions per defecte al menú abans de jugar la partida si això arriba a passar.

