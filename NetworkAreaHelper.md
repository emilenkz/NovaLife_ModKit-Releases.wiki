## Introduction
NetworkAreaHelper est une classe utilitaire mettant à votre disposition de nombreuses fonctions simplifiant votre interaction avec les terrains et leurs objets.

### Placer un objet dans une zone
Cette fonction permet de placer un objet sur un terrain, avec l'ID de l'objet, la position, la rotation, l'état "intérieur" et le steamId du joueur.

**Paramètres :**
- ${\color{Goldenrod}\normalsize{\textsf{areaId}}}$ : L'ID de la zone où l'objet sera placé.
- ${\color{Goldenrod}\normalsize{\textsf{itemId}}}$ : L'ID de l'objet à placer.
- ${\color{Goldenrod}\normalsize{\textsf{position}}}$ : La position où l'objet sera placé.
- ${\color{Goldenrod}\normalsize{\textsf{rotation}}}$ : La rotation de l'objet.
- ${\color{Goldenrod}\normalsize{\textsf{interior}}}$ : Indique si l'objet est à l'intérieur ou non.
- ${\color{Goldenrod}\normalsize{\textsf{steamId}}}$ : L'ID Steam du joueur plaçant l'objet.

```c#
// Exemple d'utilisation :
PlaceObject(1, 100, new Vector3(0, 0, 0), new Quaternion(0, 0, 0, 0), true, player.steamId);
```

### Retirer un objet d'un terrain
Cette fonction permet de retirer un objet d'une zone spécifiée en utilisant son ID.

**Paramètre:**
- ${\color{Goldenrod}\normalsize{\textsf{areaId}}}$ : L'ID de la zone d'où l'objet sera retiré.
- ${\color{Goldenrod}\normalsize{\textsf{id}}}$ : L'ID de l'objet à retirer.
```c#
// Exemple d'utilisation :
RemoveObject(1, 100);
```

### Retirer un objet d'une zone (par netId)
Cette fonction permet de retirer un objet d'une zone spécifiée en utilisant son ID réseau.

**Paramètres :**
- ${\color{Goldenrod}\normalsize{\textsf{areaId}}}$ : L'ID de la zone d'où l'objet sera retiré.
- ${\color{Goldenrod}\normalsize{\textsf{netId}}}$ : L'ID réseau de l'objet à retirer.
```c#
// Exemple d'utilisation :
RemoveObject(1, 123456);
```