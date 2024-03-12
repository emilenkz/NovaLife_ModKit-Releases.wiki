```
using _menu = AAMenu.Menu;

public override void OnPluginInit()
{
    base.OnPluginInit();
    InsertModMenu();
}

 public void InsertModMenu()
 {
     _menu.AddBizTabLine(PluginInformations, new List<Activity.Type> { Activity.Type.Chef }, null, "Nom de la compétence", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);
         Premier(player);
     });

     _menu.AddBizTabLine(PluginInformations, new List<Activity.Type> { Activity.Type.DIR, Activity.Type.Mecanic }, null, "Poser une panneau", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);

         Premier(player);
     });

     _menu.AddBizTabLine(PluginInformations, new List<Activity.Type> { Activity.Type.LawEnforcement }, null, "Menotter", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);

         Premier(player);
     });

     //rajouter une interaction
     _menu.AddInteractionTabLine(PluginInformations, "Premier", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);

         Premier(player);
     });

     //rajouter une commande admin
     _menu.AddAdminTabLine(PluginInformations, 10, "Ban", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);

         if (player.IsAdmin)
         {
             Logger.LogVerbose("Conditon IsAdmin", "Le joueur est un admin");
         }
         Premier(player);
     });
     _menu.AddAdminTabLine(PluginInformations, 5, "kick", (ui) =>
     {
         Player player = PanelHelper.ReturnPlayerFromPanel(ui);

         if (player.IsAdmin)
         {
             Logger.LogVerbose("Conditon IsAdmin", "Le joueur est un admin");
         }
         Premier(player);
     });
 }
```