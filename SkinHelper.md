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
