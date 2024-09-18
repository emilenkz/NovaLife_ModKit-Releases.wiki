## CraftHelper
Permet de sauvegarder en base de données des recettes pour concevoir des objets et des véhicules.
Le plugin "BetterRecipe" intègre CraftHelper dans AAMenu simplifiant son utilisation.
Je vous recommandes d'utiliser ce plugin pour gérer vos différentes recettes.
Toutefois, si vous avez besoin d'utiliser CraftHelper en dehors de BetterRecipe, voici les différentes fonctions.

## Recipe (recette)
Voici la structure d'une recette :
- ${\color{Goldenrod}\normalsize{\textsf{Name}}}$ : Le nom du vêtement.
- ${\color{Goldenrod}\normalsize{\textsf{ObjectId}}}$ : ID de l'objet ou du véhicule
- ${\color{Goldenrod}\normalsize{\textsf{IsVehicle}}}$ : Valeur booléen indiquant s'il s'agit d'un objet ou d'un véhicule
- ${\color{Goldenrod}\normalsize{\textsf{Category}}}$ : Nom de la catégorie, vous filtrez vos recettes selon cette catégorie
- ${\color{Goldenrod}\normalsize{\textsf{IngredientList}}}$ : Liste des ingrédients (uniquement des objets)

## Récupérer les recettes
Pour récupérer l'ensemble des recettes de la table ${\color{NavyBlue}\normalsize{\textsf{Recipe}}}$, effectuer la requête suivante dans une fonction asynchrone.
```c#
var query = await CraftHelper.GetRecipes();
```
