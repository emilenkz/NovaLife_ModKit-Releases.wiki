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
```c#
public void InsertMenu()
{
    //Ajouter une compétence de métier
    _menu.AddBizTabLine(PluginInformations, new List<Activity.Type> { Activity.Type.Chef },null, "Faire du poulet", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
        
    //Ajouter une compétence à un métier personnalisé
    _menu.AddBizTabLine(PluginInformations, null, _customActivity, "Installer atelier", (ui) =>
    {
        Player player = PanelHelper.ReturnPlayerFromPanel(ui);
        //votre code
    });
}
```