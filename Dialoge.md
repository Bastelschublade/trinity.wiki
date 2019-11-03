Dialoge werden einem NPC zugeordnet und werden geladen, sobald der NPC der welt hinzugefügt wird. Um einem NPC einen Dialog zuzuordnen, muss der Pfad zur .json Datei in der variable `NPC.npc_dialog_file` angegeben werden. Ein Beispiel einer solchen dialog.json Datei (Anleitung mit allen Dialog Optionen):
```
{"1": 
  {"text":"Hallo Fremder,\n kann ich etwas für euch tun?",
   "coices":[
        {"text":"Ja, erzählt mir von euch.", "view":"2"},
        {"text":"Nein!", "exit": true}
   ]},
 "2":
   {"text":"Ich bin seit 40 Jahren Bauer und lebe hier mit meiner Frau Anette, besitze zwei Felder und eine Kuh. 
Außerdem haben wir ein paar Hühner, die die leckersten Eier legen, die ihr je gegessen habt. 
Hier ihr müsst unbedingt eins kosten.",
    "choices":[
      {"text": "Vielen Dank. Auf Wiedersehen!", "exit":true, "reward":{"1":1}},
      {"text": "Nein Danke, ich esse keine Eier.", "exit":true}
    ]}
}
```
