## ModKit
ModKit est un outil permettant de simplifier la création de plugins sur Nova Life.  
Il s'adresse aux développeurs et permet de gagner en productivité, flexibilité ainsi qu'en maintenabilité.  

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

## 📒 Sommaire

1. **[🧱 AAMenu](#-aamenu)**  
   Guide sur l'utilisation d'AAMenu, y compris l'ajout de compétences et d'interactions.

2. **[🔗 ORM](#-orm)**  
   Introduction, initialisation et manipulation de l'ORM.

3. **[⚡️ EventHelper](#-eventhelper)**  
   Gestion des événements non disponible depuis la classe plugin.

4. **[🚚 JobHelper](#-jobhelper)**  
   Introduction des activités personnalisés.

5. **[🌀 PointHelper](#-pointhelper)**  
   Introduction, simplification à la création et gestion des points dynamique. 

6. **[🎭 SkinHelper](#-skinhelper)**  
   Gestion des vêtements.

7. **[📂 PanelHelper](#-panelhelper)**  
    Création et gestion de panels avec simplication.

8. **[✒️ TextFormattingHelper](#-textformattinghelper)**  
    Outils pour le formatage de texte avec des balises de mise en forme HTML pour Unity.

9. **[💜 DiscordHelper](#-discordhelper)**  
    Interaction avec votre serveur discord grâce aux webhooks.

10. **[🌱 NetworkAreaHelper](#-networkareahelper)**  
    Fonctions de NetworkAreaHelper qui a été rendu privé par NL.

11. **[🧰 CraftHelper](#-crafthelper)**  
    Outils pour gérer des crafts / recettes pour concevoir des objets et des véhicules.

12. **[🚕 VehicleHelper](#-vehiclehelper)**  
    Sauvegarde des modèles de véhicules en base de données et de fixation de prix.

13. **[📡 ProximityHelper](#-proximityhelper)**  
    Outils pour récupérer la proximité des objets.

14. **[⚙️ OverrideHelper](#-OverrideHelper)**  
    Outils pour récupérer la proximité des objets.

15. **[📦 Utilitaires](#-utilitaires)**  
    Outils supplémentaires pour faciliter le développement.