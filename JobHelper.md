## Introduction
JobHelper est une classe utilitaire permettant d'introduire des activités personnalisés.  
Idéal pour créer un plugin centré sur un métier n'existant pas sur Nova Life.  
Dans la base de données de ModKit, vous y trouverez:  
- une table ${\color{LimeGreen}\normalsize{\textsf{CustomActivity}}}$ (stockage des activités personnalisées)
- une table ${\color{LimeGreen}\normalsize{\textsf{CustomBiz}}}$ (jointure entre la société et l'activité personnalisées)

## Ajouter une activité personnalisées
Pour ajouter votre activité personnalisée, utiliser la méthode ${\color{NavyBlue}\normalsize{\textsf{AddCustomActivity}}}$
```c#
public class JobTailor : ModKit.ModKit
{
    private CustomActivity _customActivity = new CustomActivity();

    public JobTailor(IGameAPI api) : base(api)
    {
        _customActivity.Name = "Tailleur";
    }

    public override void OnPluginInit()
    {
        base.OnPluginInit();
        JobHelper.AddCustomActivity(_customActivity.Name);
    }
}
```

## Associer une société à une activité personnalisées
