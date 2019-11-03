Dialoge werden einem NPC zugeordnet und werden geladen, sobald der NPC der welt hinzugefügt wird. Um einem NPC einen Dialog zuzuordnen, muss der Pfad zur .json Datei in der variable `NPC.npc_dialog_file` angegeben werden. Ein Beispiel einer solchen dialog.json Datei (Anleitung mit allen Dialog Optionen):
```
{"1": 
  {"text":"Hallo Fremder,\n kann ich etwas für euch tun?",
   "coices":[
        {"text":"Ja, erzählt mir von euch.", "view":"2"},
        {"text":"Nein!", "exit": true}
   ]},
 "2":
   {"text":"Ich bin seit 40 Jahren Bauer, besitze zwei Felder und eine Kuh. Außerdem haben wir ein paar Hühner, um die meine Frau Anette sich kümmert.",
    "choices":[{"text": "Interessant. Auf Wiedersehen!", "exit":true}
    ]}
}
```
