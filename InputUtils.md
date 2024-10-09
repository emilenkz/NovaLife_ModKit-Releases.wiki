## Introduction
Quelques fonctions permettant de contrôler plus rapidement les entrés des utilisateurs.

### Vérifier si une URL est valide
Cette fonction permet de vérifier si une URL est valide et bien formatée en tant qu'URL absolue (HTTP ou HTTPS).

**Paramètres :**
- ${\color{Goldenrod}\normalsize{\textsf{url}}}$ : L'URL à vérifier.

**Retour :**
- ${\color{Goldenrod}\normalsize{\textsf{bool}}}$ : Retourne `true` si l'URL est valide, sinon `false`.

```c#
// Exemple d'utilisation :
bool isValid = UrlUtils.IsValidUrl("https://example.com");