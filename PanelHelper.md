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

## Corp du panel
Globalement, rien ne change concernant le corp de votre panel hormis l'ajout d'une fonction permettant d'écrire du texte sur plusieurs lignes.
```c#
//utiliser panel.TextLines.Add à chaque fois que vous voulez sauter une ligne.
panel.TextLines.Add(TextFormattingHelper.Bold("Bienvenue sur le serveur !"));
panel.TextLines.Add("Bon jeu à tous.");
```
## Boutons