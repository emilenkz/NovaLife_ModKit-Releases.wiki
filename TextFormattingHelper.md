> Cette classe fournit des fonctions pour formater du texte avec des balises de mise en forme HTML pour Unity.

### ${{\color{Goldenrod}\Huge{\textsf{Fonctions\}}}}\$
- Color(string text, Colors color) : Permet de coloriser le texte avec une couleur prédéfinie.
- Color(string text, string customColor) : Permet de coloriser le texte avec une couleur personnalisée en format hexadécimal.
- Bold(string text) : Permet de mettre en gras le texte.
- Italic(string text) : Permet de mettre en italique le texte.
- Underline(string text) : Permet de souligner le texte.
- Strikethrough(string text) : Permet de barrer le texte.
- Size(string text, int textSize) : Permet d'ajuster la taille du texte.
- LineHeight(string text, int lineHeight) : Permet d'ajuster la hauteur de ligne du texte.
- Align(string text, Aligns align) : Permet d'aligner le texte à gauche, à droite ou au centre.
- Emoji(Emojis emoji) : Permet d'insérer un emoji dans le texte.
- Pos(string text, int percent) : Permet d'ajuster la position horizontale du texte.
- Indent(string text, int percent) : Permet d'ajuster l'indentation du texte.
- Mark(string text, Colors color, int percent) : Permet de marquer le texte avec une couleur spécifiée et une opacité.
- Mark(string text, string customColor, int percent) : Permet de marquer le texte avec une couleur personnalisée et une opacité.
- NoParse(string text) : Permet d'exempter le texte de l'interprétation par d'autres fonctions de formatage.
- Rotate(string text, int percent) : Permet de faire pivoter le texte d'un pourcentage spécifié.

### ${{\color{purple}\Huge{\textsf{Enum\}}}}\$

Ces énumérations définissent des types spécifiques de valeurs pour être utilisées dans d'autres parties du code. Voici une explication simple de chaque énumération :

#### ${{\color{orange}\Huge{\textsf{Colors\}}}}\$
- Success : Représente la couleur du succès, généralement utilisée pour indiquer une opération réussie.
- Error : Représente la couleur de l'erreur, généralement utilisée pour indiquer une opération échouée.
- Warning : Représente la couleur de l'avertissement, généralement utilisée pour indiquer une situation potentiellement dangereuse ou non souhaitée.
- Info : Représente la couleur de l'information, généralement utilisée pour indiquer des informations importantes ou des messages informatifs.

#### ${{\color{cyan}\Huge{\textsf{Aligns\}}}}\$
- Left : Aligne le texte à gauche.
- Right : Aligne le texte à droite.
- Center : Centre le texte horizontalement.

#### ${{\color{yellow}\Huge{\textsf{Emoji\}}}}\$
Ces énumérations représentent différents emojis :

- SmilingFaceWithSmilingEyes : Visage souriant avec des yeux souriants.
- FaceSavoringFood : Visage appréciant la nourriture.
- SmilingFaceWithHeartEyes : Visage souriant avec des yeux en forme de cœur.
- SmilingFaceWithSunglasses : Visage souriant avec des lunettes de soleil.
- GrinningFace : Visage grimaçant.
- GrinningFaceWithSmilingEyes : Visage grimaçant avec des yeux souriants.
- FaceWithTearsOfJoy : Visage avec des larmes de joie.
- GrinningFaceWithBigEyes : Visage grimaçant avec de grands yeux.
- GrinningFaceWithSweat : Visage grimaçant avec de la sueur.
- TiredFace : Visage fatigué.
- WinkingFaceWithTongue : Visage clin d'œil avec la langue.
- FaceBlowingAKiss : Visage envoyant un baiser.
- BowedFaceWithTearsOfJoy : Visage incliné avec des larmes de joie.
- SlightlySmilingFace : Visage légèrement souriant.
- FrowningFace : Visage fronçant les sourcils.