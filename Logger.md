## Introduction
Logger est une classe utilitaire permettant de mettre en forme vos messages en console.  
Il vient remplacer les populaires Console.WriteLine ou encore Debug.Log  

## Messages
Voici les différents types de messages

${\color{Goldenrod}\normalsize{\textsf{Erreur}}}$
```c#
Logger.LogError($"sourceName", "message");
```

${\color{Goldenrod}\normalsize{\textsf{Succès}}}$
```c#
Logger.LogSuccess($"sourceName", "message");
```

${\color{Goldenrod}\normalsize{\textsf{Avertissement}}}$
```c#
Logger.LogWarning($"sourceName", "message");
```

${\color{Goldenrod}\normalsize{\textsf{Détails}}}$
```c#
Logger.LogVerbose($"sourceName", "message");
```