## ItemUtils
Quelques fonctions permettant de manipuler ou/et d'interagir avec les différents objets.

## Récupérer l'icon d'un objet
La fonction ${\color{NavyBlue}\normalsize{\textsf{getIconIdByItemId(int itemId)}}}$ permet de récupérer l'icon de l'objet transmis en paramètre.   

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{itemId}}}$ : L'ID de l'objet dont l'ID de l'icône sera récupéré.
```c#
//Dans cette exemple, nous allons récupérer l'icon d'une hache
ItemUtils.GetIconIdByItemId(32);
```

## Initialiser un objet avec des données
Sur Nova Life, certains objets possèdes des données comme un "Steak" (la cuisson en pourcentage).  
Ajouter un objet nécessitant une données avec pour valeur null entraine automatique des erreurs dès que vous souhaitez interagir avec celui-ci.  
La fonction ${\color{NavyBlue}\normalsize{\textsf{ApplyItemData(int itemId)}}}$ retourne les données par défaut nécessaire à l'initialisation de l'objet en paramètre.  

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{itemId}}}$ : L'ID de l'objet
```c#
ItemUtils.ApplyItemData(1);
```

## Récupérer un objet
Une petite fonction simplifiant la récupération d'un objet.

Voici les paramètres de cette fonction.  
- ${\color{Goldenrod}\normalsize{\textsf{itemId}}}$ : L'ID de l'objet à récupérer
```c#
ItemUtils.GetItemById(1);
```

## Supprimer les objets au sol
Une fonction permettant de supprimer tous les objets drop, aucun paramètre n'est requis.

```c#
ClearAllDroppedItems()
```