## DateUtils
Quelques fonctions simplifiant l'utilisation du type ${\color{LimeGreen}\normalsize{\textsf{DateTime}}}$ et son enregistrement avec l'ORM.

## Obtenir une date numérique
Une méthode consistant à récupérer la date  d'aujourd'hui au format "ddMMyyyy".  

```c#
DateUtils.GetNumericalDateOfTheDay();
```

## Convertir une date numérique
Cette fonction permet de lire et de renvoyer une date numérique.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{numericalDate}}}$ : Date au format numérique.
```c#
//Dans cette exemple, nous allons obtenir "03/05/2024"
DateUtils.ConvertNumericalDateToString(3052024);
```