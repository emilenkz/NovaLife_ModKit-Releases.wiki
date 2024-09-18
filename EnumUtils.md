## EnumUtils
Permet d'interagir plus facilement avec les enums ${\color{LimeGreen}\normalsize{\textsf{List}}}$.

## Ajouter un texte personnalisé associé à une valeur d'un enum
Permet d'ajouter un attribut utilisé pour associer un texte compréhensible et plus explicite lorsqu'une valeur de l'énumération est appelée.

```c#
//déclarer les valeurs d'un enum en spécifiant le texte que vous souhaitez afficher à son appel 
public enum MaListe
{
    [EnumDisplayName("Mon super choix dans ma liste")]
    MonChoix
}

//afficher le texte personnalisé
MaListe.MonChoix.GetDisplayName()
```