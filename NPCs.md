Folgende Dinge gehören zu einem NPC und machen diesen aus, bzw. unterscheiden ihn von anderen... Dazu kann der Beispiel NPC Dummy (`assets/creatures/npcs/dummy.tscn`) geöffnet und unter dem Namen des neuen NPCs im gleichen Verzeichnis gespeichert werden.

## Objekteigenschaften
Dies sind Variablen die von den Scripten verwendet werden, und direkten einfluss auf die Spiellogik haben (können). Dazu gehören zB `name`, `id`, `angreifbar` und pfade zu weiteren Dateien (skin, dialog) etc.. All diese Eigenschaften, können direkt in Godot per Klick auf den NPC im inspector (rechte Seite) angepasst werden.


## Skin
Es gibt einen Ordner mit Skins (`assets/creatures/character/skins`) aus dem im inspector (Objekteigenschaften) eine `.png` datei ausgewählt werden kann. Falls ein Skin angepasst oder neu erstellt werden soll, einfach eine neue png, mit den gleichen abmessungen in diesen Ordner.


## Dialog
Der Dialog, beinhaltet nicht nur, was der NPC sagt, sondern auch unter welchen Umständen. Zudem beinhaltet er alle Antwortmöglichkeiten und daran geknüpfte Bedingungen und Aktionen. Um selbst einen fertigen Dialog zu erstellen, sollte man sich mit json auskennen oder sich zumindest durch diesen Artikel quälen. Andernfalls, kann auch einfach ein Issue mit dem text bzw. beschreibung der Aktionen des NPCs, dann verpacke ich das, sobald ich Zeit habe. Bitte nur, Dinge die prinzipiell bereits möglich sind. Soll der NPC etwas können, was npcs bisher nicht können, dafür bitte ein seperates issue erstellen.

## Kampf
Wenn der NPC kämpfen können soll (unabhängig von der variable `angreifbar`). Muss ihm in Godot ein Enemy Node zugewiesen werden.


# Liste

## Einfaches Volk
* Gustav
* Garan
* Jörn

## Kolonialisten
Europäisch geprägte Namen...
* [Nord Erney](https://github.com/lukruh/trinity/wiki/Nord-Erney)
* [Guidi Lancone](https://github.com/lukruh/trinity/wiki/Guidi-Lancone)
* [Holgo Lancone](https://github.com/lukruh/trinity/wiki/Holgo-Lancone)
* [Andrea Lancone](https://github.com/lukruh/trinity/wiki/Andrea-Lancone)
* [Hernan Osteone](https://github.com/lukruh/trinity/wiki/Hernan-Osteone)
* [Mario Calabrese](https://github.com/lukruh/trinity/wiki/Mario-Calabrese)
* [Olav van Olenboorg](https://github.com/lukruh/trinity/wiki/Olav-van-Olenboorg)
* [Jasper Spökenkieker](https://github.com/lukruh/trinity/wiki/Jasper-Spökenkieker)
* [Sir Geldor Fuxfell](https://github.com/lukruh/trinity/wiki/Sir-Geldor-Fuxfell)
* [Lessandero Cassandra](https://github.com/lukruh/trinity/wiki/Lessandero-Cassandra)
* [Hilmmer Greifling](https://github.com/lukruh/trinity/wiki/Hilmer-Greifling)
* [Baltram Liegerfeld](https://github.com/lukruh/trinity/wiki/Baltram-Liegerfeld)

## Piraten
Die Piraten haben sehr unterschiedliche Namen aus vielen Ecken der Erde.

* [Alonzo Sturmrufer](https://github.com/lukruh/trinity/wiki/Alonzo-Sturmrufer)
* [Rixo Ling](https://github.com/lukruh/trinity/wiki/Rixo-Ling)
* [Kareem Hari](https://github.com/lukruh/trinity/wiki/Kareem-Hari)
* [Der schwarze Phillip](https://github.com/lukruh/trinity/wiki/Der-schwarze-Phillip)
* [Nuno Pereira](https://github.com/lukruh/trinity/wiki/Nuno-Pereira)
* [Die goldene Yasmina](https://github.com/lukruh/trinity/wiki/Die-goldene-Yasmina)
* [Walthaar von Ittel](https://github.com/lukruh/trinity/wiki/Walthaar-von-Ittel)
* [Klabautermann Eno](https://github.com/lukruh/trinity/wiki/Klabautermann-Eno)

## Eingeborene

Männliche Namen:
* Sh'tir
* Samjo
* Laso
* Ilek
* P'tak
* Uvklaman
* K'stir
* Wambo
* [Kalimba](https://github.com/lukruh/trinity/wiki/Kalimba)
* Takate
* Rumari
* Usuthu
* Kintau
* Monebu
* Shasiwatu

Weibliche Namen:
* Ji'kia
* Loa
* Mulga