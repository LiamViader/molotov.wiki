Bones, aquesta és la wiki de la meva demo.
El joc consisteix en aconseguir omplir al màxim el dipòsit del teu cotxe en 10 minuts. Per a això comptes amb una ampolla de 0,5 litres la qual hauràs d'anar omplint amb la benzina dels cotxes dels demés i buidant-la al teu (cotxe taronja). Mentrestant vindran diferents tipus d'enemics i intentaràn matar-te, intenta esquivar-los amb el dash i disparar-los amb els tres tipus d'arma que pots aconseguir.

Les parts més rellevants de l'implementació han sigut tant el moviment del personatge, com el dels enemics. Per al personatge he fet un tractament d'inputs amb un atribut "accio" guardat al personatge que m'ajudava a poder bloquejar segons quines accions si s'estaven fent altres. També bloquejava certes accions amb el atribut cooldown. Per als enemics he fet que tinguéssin 3 estats, i segons la distància que estiguessin del jugador es possesin en un o altre. Si estan lluny van donant voltes pel mapa, si estan a mitja distancia comencen a perseguir-te i si son suficient a prop t'ataquen. També ha sigut bastant costosa l'interacció amb els cotxes ja que el arcade physics no hi ha manera de saber si ha deixat de colisionar un cos i per tant he hagut d'ajudar-me d'alguna variable booleana. Per a afegir bales he fet un mètode afegir_bala() que m'ha simplificat molt tot, lo complicat ha sigut fer que les bales sortíssin de la punta del arma, que ha requerit fer bastantes operacions amb vectors. A part d'això crec que no hi ha cap tema especialment rellevant a tractar.

No he sigut capaç de fer que es guardi partida, ja que no em deixa passar els objectes de tipus group al localStorage i no he sapigut solucionar-ho. Per a spawnear els enemics he determinat uns rectangles com a zones d'spawn i apareixien dins d'aquests en un punt random, però haurien de respectar la condició que el punt sigui fora de la camera del jugador, segueixen apareixent a la camera i tampoc entenc perquè. També comentar, que vaig implementar el tractament de fer atac cos a cos però no ho he vist gaire viable al final perquè no era molt bona estratègia així que no he implementat el resultat de l'acció atac cos a cos. L'últim problema i el més greu és que no funciona al github pages, perquè no carrega els resources. En local si que funcionava, i les rutes haurien d'estar bé.
A part d'això m'ha agradat fer aquest treball menys per la part de que phaser no tingui interfície gràfica ja que fer el mapa per exemple ha sigut molt tediós.

Per últim, dir que m'he quedat sense temps, però l'idea era implementar una tenda en la que es pogués canviar els punts per millores d'arma i de personatge, per això aquests dos tenen tants atributs, i hauria sigut un moment fer-ho però no he tingut temps. Per això també el dash té un atribut upgradeat, i si es posés a true, ja té l'implementació feta del seu comportament, que es que pots continuar el dash un temps seguit inclus canviant de direcció.

[https://arbol-solitario.github.io/DemoMolotov/](https://arbol-solitario.github.io/DemoMolotov/)

deixo l'enllaç però com he dit no funciona aquí, i no entenc perquè.




Manual d'usuari:
Tecles:
E->interactuar (sobre arma o municio les agafes) (si t'enganxes a un cotxe mentres presiones treus o poses benzina segons sigui el del personatge o no)
A,W,S,D->moviment
Space->dash (fa un dash en la direcio AWSD que presionis)
R-> Recarrega el arma
MouseClick->dispara en aquella direcció en cas que quedin bales, en cas que no, recarrega

Funcionament:
El cotxe taronja és el teu i és en el que omples la benzina, es troba en la cantonada dreta d'abaix del mapa. De tots els altres cotxes es pot agafar benzina. Els blaus solen tenir-ne més que els verds. Si et dona una bala perds vida (normalment 1, peró si augmenta molt la dificultat hi ha enemics que treuen 2) i et tornes inmortal per un moment. Mentres fas el dash ets inmortal també. L'objectiu és omplir el màxim de litres abans que s'acabi el temps o et moris.

PD: el joc es diu Molotov perquè el joc complet va de crear coctels molotov aconseguint els ingredients a cada minijoc, en aquest s'aconsegueix la benzina.
