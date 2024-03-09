## Introduction

SkinHelper est une classe utilitaire introduisant une façon différente de gérer les vêtements des joueurs.
Dans la base de données de ModKit, vous y trouverez une table "Cloth" dans lequel nous stockons:
- les vêtements achetable en jeu
- les vêtements non-achetable (exemple: tenue de pompier)
- les vêtements personnalisés

L'autre particularité c'est que vous pouvez personnalisé n'importe quel tshirt ou pantalon.

## Peupler la base de données

Si vous réalisez un plugin nécessitant la présence des différents vêtements natif au jeu dans votre table Cloth, vous devriez créer une commande exécutant la fonction PopulateDb (Les gérants du serveur n'auront qu'à la lancer une seule fois pour peupler la base de données)
Si votre plugin dépend du module externe AAMenu, celui-ci s'occupe de peupler la base de données automatiquement à son lancement.

## Créer un vêtement personnalisés

Pour ajouter un nouveau vêtement vous pouvez utiliser la fonction CreateCloth.
Voici les paramètres de cette fonction.
- modelId : L'identifiant du vêtement existant dans la base de données à partir duquel créer une variante. Il peut également représenter l'identifiant d'un article personnalisable (t-shirt/pantalon stockable dans l'inventaire).
- clothDataUrl : L'URL redirigeant vers le flocage du vêtement.
- clothName : Le nom du vêtement.
- price : Le prix du vêtement (optionnel, par défaut à 0).
- usedClothDataUrl : L'URL du vêtement vers le flocage du vêtement endommagé (optionnel).

