## Déclaration
> ModKit.Helper.Panel  
 
Une bonne pratique consiste à déclarer votre panel au sein d'une fonction.  
Avec ModKit, vous allez utiliser la méthode ${\color{NavyBlue}\normalsize{\textsf{PanelHelper.Create(string title, UIPanel.PanelType type, Player player, System.Action currentPanel)}}}$ pour déclarer votre panel.  
```c#
public void WelcomePanel(Player player)
{
    //déclaration du panel
    //Veillez à ce que vos panels aient des titres différents
    //pour que PanelHelper puisse exécuter correctement la fonction Previous
    Panel panel = PanelHelper.Create("Bienvenue", UIPanel.PanelType.Text, player, () => WelcomePanel(player));
}
```
