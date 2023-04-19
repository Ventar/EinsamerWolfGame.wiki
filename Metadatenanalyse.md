Teil der Metadatenanalyse ist es zu bestimmen welche Akionen ein Leser ausführen kann. Basierend auf einer Aktion müssen bestimmte Dinge in der Implementierung der Software durchgeführt werden. Ziel ist es die ~550 Abschnitte dahingehend zu untersuchen welche Gemeinsamkeinten die Aktionen haben um daraus ein Interaktionsmodell abzuleiten. 

Der Grund hierfür liegt in der späteren Implementierung der Software. Theoretisch könnte man natürlich für jeden einzelnen Abschnitt des Buches ein Klasse Erzeugen in der alles fest implementiert ist. Allerdings würde das die Gesamte verwendung sehr stark einschränken, sehr unübersichtlichen Source Code erzeugen und zudem nicht gut zu erweitern sein. Gerade im Hinblick auf die Tatsache, dass es noch weitere Bücher gibt, möchte ich einen Ansatz wählen, der es uns erlaubt auch die anderen Abenteuer in das aktuelle Projekt zu integrieren. Zu Beginn des Spiels könnte man dann das Buch auswählen, dass man spielen möchte.

## Abschnitte

Bei dem Spiel haben wir einen Charakter, der sich durch verschiedene Abschnitte des Buchs bewegt. Dabei folgen diese Abschnitte gewissen Regeln, die wir in Source Code gießen müssen. Grundsätzlich besteht ein Abschnitt aus den folgenden Bestandteilen

- **Nummer:** Jeder Abschnitt ist durch eine eindeutige Nummer gekennzeichnet, die es dem Leser erlaubt von einem Abschnitt in den nächsten zu springen.
- **Text:** Ein erklärender Text, der die Hintergrundgeschichte ausmacht
- **Bild(optional):** Ein Bild zum Text
- **Modifikationen(optional):** Änderungen am Charakter, dies kann z.B. eine automatische Verletzung sein 
- **Aktionen:** Ein oder mehrere Aktionen die ein Leser ausführen kann

## Datenformat

Zur Speicherung der Informationen aus den Buch sind verschiedene Datenformate oder Speicherlösungen möglich. Als Datenformate könnten XML, JSON, YAML, CSV, etc verwendet werden, als Speicherlösung könnten eine Datenbank (DB) oder einfache Dateien verwendet werden. Wir weden mit JSON und einfachen Dateien starten. Wie bereits beschrieben, besteht ein Buch der Serie aus verschiedenen Abschnitten. 

Wenn wir uns den Abschnitt 30 des Buch anschauens, wird dort folgfender Text dargestellt:

Der komplette Text des Abschnitts ist der Folgende:

> Instinktiv springst du vom oberen Ende der Treppe fort und rollst dich ab, als du auf dem Boden der kleinen Steinkammer aufkommst, in welche die Treppe hinabführt. 
>
> Die Schnelligkeit deiner Reaktion und deine angeborene Gewandtheit haben dir in diesem Fall das Leben gerettet: Ein großer Steinblock hat sich von der  Decke gelöst und die Stufen zerschmettert, auf denen du noch einen Augenblick zuvor gestanden hast.
>
> Das war knapp! Etwas gebeutelt rappelst du dich auf und machst dich daran, den Schaden zu begutachten. Ein trübes, graues Licht fällt nun von oben in die Kammer, genau an der Stelle, wo sich zuvor der Steinblock befand. Am oberen Ende dieser schachtartigen Öffnung kannst du dicke Stränge von Grabkraut und den bewölkten, grauen Himmel erkennen. Das fahle Licht gibt dir erneut die Hoffnung, aus dieser albtraumhaften Unterwelt zu entkommen.
>
> Ohne größere Schwierigkeiten gelingt es dir, den Schacht hinaufzuklettern, doch bevor du die Oberfläche erreicht hast, musst du dir mit der Waffe einen Weg durch das wild wuchernde Grabkraut bahnen. Dabei ziehst du dir einige Kratzer am Handrücken und im Gesicht zu. (****Du verlierst 1 AUSDAUERPUNKT.****)
>
> Schließlich krabbelst du aus der Öffnung heraus und stehst wieder inmitten der Totenstadt, in der Nähe eines schmalen Weges, der zwischen zwei schwarzen Steinmausoleen hindurchführt. Als du in das Loch hinunterblickst, aus dem du gerade entkommen bist, bemerkst du ein pulsierendes grünes Leuchten, das stetig stärker wird. Dann hörst du ein grausames, unmenschliches Gelächter, das direkt aus dem Boden zu deinen Füßen zu kommen scheint. Während es durch den nebelverhangenen Friedhof hallt, spürst du eine Woge der Panik in dir aufsteigen. Zitternd und von plötzlicher Furcht gepackt, wendest du dich von dem Loch ab und läufst, so schnell du kannst, in Richtung Südtor, um diesen verfluchten Ort zu verlassen.
>
>****Weiter (1)****

Ein Beispieldatensatz in JSON könnte folgendermaßen aussehen:

```json
{ 
  "sections": [
    { 
      "number": 30,
      "text": "Instinktiv springst du vom oberen Ende der Treppe fort und rollst dich ab, als du auf..."
      "modifications": [
        { 
          "type": "REDUCE_ENDURANCE",
          "value": 1
        }
      ]
      "actions": [
        { 
          "type": "CHANGE_SECTION",
          "number": 1,
          "targetSection": 87
        }
      ] 
    } 
  ]
}
```

Der Verlust der Ausdauerpunkte ist hierbei eine unvermeidbare Modifikation und der Wechsel des Abschnitts eine mögliche Aktion. Natürlich hat der Leser hier keine wirkliche Auswahl, da nur das weiterlesen angeboten wird, aber aus Sicht der Software muss er den Wechsel dennoch durch die Auswahl bestätigen.

## Aktionen

In diesem Kapitel werden alle Aktionen und Modifikationen beschrieben, die sich aus den Abschnitten des Buches ergeben. Ich fange hier mit ein oder zwei Beispielen an und danach könnt Ihr die weiteren Abschnitte des Buches analysieren. 

### Beispiel TAKE_WEAPON / TAKE FOOD / TAKE BACKPACK 

Beispielabschnitt 26 

> Wer auch immer hier Zuflucht gesucht hat – er scheint diesen Ort vor kurzem in großer Eile verlassen zu haben: Eine halb aufgegessene Mahlzeit steht auf dem Tisch, und die Tasse mit schwarzem Jala daneben fühlt sich noch immer warm an. Als du einen Kleiderschrank durchsuchst, findest du einen Rucksack, genug Essen für zwei Mahlzeiten und einen Dolch.
>
> Wenn du diese Gegenstände mitnehmen willst, vermerke sie auf deinem Aktionsblatt. Anschließend setzt du deine Mission fort.
> Lies weiter bei 415.

Dieser Abschnitt muss etwas modifiziert werden, damit wir den Freitext in Aktionen überführen, die vom Spieler ausführbar sind. Dadurch könnte der Abschnitt auf dem Bildschirm folgendermaßen ausehen:

```
Wer auch immer hier Zuflucht gesucht hat – er scheint diesen Ort vor kurzem in großer Eile verlassen
zu haben: Eine halb aufgegessene Mahlzeit steht auf dem Tisch, und die Tasse mit schwarzem Jala daneben
fühlt sich noch immer warm an. Als du einen Kleiderschrank durchsuchst, findest du einen Rucksack,
genug Essen für zwei Mahlzeiten und einen Dolch.

Nimm den Rucksack (1)
Nimm die Mahlzeiten (2)
Nimm den Dolch (3)
Weiter (4)
>
```

Hierbei ist zu beachten, dass die ersten 3 Aktionen nur einmal ausgeführt werden können, d.h. sobald der Spieler z.B. Option 2 gewählt hat, sollte der Text neu ausgegeben werden (oder bei einem entsprechenden UI ausgegraut werden)

```
Wer auch immer hier...

Nimm den Rucksack (1)
Nimm den Dolch (3)
Weiter (4)
>
```

so dass der Spieler nur noch 3 Optionen hat. Das entsprechende JSON würde folgendermaßen aussehen

```json
{ 
  "sections": [
    { 
      "number": 26,
      "text": "Wer auch immer hier..."
      "actions": [
        { 
          "type": "TAKE_BACKPACK",
          "number": 1,
        },
        { 
          "type": "TAKE_FOOD",
          "number": 2,
          "food": 2,
        },
        { 
          "type": "TAKE_WEAPON",
          "number": 3,
          "weapon": "DAGGER"
        },
        { 
          "type": "CHANGE_SECTION",
          "number": 4,
          "targetSection": 415
        }
      ] 
    } 
  ]
}
```
Folgendes ist hierbei zu beachten: Das Feld WEAPON muss dem Namen der ENUM entsprechen, der im Character definiert ist. JSON supportet keine ENUMS, d.h. hier muss der gültige String umgewandelt werden. Beim Backpack brauchen wir keine weiteren Informationen, weil der Spieler nur entweder einen Rucksack haben kann oder nicht. 

Natürlich ist dieses Beispiel nur eine Momentaufnahme, da ich nicht alle Abschnitte des Buches kenne. Entsprechend muss die finale Spezifikation des JSON Dokuments basierend auf der Metadatenanalyse durchgeführt werden.

### USE_KAI_SKILL_CHANGE_SECTION

Beispielabschnitt 56

> Du verlässt die Hütte durch dieselbe Tür, durch die du sie betreten hast, und läufst hinter den Behausungen am Dorfrand vorbei in Richtung Osten. Dabei versuchst du, so nah wie möglich an Rhedwen und seinen Giak-Häscher heranzukommen, doch am Fuß der Anhöhe liegt ein offenes Gelände ohne jede Deckung. Nachdem du eine Weile über die Situation nachgedacht hast, beschließt du, dass du für Ablenkung sorgen musst, wenn es dir gelingen soll, den Giak
aus dem Hinterhalt anzugreifen, bevor er Alarm schlagen kann. 
>
>Wenn du die Kai-Disziplin Geist über Materie beherrschst und anwenden willst (1).
>Beherrschst du die Kai-Disziplin Tierverständnis und willst sie anwenden (2).
>Verfügst du über die Kai-Disziplin Gedankenstrahl und willst sie einsetzen (3).
>Wenn du keine dieser Kai-Disziplinen beherrschst oder anwenden willst, (4).

**JSON**
```json
{ 
  "sections": [
    { 
      "number": 56,
      "text": "Du verlässt die Hütte ..."
      "actions": [
        { 
          "type": "USE_KAI_SKILL_CHANGE_SECTION",
          "number": 1,
          "kaiSkill": "MENTAL_STRENGHT",
          "targetSection": 443
        },
        { 
          "type": "USE_KAI_SKILL_CHANGE_SECTION",
          "number": 2,
          "kaiSkill": "ANIMAL_EMPATHY",
          "targetSection": 366
        },
        { 
          "type": "USE_KAI_SKILL_CHANGE_SECTION",
          "number": 3,
          "kaiSkill": "MENTAL_ATTACK",
          "targetSection": 238
        },
        { 
          "type": "CHANGE_SECTION",
          "number": 4,
          "targetSection": 339
        }
      ] 
    } 
  ]
}
```

Hierbei findet ein Abschnittswechsel statt, wenn der Spieler die notwendie Kai Disziplin beherrscht. Wir können alle Optionen anzeigen, damit der Spieler weiß was er verpasst. Nicht auswählbare Optionen könnte man auf der Kommandeozeile speziell hervorheben. Alternativ kann man auch nur die Optionen anzeigen, die zur Zeit auswählbar sind. Das überlasse ich Euch. 



### Kampf

Der Kampf gegen Gegner ist eine spezielle Art von Aktion, welche nicht vermeidbar ist und unter Umständen weiteren Regeln unterliegt. Zum Beispiel können einige Kai Regeln den Kampf beeinflussen. Die Analyse des Kampfes sollte gesondert von den anderen Aktionen durchgeführt werden und ein eigenes JSON Element erhalten.


## Modifikation

