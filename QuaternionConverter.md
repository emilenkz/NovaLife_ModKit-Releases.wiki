## QuaternionConverter
Un convertisseur de Quaternion simplifiant la lecture et l'écriture d'une ${\color{Goldenrod}\normalsize{\textsf{rotation}}}$ en base de données avec les fonctions ${\color{NavyBlue}\normalsize{\textsf{WriteJson}}}$ et ${\color{NavyBlue}\normalsize{\textsf{ReadJson}}}$.

```c#
 public string StringRotation { get; set; }
[Ignore] public Quaternion Rotation{ get; set; }

StringRotation = QuaternionConverter.WriteJson(Rotation);
Rotation = QuaternionConverter.ReadJson(StringRotation);
```