## Introduction
Sur Nova Life, ce que nous appelons "les points" sont les cercles bleus avec lesquels les joueurs peuvent interagir dès que leur personnage entre en collision avec ceux-ci.  
PointHelper simplifie la création, la gestion et l'enregistrement de point dynamique en base de données.  

Avant de poursuivre, il est important de comprendre la logique sur laquelle je me suis basé pour concevoir PointHelper.  
Nous avons des types de points (votre classe), des modèles (vos instances) puis les points eux-mêmes (les instances de ${\color{LimeGreen}\normalsize{\textsf{NPoints}}}$).   

Si nous voulons créer un point qui permet d'ouvrir un panel affichant un texte (nommons cette classe ${\color{LimeGreen}\normalsize{\textsf{TextPoint}}}$ pour l'exemple)  
Nous pourrons avoir des points exécutant le même code mais avec des valeurs différentes, ce seront les modèles de ${\color{LimeGreen}\normalsize{\textsf{TextPoint}}}$.  

## Classe de base
Vous pouvez copier/coller ce code pour chaque type de point que vous souhaitez réaliser.  
Le code peut sembler massif mais ne prenez pas peur, il est relativement simple et assure une bonne structure.

```c#
using Life.Network;
using Life.UI;
using SQLite;
using System.Threading.Tasks;
using ModKit.Helper;
using ModKit.Helper.PointHelper;
using mk = ModKit.Helper.TextFormattingHelper;
using System.Collections.Generic;


namespace MyPlugin
{
    public class MyPointPattern : ModKit.ORM.ModEntity<MyPointPattern>, PatternData
    {
        [AutoIncrement][PrimaryKey] public int Id { get; set; }
        public string PatternName { get; set; }
        public string Name { get; set; }
        public string Content { get; set; } // <-- notre propriété personnalisée
        [Ignore] public ModKit.ModKit Context { get; set; }

        public MyPointPattern() { }
        public MyPointPattern(bool isCreated)
        {
            PatternName = GetType().Name;
        }

        /// <summary>
        /// Applies the properties retrieved from the database during the generation of a point in the game using this model.
        /// </summary>
        /// <param name="patternId">The identifier of the pattern in the database.</param>
        public async Task SetProperties(int patternId)
        {
            var result = await Query(patternId);

            Id = patternId;
            PatternName = GetType().Name;
            Name = result.Name;
        }

        /// <summary>
        /// Contains the action to perform when a player interacts with the point.
        /// </summary>
        /// <param name="player">The player interacting with the point.</param>
        public void OnPlayerTrigger(Player player)
        {
            //Votre code lorsque le joueur entre en collision avec votre point.
        }

        /// <summary>
        /// Triggers the function to begin creating a new model.
        /// </summary>
        /// <param name="player">The player initiating the creation of the new model.</param>
        public void SetPatternData(Player player)
        {
            //Il s'agit du point de départ lorsque vous voulez définir un nouveau modèle avec AAMenu
        }

        /// <summary>
        /// Retrieves all patterns before redirecting to a panel allowing the user various actions (CRUD).
        /// </summary>
        /// <param name="player">The player initiating the retrieval of pattern data.</param>
        /// <param name="configuring">A flag indicating if the user is configuring.</param>
        public async Task GetPatternDatas(Player player, bool configuring)
        {
            //ne pas modifier cette fonction
            //Il s'agit du point de départ permettant à AAMenu de récupérer vos modèles afin de sélectionner l'un d'entre eux
            var patterns = await QueryAll();
            SelectPattern(player, patterns, configuring);
        }

        /// <summary>
        /// Creates a new instance of this pattern to save it in the database.
        /// </summary>
        public async Task<MyPointPattern> SavePattern()
        {
            MyPointPattern pattern = new MyPointPattern(false);

            pattern.Name = Name;
            // Add your custom properties here

            await pattern.Save();
            return pattern;
        }

        /// <summary>
        /// Base panel allowing the user to choose between creating a pattern from scratch
        /// or generating a point from an existing pattern.
        /// </summary>
        /// <param name="player">The player initiating the creation or generation.</param>
        public void CreateOrGenerate(Player player)
        {
            Panel panel = Context.PanelHelper.Create($"Créer ou générer un {PatternName}", UIPanel.PanelType.Text, player, () => CreateOrGenerate(player));

            panel.TextLines.Add(mk.Pos($"{mk.Align($"{mk.Color("Générer", mk.Colors.Info)} utiliser un modèle existant. Les données sont partagés entre les points utilisant un même modèle.", mk.Aligns.Left)}", 5));
            panel.TextLines.Add("");
            panel.TextLines.Add($"{mk.Align($"{mk.Color("Créer:", mk.Colors.Info)} définir un nouveau modèle de A à Z.", mk.Aligns.Left)}");

            panel.NextButton("Créer", () =>
            {
                SetPatternData(player);
            });
            panel.NextButton("Générer", async () =>
            {
                await GetPatternDatas(player, false);
            });
            panel.PreviousButton();
            panel.CloseButton();

            panel.Display();
        }

        /// <summary>
        /// Displays a panel allowing the player to select a pattern from a list of patterns.
        /// </summary>
        /// <param name="player">The player selecting the pattern.</param>
        /// <param name="patterns">The list of patterns to choose from.</param>
        /// <param name="configuring">A flag indicating if the player is configuring.</param>
        public void SelectPattern(Player player, List<MyPointPattern> patterns, bool configuring)
        {
            Panel panel = Context.PanelHelper.Create("Choisir un modèle", UIPanel.PanelType.Tab, player, async () => await GetPatternDatas(player, configuring));

            foreach (var pattern in patterns)
            {
                panel.AddTabLine($"{pattern.Name}", _ => { });
            }
            if (patterns.Count == 0) panel.AddTabLine($"Vous n'avez aucun modèle de {PatternName}", _ => { });

            if (!configuring && patterns.Count != 0)
            {
                panel.CloseButtonWithAction("Confirmer", async () =>
                {
                    if (await Context.PointHelper.CreateNPoint(player, patterns[panel.selectedTab])) return true;
                    else return false;
                });
            }
            else
            {
                panel.NextButton("Modifier", () => {
                    EditPattern(player, patterns[panel.selectedTab].Id);
                });
                panel.NextButton("Supprimer", () => {
                    ConfirmDeletePattern(player, patterns[panel.selectedTab]);
                });
            }

            panel.PreviousButton();
            panel.CloseButton();

            panel.Display();
        }

        /// <summary>
        /// Displays all properties of the pattern specified as parameter.
        /// The user can select one of the properties to make modifications.
        /// </summary>
        /// <param name="player">The player requesting to edit the pattern.</param>
        /// <param name="patternId">The ID of the pattern to be edited.</param>
        public async void EditPattern(Player player, int patternId)
        {
            MyPointPattern pattern = new MyPointPattern(false);
            pattern.Context = Context;
            await pattern.SetProperties(patternId);

            Panel panel = Context.PanelHelper.Create($"Modifier un {pattern.PatternName}", UIPanel.PanelType.Tab, player, () => EditPattern(player, patternId));

            panel.AddTabLine($"{mk.Color("Nom:", mk.Colors.Info)} {pattern.Name}", _ => {
                // Add your 
            });
            // Add your custom properties

            panel.NextButton("Sélectionner", () => panel.SelectTab());
            panel.PreviousButton();
            panel.CloseButton();

            panel.Display();
        }

        /// <summary>
        /// Confirms the deletion of the specified pattern.
        /// </summary>
        /// <param name="player">The player confirming the deletion.</param>
        /// <param name="patternData">The pattern data to be deleted.</param>
        public async void ConfirmDeletePattern(Player player, PatternData patternData)
        {
            MyPointPattern pattern = await Query(patternData.Id);

            Panel panel = Context.PanelHelper.Create($"Supprimer un modèle de {pattern.PatternName}", UIPanel.PanelType.Text, player, () => ConfirmDeletePattern(player, patternData));

            panel.TextLines.Add($"Cette suppression entrainera également celle des points.");
            panel.TextLines.Add($"Êtes-vous sûr de vouloir supprimer le modèle \"{pattern.Name}\" ?");

            panel.PreviousButtonWithAction("Confirmer", async () =>
            {
                if (await Context.PointHelper.DeleteNPointsByPattern(player, pattern))
                {
                    if (await pattern.Delete())
                    {
                        return true;
                    }
                    else
                    {
                        player.Notify("Erreur", $"Nous n'avons pas pu supprimer le modèle \"{Name}\"", Life.NotificationManager.Type.Error, 6);
                        return false;
                    }
                }
                else
                {
                    player.Notify("Erreur", "Certains points n'ont pas pu être supprimés.", Life.NotificationManager.Type.Error, 6);
                    return false;
                }
            });
            panel.PreviousButton();
            panel.CloseButton();

            panel.Display();
        }
    }
}
```

## Référencer votre modèle de point
Pour que votre modèle de point soit fonctionnel, vous devez ajouter sa table en base de données et en informer ModKit de la manière suivante:

```c#
public override void OnPluginInit()
{
    base.OnPluginInit();

    //ajouter la table qui va référencer les différents variants de votre modèle de point
    Orm.RegisterTable<NewPointPattern>();

    //ajouter le modèle à la liste de ModKit
    PointHelper.AddPattern("NewPointPattern", new NewPointPattern(false));
}
```