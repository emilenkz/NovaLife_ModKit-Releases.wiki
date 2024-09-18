## CraftHelper
Permet de sauvegarder en base de données des recettes pour concevoir des objets et des véhicules.
Le plugin "BetterRecipe" intègre CraftHelper dans AAMenu simplifiant son utilisation.
Je vous recommandes d'utiliser ce plugin pour gérer vos différentes recettes.
Toutefois, si vous avez besoin d'utiliser CraftHelper en dehors de BetterRecipe, voici les différentes fonctions.

## Recipe & Ingredient (recette et ingrédient)
Voici la structure d'une recette :
- ${\color{Goldenrod}\normalsize{\textsf{Name}}}$ : Le nom du vêtement.
- ${\color{Goldenrod}\normalsize{\textsf{ObjectId}}}$ : ID de l'objet ou du véhicule
- ${\color{Goldenrod}\normalsize{\textsf{IsVehicle}}}$ : Valeur booléen indiquant s'il s'agit d'un objet ou d'un véhicule
- ${\color{Goldenrod}\normalsize{\textsf{Category}}}$ : Nom de la catégorie, vous filtrez vos recettes selon cette catégorie
- ${\color{Goldenrod}\normalsize{\textsf{IngredientList}}}$ : Liste des ingrédients au format JSON.
- ${\color{Goldenrod}\normalsize{\textsf{LIngredientList}}}$ : Liste des ingrédients (uniquement des objets)

Pour sérialiser ou désérialiser les ingrédients, utiliser les fonctions à votre disposition:
```c#
instanceDeRecipe.SerializeIngredients()
instanceDeRecipe.DeserializeIngredients()
```

Voici la structure d'un ingrédient:
- ${\color{Goldenrod}\normalsize{\textsf{ItemId}}}$ : ID de l'objet
- ${\color{Goldenrod}\normalsize{\textsf{Count}}}$ : Quantité requise de cet objet

## Récupérer les recettes
Pour récupérer l'ensemble des recettes de la table ${\color{NavyBlue}\normalsize{\textsf{Recipe}}}$, effectuer la requête suivante dans une fonction asynchrone.
```c#
var query = await CraftHelper.GetRecipes();
```

## Récupérer les recettes selon la catégorie
```c#
var query = await CraftHelper.GetRecipesByCategoryName("jardiland");
```

## Ajouter une recette
```c#
var query = await CraftHelper.AddRecipe(recipe);
```
