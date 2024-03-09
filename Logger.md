## Introduction
Logger est une classe utilitaire permettant de mettre en forme vos messages en console.  
Il vient remplacer les populaires Console.WriteLine ou encore Debug.Log  

## Messages
Voici les différents types de messages

${\color{Goldenrod}\normalsize{\textsf{Erreur}}}$
```c#
Logger.LogError($"{PluginInformations.SourceName} v{PluginInformations.Version}", "initialisé");
```