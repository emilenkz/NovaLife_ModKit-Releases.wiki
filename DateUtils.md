## DateUtils
Quelques fonctions simplifiant l'utilisation du type ${\color{LimeGreen}\normalsize{\textsf{DateTime}}}$.

## Obtenir le temps actuel
Cette fonction permet d'obtenir le temps actuel sous forme de nombre de secondes écoulées depuis l'époque Unix.

```csharp
// Exemple d'utilisation : obtenir le temps actuel en nombre de secondes
long currentTime = DateUtils.GetCurrentTime();
```

## Comparer avec le temps actuel
Cette fonction permet de comparer un temps donné avec le temps actuel et de calculer le temps écoulé depuis ce temps donné.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{time}}}$ : Le temps actuel en nombre de secondes depuis l'époque Unix.
```c#
// Exemple d'utilisation : comparer un temps donné avec le temps actuel
long savedTime = 3052024; // Exemple de temps sauvegardé
TimeSpan elapsedTime = DateUtils.CompareWithCurrentTime(savedTime);
```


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