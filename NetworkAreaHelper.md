## Introduction
NetworkAreaHelper est une classe utilitaire mettant à votre disposition de nombreuses fonctions simplifiant votre interaction avec les terrains et leurs objets.

## Ajouter une activité personnalisées
Utiliser la méthode ${\color{NavyBlue}\normalsize{\textsf{AddCustomActivity}}}$  
Nous vous recommandons d'avoir une propriété de type ${\color{LimeGreen}\normalsize{\textsf{CustomActivity}}}$ et de réutiliser cette propriété dès que vous avez besoin de récupérer le nom de votre activité.
```c#
public class MyPlugin: ModKit.ModKit
{
    private CustomActivity _customActivity = new CustomActivity();

    public MyPlugin(IGameAPI api) : base(api)
    {
        _customActivity.Name = "Nom de votre activité";
    }

    public override void OnPluginInit()
    {
        base.OnPluginInit();
        JobHelper.AddCustomActivity(_customActivity.Name);
    }
}
```