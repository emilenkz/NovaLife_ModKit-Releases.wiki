## VehicleUtils
Quelques fonctions permettant de manipuler ou/et d'interagir avec les véhicules.

## Récupérer l'icon d'un véhicule
La fonction ${\color{NavyBlue}\normalsize{\textsf{getIconId(int modelId)}}}$ permet de récupérer l'icon d'un véhicule selon son modèle. 

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{modelId}}}$ : L'ID du modèle.
```c#
VehicleUtils.getIconId(modelId);
```

## Récupérer le nom d'un modèle
Une petite fonction simplifiant la récupération du nom d'un modèle.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{modelId}}}$ : L'ID du modèle.
```c#
ItemUtils.getModelNameByModelId(modelId)
```