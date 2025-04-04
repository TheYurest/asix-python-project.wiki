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

I \<EnergiaX\> ha de ser un _Int_, a més d'haber una per cada dificultat afegida a difs.json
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

Nota: L'element "BoscDens" mai no restarà ni sumarà energia al jugador, pel que els valors poden ser qualsevols, però encara així cal afegir un valor per dificultat.