## Introduction

SkinHelper est une classe utilitaire introduisant une façon différente de gérer les vêtements des joueurs.
Dans la base de données de ModKit, vous y trouverez une table "Cloth" dans lequel nous stockons:
- les vêtements achetable en jeu
- les vêtements non-achetable (exemple: tenue de pompier)
- les vêtements personnalisés

L'autre particularité c'est que vous pouvez personnalisé et enregistrer n'importe quel tshirt ou pantalon (H/F).
D'autres fonctionnalités sont à votre disposition pour vos plugins respectifs.

## Peupler la base de données

Si vous réalisez un plugin nécessitant la présence des différents vêtements natif au jeu dans votre table Cloth, vous devriez créer une commande exécutant la fonction PopulateDb (Les gérants du serveur n'auront qu'à la lancer une seule fois pour peupler la base de données)
Si votre plugin dépend du module externe AAMenu, celui-ci s'occupe de peupler la base de données automatiquement à son lancement.
```c#
 new SChatCommand("/mkclothmyplugin", new string[] { "/mkcmyplugin" }, "Permet d'ajouter les vêtements de base dans la table \"Cloth\" en base de données.", "/mkcmyplugin", (player, arg) =>
 {
     if (player.IsAdmin) SkinHelper.PopulateDb();
     else player.Notify("Stop!", "Vous n'avez pas l'autorisation d'exécuter cette commande.", NotificationManager.Type.Error);
 }).Register();
```

## Créer un vêtement personnalisés

Pour ajouter un nouveau vêtement vous pouvez utiliser la fonction CreateCloth.
Voici les paramètres de cette fonction.
- modelId : L'identifiant du vêtement existant dans la base de données à partir duquel créer une variante. Il peut également représenter l'identifiant d'un article personnalisable (t-shirt/pantalon stockable dans l'inventaire).
- clothDataUrl : L'URL redirigeant vers le flocage du vêtement.
- clothName : Le nom du vêtement.
- price : Le prix du vêtement (optionnel, par défaut à 0).
- usedClothDataUrl : L'URL du vêtement vers le flocage du vêtement endommagé (optionnel).
```c#
//admettons que l'ID du Marcel = 10
//Nous voulons créer une variante du Marcel qui serait Noir et au prix de 10.99€
SkinHelper.CreateCloth(10, url_image_pixel_noir, "Marcel noir", 10.99, url_image_pixel_noir_avec_tache_de_cafe);
```

## Equiper un vêtement
Pour qu'un joueur puisse s'équiper d'un vêtement présent dans la table Cloth de notre base de données, vous pouvez utiliser la fonction EquipCloth(Player player, int clothId).
Cette fonction ne fonctionne que pour les vêtements considérés comme "virtuel" (qui ne se stockent pas dans l'inventaire).
```c#
SkinHelper.EquipCloth(player, clothId);
```
## Afficher les vêtements selon leurs type

## Acquérir un vêtement

## Retirer/Vendre un vêtement
