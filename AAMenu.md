## Getting Started
```c#
using _menu = AAMenu.Menu;

public class MyPlugin : ModKit.ModKit
{
     public MyPlugin(IGameAPI api) : base(api)
     {
         PluginInformations = new PluginInformations(AssemblyHelper.GetName(), "1.0.0", "Aarnow");
     }

    public override void OnPluginInit()
    {
        base.OnPluginInit();
        InsertMenu();
    }

    public void InsertMenu()
    {
    }
}
```

## Ajouter des compétences métier
Ajoute une nouvelle ligne d'onglet pour les entreprises dont les activités sont autorisées: ${\color{NavyBlue}\normalsize{\textsf{AddBizTabLine(PluginInformations pluginInformations, List<Activity.Type> activitiesAllowed, CustomActivity customActivity, string name, Action<UIPanel> action)}}}$  
- ${\color{Goldenrod}\normalsize{\textsf{pluginInformations}}}$ : Informations sur le plugin
- ${\color{Goldenrod}\normalsize{\textsf{activitiesAllowed}}}$ : Liste des activités autorisées
- ${\color{Goldenrod}\normalsize{\textsf{name}}}$ : Nom de la ligne de l'onglet
- ${\color{Goldenrod}\normalsize{\textsf{action}}}$ : Action à exécuter lorsque la ligne de l'onglet est sélectionné

```c#
public void InsertMenu()
{
    _menu.AddBizTabLine(PluginInformations, new List<Activity.Type> { Activity.Type.Chef },null, "Nom de la compétence", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
        
    //Pour les plugins intégrant un nouveau métier:
    _menu.AddBizTabLine(PluginInformations, null, _customActivity, "Nom de la compétence", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
}
```

## Ajouter d'une interaction
AddInteractionTabLine(PluginInformations pluginInformations, string name, Action<UIPanel> action)
```c#
public void InsertMenu()
{
    _menu.AddInteractionTabLine(PluginInformations, "Nom de l'interaction", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
}
```

## Ajouter une action pour les admins
```c#
public void InsertMenu()
{
    _menu.AddAdminTabLine(PluginInformations, 5, "Nom de l'action", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
}
```

## Ajouter une action pour les admins
AddAdminTabLine(PluginInformations pluginInformations, int minAdminLevel, string name, Action<UIPanel> action)
```c#
public void InsertMenu()
{
    _menu.AddAdminTabLine(PluginInformations, 5, "Nom de l'action", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
}
```