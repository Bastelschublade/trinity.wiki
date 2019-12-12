Das alte Item system (json) wurd durch eine Datenbank Scene ersetzt, um einfacher Itemdaten ändern und ergänzen zu können. Da Items auf unterschiedliche Weise im Spiel verwendet werden (inventar, text, tooltip, händler, in kisten, als physischer gegenstand...), sollten die Metadaten zu jedem Item zentral gesammelt und für jede Komponente (World, Safe, Inventar, Character, Combat) des Spiels zugängig sein: `Global.ItemDB`

## Item Eigenschaften
Die Datenbank enthält Nodes vom Typ `Item` welcher eine Reihe Eigenschaften bereitstellt, die für jedes Item gesetzt werden 'müssen':

* `item_name` Itemname, der für die Anzeige im Spiel verwendet wird (Tooltips, Quests usw..)
* `item_alias` Itemname (Englisch, Einzigartig!, zusammengeschriebenundklein) der zur identifikation (anstelle einer id) des objekts und zum abfragen dessen eigenschaften verwendet wird. (nicht ingame sichtbar)
* `item_price`
* `item_body` Verweis auf die physische Komponente des Items (scene), wird zum generieren des items in der Welt (drop/spawn/equip) benötigt.
* `item_icon` Verweis auf ein Bild, das zB im Inventar angezeigt wird. 256x256 transparenter hintergrund.
* `item_sellable`  Yes/No
* `item_stackable` bisher werden nur items die man stacken kann vom inventar benutzt

## Item Types
Dem Item in der ItemDB können "Typen" als Unterpunkte hinzugefügt werden. Dies sind Klassen, die weitere Eigenschaften und Funktionalitäten bereitstellen. Beispielsweise ergänzt der Typ "Seed" das item um die möglichkeit es auf dem Feld anfplanzen zu können, benötigt dafür aber zustätzliche Informationen zB `seed_grow_time` und `seed_crop` als Verweise auf die Pflanze, die daraus entstehen soll.
Einem Item können mehrere Typen untergeordnet werden, zB ist ein Kürbis sowohl `Food` als auch `Seed`. Die typen müssen nur zum Item hinzugefügt werden, die Implementierung ins Spiel (Buttons, Funktionen etc.) erfolgt automatisch.

Bisherige Typen:
* `Seed`
* `Food`
* `Equip`
* `Weapon`  ergänzt automatisch Equip (Vererbung)
* `Quest` noch nicht implementiert

## Itemliste:

## Items Erstellen:
Die wesentlichen Schritte zur Erstellung eines nicht animierten Items werden im folgenden kurz Anhand eines Beispiels gezeigt. GGf. können Schritte übersprungen werden, wenn zB schon ein Modell vorliegt, oder sich das Item aus anderen bereits vorhandenen Assets zusammensetzt (zB Blumenstrauß oder Obstkiste):

### 1. Modellieren des Körpers
![create simple object in blender](docs/tutorial/gif_create_dice.gif)
### 2. Nach Godot importieren
### 3. Erstellen des Icons
### 4. In die Datenbank eintragen
### 5. Optional: Typ spezifische ergänzungen