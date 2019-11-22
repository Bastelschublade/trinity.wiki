## Software

### Godot
v3.1.1.stable

### Blender
v2.8

## Dateien
Die Ordnerstruktur soll im wesentlichen inhaltlich sein. Für Scripte, sollte der Pfad, der Vererbung der Klassen entsprechen (ausgenommen Player), priorität hat aber der Inhalt. Dennoch, kann es sein, dass Dinge wieder verwendet (zB materials) oder sehr häufig gebraucht werden (zB World) und sie übergeordnet werden. Spielobjekte bekommen gleichnamige Ordner, in dem ggf. zusätzliche assets (icons, notizen, backups, quelldateien...) gespeichert werden können. Nur Designvarioationen (Formen eines Baumes, Farben einer Blume..) können sich einen Ordner teilen.

```
- assets
  | - objects
      | - nature
      | - deco
      | - fences
  | - creatures
      | - animals
      | - npcs
      | - player
      | - enemys
      | - structures (deprecated)
  | - items
      | - gear
      | - weapons
      | - food
  | - ui
      | - mainmenu
      | - playerui
          | - notes (comming)
  | - scenes
      | - districts (Gebiete)
      | - dungeons
      | - environment (Untergrund, Hemisphere..)
  | - gamesaves (comming)
  | - docs (meta)
  | - export (Ausführbare Spielversionen)
```
