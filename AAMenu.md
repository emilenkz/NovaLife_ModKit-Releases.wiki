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