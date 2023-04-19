Es wird verschiedene Aufgaben geben, wenn wir das Projekt umsetzen möchten. Die Bereiche die ich zur Zeit sehe sind

## Charakter

- **Datenmodell für den Charakter**
  - *Kai Disziplinen 1 - 5 (Auswahl aus den vorhandenen)*

    Wie gestern angedeutet sollte hier eine ENUM reichen, ich bin mir nicht sicher ob in späteren Abtenteuern mehr dazu kommen(ich habe alle 10 Teile 
    gespielt, aber da wart Ihr noch nicht geboren ). Für den Anfang reicht das aber, wir könnten das immer noch anpassen Vor allem macht die ENUM es 
    einfach die speziellen Regeln der Disziplinen zu implementieren, weil man dadurch mit IF und SWITCH Anweisungen arbeiten kann

    - Tarnung
    - Jagd
    - Sechster Sinn
    - Spurensuche
    - Heilung
    - Waffenkunde
    - Gedankensperre
    - Gedankenstrahl
    - Tierverständnis
    - Geist über Materie

  - *Waffen 1 / 2*

    Bei den Waffen sind einige im Prolog angegeben, auch hier bin ich mir nicht sicher ob weitere dazukommen, aber eine ENUM ist für den Anfang auch OK
    Gegenstände im Rucksack. Das können alle möglichen sein, die sich aus dem Abenteuer ergeben, hier sehe ich eine Liste mit den Gegenständen. 
    Prinzipiell können wir auch das Buch analysieren(was wir ohnehin machen müssen (siehe unten) und dann alle möglichen Gegenstände ebenfalls als ENUM 
    erfassen. Vermutlich macht das aus Implementierungssicht auch Sinn, weil es für Euch dann einfacher in der Umsetzung ist. 

  - *Mahlzeiten*

    Sollte als Integer reichen

  - *Spezielle Gegenstände*

    Einfach nur ein Gegenstand, laut Regeln scheint der Unterschied zu sein, dass man den Rucksack verlieren kann, aber die speziellen Gegenstände bleiben vermultich, damit keine Quest Gegenstände verloren gehen 

  - *Gold*

    Integer

  - *Kampfstärke*

    Integer

  - *Ausdauerpunkte*
 
    Integer

- **Charaktergenerierung**
    
    Die Regeln werden beschrieben, wir machen das Ganz über einen Geführten Dialog auf der Kommandozeile. 

- **Ändern des Charakters**

  Wir werden diverse Setter und Getter benötigen

- **Abspeichern des aktuellen Spielfortschritts**

  Ich möchte den Character gerne als JSON Objekt Speichern, neben dem ganzen Kram aus den Listen oben brauchen wir dafür eigentlich nur ein Attribut 'Abschnitt', das uns sagt an welcher Nummer des Buches wir weitermachen. Der Rest ist ja ohnehin schon im Character gespeicher.

- **Laden des Spielfortschritts**

  Wie speichern, nur anders herum. Für das JSON Prozessing werden wir JACKSON verwenden, dass zeige ich Euch dann wenn es soweit ist.

Das sollte relativ straight forward sein und ist machbar. 



## Visualisierung

Je nachdem wieviel Zeit ich habe, mache ich Euch vielleicht ein UI fertig. Grundsätzlich geht das entweder über SWING, JFX oder auch als normales web UI (wobei das etwas schwieriger wird weil wir wieder einen Webserver brauchen). Für den Anfang starten wir mit einer Kommandozeilenversion, d.h. wenn Ihr Euch zum Beispiel Abschnitt 36 anschaut, würde das auf dem Bildschirm so aussehen:

```
36

Vorsichtig ertastest du dir einen Weg durch die Dunkelheit, bis du eine Stelle erreichst, an der der Gang abrupt nach Osten abknickt.
Irgendwo hinter dieser Ecke kannst du ein mattes grünes Leuchten ausmachen, das auf dem feuchten Steinboden schimmert und den
klebrigen grauen Pilzbelag, der auf seiner Oberfläche wuchert, in ein fahles Licht taucht.
 
Wenn du diesen Gang weiter erforschen willst, (1). Beschließt du nicht weiter in diese Richtung zu gehen,
kannst du auch zur Kreuzung zurückkehren und > dort entweder den Südtunnel (2) oder den Westtunnel (3) betreten.

Bitte Wähle Option (1), (2) oder (3)
>

```

Der Spieler wählt dann 1, 2 oder 3 aus und drückt ENTER, danach geht es weiter. Ein zweiter Schritt wäre es das Ganze mit Hilfe des Model-View-Controller Patterns so umzusetzen, dass wir das auch austauschen können. @Noel, dass haben wir bei dem Arcade Game auch so gemacht, wenn wir zwischen der Ausgabe auf dem PC oder dem Arduino LED Device umgeschaltet haben.

## Game Engine

- Analyse der Metastruktur (siehe unten)

  eigenes Kapitel

- Zufallszahlengenerator

  Da haben wir gestern schon drüber gesprochen. Im Prinzip einfach nur ein Random 0 - 9

- Kampfservice (basierend auf den Characterdaten)

  Hier brauchen wir ein bisschen mehr Logik um den Kampf abzubilden, dass ist aber gut als seperater Task zu machen, wenn wir die Charaktergenerierung abgeschlossen haben

- Abschnittsservice

  Wir brauchen einen Service der uns die Abschnitte aus dem Buch zur Verfügung stellt und die jeweiligen Aktionen und Modifikationen anbietet. Mehr Infos habe ich bei der Metadatenanalyse zusammengeschrieben.





