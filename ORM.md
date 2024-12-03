## Introduction
__Prérequis :__ Veuillez utiliser la référence `Assembly-CSharp-firstpass` qui contient SQLite. Vous la retrouverez au même endroit que l'Assembly-CSharp.

Afin de stocker vos données avec l'ORM dans une base de donnée il va falloir suivre quelques règles du au SQLite et du a l'Orm de ModKit.

## Définir une Table
Premièrement, vous devrez commencer par créer votre classe représentant vos table, voici ce qu'elle doit contenir :

- Votre classe doit hérité de ModEntity. Cela permettra à votre classe d'être managé par l'ORM.
```cs
public class VotreClasse : ModEntity<VotreClasse>
```

- Votre classe doit avoir une propriété `Id` (un identifiant unique) avec l'attribut obligatoire `[PrimaryKey]`. Vous pouvez ajouter l'attribut `[AutoIncrement]` pour que les identifiants soient générés automatiquement.
```cs
[AutoIncrement] [PrimaryKey] public int Id { get; set; }
```

- Votre classe doit contenir toutes les propriétés nécessaires pour votre table. Ils doivent d'être Public et avec un getter et setter accessible.
```cs
public string Nom { get; set; }
public int Chiffre { get; set; }
```

Voici un exemple d'une table à son globale :
```cs
using SQLite;

namespace ModAdmin.Entities
{
    public class VotreClasse : ModKit.ORM.ModEntity<VotreClasse>
    {
        [AutoIncrement][PrimaryKey] public int Id { get; set; }

        public string Nom { get; set; }
        public int Chiffre { get; set; }

        public VotreClasse()
        {
        }
    }
}
```

## Les attributs Optionnel
Les attributs sont des annotations que vous ajoutez à vos champs ou propriétés dans le code. Ils donnent des instructions spécifiques à l'ORM.

- **`[NonSerialized]` ou `[Ignore]`** : Ces attributs indiquent à l'ORM de ne pas inclure un champ dans la base de données. Parfait pour des valeurs temporaires ou calculées.  
- **`[Unique]`** : Garantit que la valeur d’un champ soit unique dans la table. Attention, cela peut empêcher l’ajout ou la modification si une valeur identique existe déjà.  
- **`[NotNull]`** : Empêche qu'un champ ait une valeur nulle.

## Getting started

Depuis votre plugin, si vous souhaitez utilisé l'ORM, il faudra créer vos classes représentant vos tables puis les enregistrer:
Voici les exemples:

```c#
public override void OnPluginInit()
{
    base.OnPluginInit();
    Orm.RegisterTable<TestClassOrm>();
    Orm.RegisterTable<ChildTestClassOrm>();
```
La méthode `RegisterTable<VotreClasse>();` permet elle de créer la représentation de votre classe auprès de la base de données.

## Manipuler la donnée

Voici quelques exemples:

<details><summary>Await ?</summary>
En C#, le mot-clé await est utilisé dans le contexte des méthodes asynchrones pour indiquer au compilateur que l'appel de la méthode doit être traité de manière asynchrone. L'utilisation de await est associée aux tâches (Task) et est généralement utilisée dans le contexte de la programmation asynchrone pour améliorer l'efficacité de l'utilisation des ressources en permettant au thread appelant de continuer son exécution pendant que l'opération asynchrone est en cours.
</details>

```c#
// Renvoie true si la sauvegarde s'est bien faite
VotreClasse instance = new VotreClasse(...);
instance.Nom = "Triple Monstre !";
instance.Chiffre = 20;
var result = await instance.Save();

int idToQuery = 15;
var queriedElement = await VotreClasse.Query(idToQuery);

var allElements = await VotreClasse.QueryAll();

var queriedElements = await VotreClasse.Query(elmt => elmt.Chiffre > 10 && elmt.Nom == "Triple Monstre !");

// Renvoie true si la suppression s'est bien faite
VotreClasse instance = new VotreClasse(...);
var result = await instance.Delete();
```