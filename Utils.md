## Vector3Converter
Un convertisseur de Vector3 simplifiant la lecture et l'écriture de "position" en base de données avec les fonctions "WriteJson" et "ReadJson".
Par exemple, les points qui sont généré avec PointHelper ont une propriété "VPosition" utilisant cette classe utilitaire:

```c#
 public string Position { get; set; }
 [Ignore]public Vector3 VPosition
 {
     get => Vector3Converter.ReadJson(Position);
     set => Position = Vector3Converter.WriteJson(value);
 }
```

## KeyCodeConverter
Cette classe utilitaire fournit la fonction ${\color{NavyBlue}\normalsize{\textsf{TryGetKeyCode}}}$ permettant de traiter des entrées utilisateur où les touches sont représentées par des caractères spéciaux ou des chiffres.
La fonction retournera le KeyCode approprié ou la valeur booléen false dans le cas où la touche n'à pas pu être convertit.