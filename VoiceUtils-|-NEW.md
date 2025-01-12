# VoiceUtils
Quelques fonctions permettant de manipuler ou/et d'interagir avec les voix des joueurs.

**Un exemple d'utilisation est disponible dans ce plugin de radio talkie walkie open source :**  
[NL_Radio sur GitHub](https://github.com/emilenkz/NL_Radio)

---

## Connecter la voix d'un joueur à un autre
La méthode ${\color{NavyBlue}\normalsize{\textsf{ConnectPlayerVoice(Player listener, Player speaker)}}}$ permet de connecter la voix du joueur "speaker" pour qu'elle soit entendue par le joueur "listener".

```c#
VoiceUtils.ConnectPlayerVoice(listener, speaker);
```

## Déconnecter la voix d'un joueur connecté
La méthode ${\color{NavyBlue}\normalsize{\textsf{DisconnectPlayerVoice(Player listener, Player speaker)}}}$ permet de déconnecter la voix du joueur "speaker" pour qu'elle ne soit plus entendue par le joueur "listener".

```c#
VoiceUtils.DisconnectPlayerVoice(listener, speaker);
```

## Déconnecter toutes les voix d'un joueur
La méthode ${\color{NavyBlue}\normalsize{\textsf{DisconnectAllPlayerVoices(Player player)}}}$ permet de déconnecter toutes les voix d'un joueur, y compris toute connexion existante avec d'autres joueurs.

**Attention** : Cette méthode déconnecte également toute connexion au téléphone, si présente.

```c#
VoiceUtils.DisconnectAllPlayerVoices(player);
```
