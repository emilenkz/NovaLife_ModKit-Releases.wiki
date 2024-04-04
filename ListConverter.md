## ListConverter
Permet d'écrire et de lire le type ${\color{LimeGreen}\normalsize{\textsf{List}}}$.

## Ecrire une liste au format JSON
Cette fonction prend en paramètre une ${\color{LimeGreen}\normalsize{\textsf{List<int>}}}$ et retourne son JSON.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{list}}}$ : Liste à convertir en JSON
```c#
ListConverter.WriteJson(list);
```

## Lire une liste au format JSON
Cette fonction prend en paramètre un ${\color{LimeGreen}\normalsize{\textsf{string}}}$ et retourne une ${\color{LimeGreen}\normalsize{\textsf{List<int>}}}$.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{json}}}$ : JSON à convertir en liste
```c#
ListConverter.ReadJson(list);
```
