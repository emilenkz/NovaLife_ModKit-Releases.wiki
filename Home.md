## Introduction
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

## Sommaire
- [ORM](https://github.com/Aarnow/NovaLife_ModKit/wiki/ORM)
- [JobHelper](https://github.com/Aarnow/NovaLife_ModKit/wiki/JobHelper)
- [PointHelper](https://github.com/Aarnow/NovaLife_ModKit/wiki/PointHelper)
- [SkinHelper](https://github.com/Aarnow/NovaLife_ModKit/wiki/SkinHelper)
- [PanelHelper](https://github.com/Aarnow/NovaLife_ModKit/wiki/PanelHelper)
- [TextFormattingHelper](https://github.com/Aarnow/NovaLife_ModKit/wiki/TextFormattingHelper)
- [Utils](https://github.com/Aarnow/NovaLife_ModKit/wiki/Utils)