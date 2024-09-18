## ProximityHelper
Permet de récupérer les objets à proximité du joueur sous réserve qu'ils soient sur le même terrain que le joueur.
AAMenu dispose d'une [section dédié à la proximité](https://github.com/Aarnow/NovaLife_ModKit-Releases/wiki/AAMenu#ajouter-une-proximit%C3%A9) permettant d'ajouter des actions qui ne s'affiche que si les objets sont à proximité du joueur.

## Récupérer les objets à proximité
La méthode ${\color{NavyBlue}\normalsize{\textsf{GetNearbyObjectsId(Player player)}}}$ retourne les ID des différents objets à proximité du joueur, sans doublon.

```c#
List<int> objects= ProximityHelper.GetNearbyObjectsId(player);
```

## Savoir si un objet spécifique est à proximité
La méthode ${\color{NavyBlue}\normalsize{\textsf{IsObjectNearby(Player player, int id)}}}$ retourne vrai si l'objet ayant l'ID renseigné en paramètre correspond à un objet à proximité.

```c#
//retourne vrai s'il y a un vase à proximité du joueur
List<int> objects= ProximityHelper.IsObjectNearby(player, 21);
```