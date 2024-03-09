## Vector3Converter
Un convertisseur de Vector3 simplifiant la lecture et l'écriture d'une ${\color{Goldenrod}\normalsize{\textsf{position}}}$ en base de données avec les fonctions ${\color{NavyBlue}\normalsize{\textsf{WriteJson}}}$ et ${\color{NavyBlue}\normalsize{\textsf{ReadJson}}}$.  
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
La fonction retournera une valeur de type ${\color{NavyBlue}\normalsize{\textsf{KeyCode}}}$ approprié ou une valeur booléenne ${\color{Redbrick}\normalsize{\textsf{false}}}$ dans le cas où la touche n'à pas pu être convertit.