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