## Déclaration
> ModKit.Helper.Panel  
 
Une bonne pratique consiste à déclarer votre panel au sein d'une fonction.  
Avec ModKit, vous allez utiliser la méthode ${\color{NavyBlue}\normalsize{\textsf{PanelHelper.Create(string title, UIPanel.PanelType type, Player player, System.Action currentPanel)}}}$ pour déclarer votre panel.  
```c#
public void WelcomePanel(Player player)
{
    //déclaration du panel
    Panel panel = PanelHelper.Create("Bienvenue", UIPanel.PanelType.Text, player, () => Premier(player));
}
```

## Corps
Globalement, rien ne change concernant le corp de votre panel hormis l'ajout d'une fonction permettant d'écrire du texte sur plusieurs lignes.
```c#
//utiliser panel.TextLines.Add à chaque fois que vous voulez sauter une ligne.
panel.TextLines.Add(TextFormattingHelper.Bold("Bienvenue sur le serveur !"));
panel.TextLines.Add("Bon jeu à tous.");
```

## Boutons
Divers boutons sont à votre disposition et prêt à l'emploi.
```c#
//Fermer le panel
panel.CloseButton();

//revenir au précédent panel
panel.PreviousButton();

//ATTENTION: Si le précédent panel n'est pas issue de votre plugin, veuillez réaliser votre bouton retour de la manière suivante:
panel.AddButton("Retour", ui =>
{
    otherPlugin.PanelFunction(player);
});
```

D'autres boutons/actions sont également disponible:
```c#
//Passer au panel suivant
panel.NextButton("Suivant", () =>
{
    //votre code perso
    FunctionDuPanelSuivant(player);
});

//Recharger le panel en cours pour l'utilisateur courant
panel.AddButton("Refresh", ui => {
    panel.Refresh();
});

//Recharger le panel en cours pour l'ensemble des utilisateurs actuellement dessus
panel.AddButton("RefreshAll", ui => {
    panel.OnRefreshAll();
});

//Revenir au panel précédent SI votre code retourne TRUE
//Très utile si vous souhaitez ajouter un élément à une liste par exemple
panel.PreviousButtonWithAction("Ajouter", async () =>
{
    return await MyFunction();
});

//Ferme le panel courant SI votre code retourne TRUE
panel.CloseButtonWithAction("Ajouter", async () =>
{
    return await MyFunction();
});
```

## Affichage
Une fois que votre panel est prêt, il ne vous reste plus qu'à l'afficher à votre joueur;
```c#
panel.Display();
```