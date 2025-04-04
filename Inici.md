# Inici
Aquest és l'inici de la Wiki del PROJECTE BESTIAL!
## Abans del menú principal
En iniciar el programa, primer s'ens demanarà dues coses:
1. Si volem carreguar els mods o no. Qualsevol input que no sigui part de la string \"yes\" es considerarà com a \"no\".
2. El nostre personatge. De moment, nomès hi han quatre personatges disponibles. El 4rt causa una distorsió visual, però no afecta a la jugabilitat
## El menú principal
### Sense mods (Vanilla)
![image](https://github.com/user-attachments/assets/ed64239c-9849-4b06-beb2-700562a3cbf4)

El menú ens demanarà una selecció entre 1 i 3, sent 1 la dificultat fàcil, 2 la normal, i 3 la difícil. En seleccionar-la, s'ha de premer \[Enter\].
Si l'input és invàlida, es tornarà a demanar.
### Amb mods
![image](https://github.com/user-attachments/assets/641d1c43-20c2-406d-8686-eca52afc2bc7)
En seleccionar mods, el programa escanejarà la carpeta \"mods\/\" al directori del programa, i sortiran a la part inferior del menú, on es podran seleccionar amb el prefix \"m\".
### Mod -> Dificultats
Una vegada seleccionat el mod, s'haurà de seleccionar una de les seves dificultats disponibles. Aquesta vegada, qualsevol selecció no vàŀlida tornarà al menú principal.

## Jugabilitat

Durant el joc, es mostrarà el mapa actual. A sobre del mapa, es pot veure l'energia actual del jugador, juntament amb el seu màxim. A la part inferior, es veu la quantitat d'animals restants per complir l'objectiu (Aquest pot ser diferent al nombre actual d'animals al mapa, però les dificultats _Vanilla_ estan configurades per que coincideixin)

Seguidament, ens demanarà el nostre moviment. Aquest ha de ser "w", "a", "s", "d", sent tant majúscules com minúscules vàŀlid. En cas d'introdüir qualsevol altre cosa, cap moviment s'efectuarà i, en cas d'estar sobre una trampa, es tornarà a dedüir l'energia corresponent.

L'objectiu és passar sobre tots els animals, fotografiant-los, sense quedar-se sense energia (passant per trampes o sent disparat per el caçador).

### Elements
Animal: La seva icona és la lletra \"A\".
Caçador: La seva icona és un rei d'escacs, "♔".
- Llac: La seva icona és la lletra "L".
- Bosc Dens: La seva icona és la lletra "B", i no es pot passar per sobre.
- Refugi: La seva icona és la lletra "R". Juntament amb la trampa, son els únics elements que no desapareixen del tauler quan el jugador passa per sobre.
- Trampa: La seva icona és la lletra "T". Juntament amb el refugi, son els únics elements que no desapareixen del tauler quan el jugador passa per sobre.

## Final del joc
En terminar el joc, si el jugador s'ha quedat sense energia, es mostrarà un text dient que el jugador ha perdut.
Si el jugador, al contrari, ha fotografiat tots els animals, es mostrarà un text dient que el jugador ha guanyat.

Després d'això, el programa terminarà.