## Créer un panel
> ModKit.Helper.Panel  
 
Une bonne pratique consiste à créer votre panel au sein d'une fonction.  
Avec ModKit, vous allez utiliser la méthode ${\color{NavyBlue}\normalsize{\textsf{PanelHelper.Create(string title, UIPanel.PanelType type, Player player, System.Action currentPanel)}}}$ pour déclarer votre panel.  
```c#
public void WelcomePanel(Player player)
{
    //déclaration du panel
    Panel panel = PanelHelper.Create("Bienvenue", UIPanel.PanelType.Text, player, () => Premier(player));
}
```


## Ecrire sur plusieurs lignes

## Boutons