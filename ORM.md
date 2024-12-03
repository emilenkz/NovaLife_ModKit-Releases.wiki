## Introduction
Afin de stocker vos données avec l'ORM dans une base de donnée il va falloir suivre quelque règle, du au SQLite et du a l'Orm de ModKit.

- Votre classe doit hérité de ModEntity. Cela permettra à votre classe d'être managé par l'ORM.
ex: `public class VotreClasse: ModEntity<VotreClasse>`

- Votre classe doit avoir un Id (Un identifiant Unique). Cette propriétés se doit d'avoir un attribut **obligatoire** [PrimaryKey]. Aussi un attribut [AutoIncrement] qui n'est pas obligatoire, mais si vous voulez pas compter les ID vous mêmes c'est mieux !
ex : `[AutoIncrement] [PrimaryKey] public int Id { get; set; }`

- Tous les champs se doivent d'être Public et avec un getter et setter accessible. A l'image de Id.

Voici un exemple d'une table :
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
- `[NonSerialized]` ou `[Ignore]`, permet à l'ORM de ne pas prendre en compte un champ, par exemple si c'est une valeur qui n'a pas pour but d'être stocké ou une valeur calculé.
- `[Unique]` permet d'assurer que cette valeur soit Unique dans la table (Attention a son utilisation cela peut bloqué complètement un ajout ou un update dans votre table)
- `[NotNull]` permet de refuser les valeurs null pour un champ.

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