## ModKit
ModKit est un outil permettant de simplifier la création de plugins sur Nova Life.  
Il s'adresse aux développeurs et permet de gagner en productivité, flexibilité ainsi qu'en maintenabilité.  
- Les développeurs externes à MOD souhaitant utiliser ModKit devront nous contacter par ticket.
- Les serveurs souhaitant installer des plugins développés sous ModKit devront également formuler une demande via un ticket pour obtenir une licence d'exploitation.

## Installation
[Retrouvez ModKit.dll ainsi que le module externe AAMenu.dll](https://github.com/Aarnow/NovaLife_ModKit-Releases/releases/latest)

## Getting Started
Si ModKit s'installe comme n'importe quel plugin, il ne s'utilise pas de la même manière.  
En travaillant avec ModKit, vos plugins devront directement hériter de celui-ci !  
Commencer par ajouter une référence vers ModKit et suivez l'exemple:
```c#
using ModKit.Helper;
using ModKit.Internal;
using ModKit.Interfaces;

public class MyPlugin: ModKit.ModKit
{
    public MyPlugin(IGameAPI api) : base(api)
    {
        PluginInformations = new PluginInformations(AssemblyHelper.GetName(), "1.0.0", "Aarnow");
    }

    public override void OnPluginInit()
    {
        base.OnPluginInit();
        Logger.LogSuccess($"{PluginInformations.SourceName} v{PluginInformations.Version}", "initialisé");
    }
}
```