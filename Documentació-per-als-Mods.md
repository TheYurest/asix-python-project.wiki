# Arxiu "defaults.json"
## Estructura
\<Nom de l'element\>: [\<Energia1\>, \<Energia2\>...]

On \<Nom de l'element\> ha de ser a aquesta llista (_Case sensitive_):
* Animal
* Cacador
* Trampa
* Llac
* Refugi
* BoscDens

(En cas de no ser a la llista, s'ignorarà)

I \<EnergiaX\> ha de ser un _Int_, a més d'haber una per cada dificultat afegida a difs.json, per ordre
L'energia, en cas de ser 0, serà l'energia per defecte per a l'element (útil per als refugis, on, per defecte, cura tota la vida del jugador)

## Exemple
`{
    "Animal":[1, 10],
    "Cacador":[-1, -10],
    "Trampa":[0, -1],
    "Llac":[2, 99],
    "Refugi": [0, 0],
    "BoscDens":[0, 0]
}`

Nota: L'element "BoscDens" mai no restarà ni sumarà energia al jugador, pel que els valors poden ser qualsevols, però encara així cal afegir un valor per dificultat, o el mod no serà reconegut correctament.



# Arxiu "difs.json"
## Estructura
\<Nom de la dificultat\>: \{
"hp":\<Vida màxima\>,
"x":\<Longitud del mapa\>,
"y":\<Altura del mapa\>,
"fow":\<Distància del fow\>,
"goal":\<Objectiu d'animals\>,
"elems":\<Llista d'elements\>
\}

\<Distància del fow\>: És la distància màxima a la que el jugador pot veure cap a zones inexplorades. En les dificultats per defecte, aquest valor és 3, 2, i 1 en Fàcil, Normal i Difícil, respectivament.

\<Llista d'elements\>: Aquesta llista és una altra llista de Json, que conté com a claus el nom de l'element, i com a valor el nombre d'aparicions. Les energies es defineixen a _defaults.json_

## Exemple
`{
    "Hide n Seek":{
        "hp":5,
        "x": 10,
        "y": 10,
        "fow": 2,
        "goal":5,
        "elems":{
            "Hidespot": 3,
            "Animal": 5,
            "Cacador": 5,
            "BoscDens":30,
            "Refugi":1
        }
    },"I Need Space":{
        "hp":69,
        "x": 40,
        "y": 40,
        "fow": 4,
        "goal":15,
        "elems":{
            "Hidespot": 3,
            "Animal": 45,
            "Cacador": 5,
            "BoscDens":95,
            "Refugi":10
        }
    }
}`

# Arxiu "elems.json"
No es fa servir, s'implementarà en el futur.
# Arxiu "modinfo.json"
## Estructura
"name": \<Nom del mod\>,
"description": \<Descripció del mod. Per ara no es fa servir, però és obligatori\>,
"banner": \<Logo del mod, opcional\>,
"author": \<Nom de l'autor. Si no s'especifica, serà \"Anon\". No es fa servir\>,
"version": \<Versió del mod. No es fa servir. Opcional\>


\<Logo del mod\> Pot ocupar vàries linees, però s'ha d'especificar noves linees amb \"\\n\"