diese anleitung ist veraltet, die item datenbank existiert jetzt als node in godot.
[Neue Anleitung](https://github.com/lukruh/trinity/wiki/Items#items-erstellen)

## ItemDB
Alle items werden zur zeit mit samt ihren eigenschaften in einer Datenbank (`assets/items/itemdb.json`) gehalten, dies ist allerdings noch keine endgültige Lösung. Für das Inventar oder Dialoge etc. ist nur die ID des items interessant und wird übergeben, das eigentliche Objekt wie es sich im Spiel, equippt, im Inventar oder Tooltip gibt wird dann anhand der Daten vom jeweiligen script generiert. Zb. wird vom script `inventar.gd`

## Model
Struktur und namen der Nodes müssen gleich sein, da diese von scripten angesteuert werden um zB animationen zu triggern, collision deaktivieren wenn equiped etc.. 
Das eig. model ist die 3D Verkörperung der items und in einem `RigidBody` namens body.

## Icon
Bild vom geränderten objekt mit transparentem Hintergrund 256x256 px als `icon.png` mit in den Ordner.


## Stats
nur für gear und weapon
Stats Objekt ins RootNode