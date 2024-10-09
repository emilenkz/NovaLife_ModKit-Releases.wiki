## Introduction
NetworkAreaHelper est une classe utilitaire mettant à votre disposition de nombreuses fonctions simplifiant votre interaction avec les terrains et leurs objets.

### Placer un objet dans une zone
Cette fonction permet de placer un objet dans une zone spécifiée avec l'ID de l'objet, la position, la rotation, l'état intérieur et l'ID Steam.

**Paramètres :**
- ${\color{Goldenrod}\normalsize{\textsf{areaId}}}$ : L'ID de la zone où l'objet sera placé.
- ${\color{Goldenrod}\normalsize{\textsf{itemId}}}$ : L'ID de l'objet à placer.
- ${\color{Goldenrod}\normalsize{\textsf{position}}}$ : La position où l'objet sera placé.
- ${\color{Goldenrod}\normalsize{\textsf{rotation}}}$ : La rotation de l'objet.
- ${\color{Goldenrod}\normalsize{\textsf{interior}}}$ : Indique si l'objet est à l'intérieur ou non.
- ${\color{Goldenrod}\normalsize{\textsf{steamId}}}$ : L'ID Steam du joueur plaçant l'objet.

```c#
// Exemple d'utilisation :
PlaceObject(1, 100, new Vector3(0, 0, 0), Quaternion.identity, true, "STEAM_123456");