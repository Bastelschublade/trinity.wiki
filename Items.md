Vorerst werden die Items von 1 an durchnummeriert. (0 ist ein leeres dummy item).
Ein Item verfügt über eine ID `item_id` einen Namen `item_name` eine Kurzbeschreibung `item_desc` und ein Gewicht `item_weight` (kann 0 sein). Ob man das Item verkaufen kann (`item_sellable`) und wenn ja der Preis `item_value`. Der Verkaufspreis wird ausgehandelt (handel skill + ruf + random) und basiert auf dem wert des items. Außerdem ein 256x256 png icon `item_icon` (3d render transparenter hintergrund). 

Items können subklassen haben, die weitere Eigenschaften mitbringen. zB `Food` mit der menge der rationen die sie beim zubereiten bringen.

Wenn genügend Items inplementiert sind und sich eine abschätzbare menge und struktur herauskristalisiert, werden die Id's neu verteilt und vlt. ein spritesheet für die icons erstellt.

## itemliste

* `1` Kürbis
* `2` Kürbislaterne