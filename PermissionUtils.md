## PermissionUtils
Permet d'interagir plus facilement avec les ${\color{LimeGreen}\normalsize{\textsf{permissions d'entreprise}}}$ des joueurs.

## Récupérer les permissions d'un joueur
Permet d'ajouter un attribut utilisé pour associer un texte compréhensible et plus explicite lorsqu'une valeur de l'énumération est appelée.

```c#
//récupère les permissions du joueur en paramètre
var permissions = await PermissionUtils.GetPlayerPermission(player);

//vérifier si le joueur possède le droit de virer et de recruter dans sa société
if (permissions.virerPermission && permissions.recruterPermission)
{
    //votre code
}
else player.Notify("PermissionUtils", "Vous ne disposez pas des droits permissions", Life.NotificationManager.Type.Warning)
```