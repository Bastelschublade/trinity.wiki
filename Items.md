Vorerst werden die Items von 1 an durchnummeriert. (0 ist ein leeres dummy item).
Ein Item verfügt über eine ID `item_id` einen Namen `item_name` eine Kurzbeschreibung `item_desc` und ein Gewicht `item_weight` (kann 0 sein). Ob man das Item verkaufen kann (`item_sellable`) und wenn ja der Preis `item_value`. Der Verkaufspreis wird ausgehandelt (handel skill + ruf + random) und basiert auf dem wert des items. Außerdem ein 256x256 png icon `item_icon` (3d render transparenter hintergrund). 

Items können subklassen haben, die weitere Eigenschaften mitbringen. zB `Food` mit der menge der rationen die sie beim zubereiten bringen.

Wenn genügend Items inplementiert sind und sich eine abschätzbare menge und struktur herauskristalisiert, werden die Id's neu verteilt und vlt. ein spritesheet für die icons erstellt.

## itemliste

* `1` Kürbis
* `2` Kürbislaterne

# Neue Item Struktur
Items werden als scenen gespeichert, der root node ist dabei vom typ item (extends node) und enthält informationen, die erforderlich sind. Die typen werden abgeschafft und durch child notes der entsprechenden typen realisiert, da ansonsten mehrfach vereerbungen zu probleme führen können. zB wenn man eine leere flashe sowohl als waffe aber auch als tool oder für eine quest verwenden will. Oder eine Karotte sowohl ein seed als auch essen ist.
Die IDs werden durch einzigartige aber kompakte englishe namen ersetzt, dem `alias`.