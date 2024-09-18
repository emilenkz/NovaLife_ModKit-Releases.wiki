## ProximityHelper
Permet de récupérer les objets à proximité du joueur ou de savoir si un objet en particulier est à proximité.

## Récupérer les objets à proximité
Voici la structure d'une recette :
- ${\color{Goldenrod}\normalsize{\textsf{Name}}}$ : Le nom du vêtement.
- ${\color{Goldenrod}\normalsize{\textsf{ObjectId}}}$ : ID de l'objet ou du véhicule
- ${\color{Goldenrod}\normalsize{\textsf{IsVehicle}}}$ : Valeur booléen indiquant s'il s'agit d'un objet ou d'un véhicule
- ${\color{Goldenrod}\normalsize{\textsf{Category}}}$ : Nom de la catégorie, vous filtrez vos recettes selon cette catégorie
- ${\color{Goldenrod}\normalsize{\textsf{IngredientList}}}$ : Liste des ingrédients au format JSON.
- ${\color{Goldenrod}\normalsize{\textsf{LIngredientList}}}$ : Liste des ingrédients (uniquement des objets)

```c#
_menu.AddProximityTabLine(PluginInformations, 1651, "PANNEAU", (ui) =>
{
    Player player = PanelHelper.ReturnPlayerFromPanel(ui);
});
```