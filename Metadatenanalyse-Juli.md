# Caption 1

| Abschnitt   |      Actions      | mandatory | targetSection | food | item| gold | endurance | abilty | value | strength | enemystrenth | remarks |            
|-------------|:------------------| --: | --: | --:|   --:  |  --: |  -: | --: | --:| --: | --: | --: |
| 1   | CHANGE_SECTION         |     | 392 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 1   | CHANGE_SECTION         |     | 497 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 2   | CHANGE_SECTION         |     | 434 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 3   | CHANGE_SECTION_IF_SKILL| -   | 249 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 3   | CHANGE_SECTION         | -   | 368 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 4   | CHANGE_SECTION         |     | 289 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 4   | CHANGE_SECTION         |     | 203 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 5   | CHANGE_SECTION         |     | 186 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 6   | CHANGE_SECTION_IF_SKILL|     | 326 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 6   | CHANGE_SECTION         |     | 107 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 6   | CHANGE_SECTION         |     | 253 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 7   | CHANGE_SECTION         |     | 155 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 8   | CHANGE_SECTION         |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 8   | CHANGE_SECTION         |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 9  | ROLL_RANDOM          | -   |    | -  |   - |    - |  - |  -|- |- |Ermittle eine Zufallszahl. Wenn du gegenwärtig noch mindestens 10AUSDAUERPUNKTE besitzt, darfst du 1 zur ermittelten Zahl addieren.Beträgt deine AUSDAUER dagegen nur noch 5 oder weniger, musst dueinen Punkt von deinem Ergebnis abziehen. |
| 9  | CHANGE_SECTION_IF_RANDOM          | -   | 151   | -  |   - |    - |  -|  -| <= 3|- |- |
| 9  | CHANGE_SECTION_IF_RANDOM          | -   | 34   | -  |   - |    - |  -|  -| >= 4|- |- |
| 10  | CHANGE_SECTION          | -   | 99  | -  |   - |    - |  -|  -| -|- |- |
| 11  | CHANGE_SECTION_IF_ITEM          | -   | 353 | -  |   VORDAKJUWEL |    - |  -|  -| -|- |- |
| 11  | CHANGE_SECTION          | -   | 446 | -  |    |    - |  -|  -| -|- |- |
| 12  | CHANGE_SECTION          | -   | 161 | -  |    |    - |  -|  -| -|- |- |
| 12  | CHANGE_SECTION          | -   | 118 | -  |    |    - |  -|  -| -|- |- |
| 13  | CHANGE_SECTION          | -   | 523 | -  |    |    - |  -|  -| -|- |- |
| 13  | CHANGE_SECTION          | -   | 138 | -  |    |    - |  -|  -| -|- |- |
| 14  | CHANGE_SECTION          | -   | 398 | -  |    |    -12 |  -|  -| -|- |- |
| 14  | CHANGE_SECTION          | -   | 372 | -  |    |     |  -|  -| -|- |- |
| 15  | CHANGE_SECTION_IF_ITEM          | -   | 166 | -  |  AXE  |     |  -|  -| -|- |- |
| 15  | CHANGE_SECTION          | -   | 477 | -  |  |     |  -|  -| -|- |- |
| 16  | CHANGE_SECTION          | -   | 470 | -  |  |     |  -|  -| -|- |- |
| 16  | CHANGE_SECTION          | -   | 317 | -  |  |     |  -|  -| -|- |- |
| 17  | CHANGE_SECTION          | -   | 60 | -  |  |     |  -|  -| -|- |- |
| 17  | CHANGE_SECTION          | -   | 148 | -  |  |     |  -|  -| -|- |- |
| 18  | MODIFY_ATTRIBUTE          | -   |  | -  |  |     |  -3|  | -|- |- |
| 18  | CHANGE_SECTION_IF_ABILITY          | -   | 514 | -  |  |     |  -|  MIND_LOCK| -|- |- |
| 18  | CHANGE_SECTION         | -   | 226 | -  |  |     |  -| | -|- |- |
| 19  | TAKE_ITEM         | -   |  | -  |  SWORD|     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 307 | -  |  |     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 269 | -  |  |     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 49 | -  |  |     |  -| | -|- |- |
| 20  | CHANGE_SECTION         | -   | 281 | -  |  |     |  -| | -|- |- |
| 21  | MODIFY_ATTRIBUTE       | x   |  | -  |  |     |  | | -|-1|- |
| 21  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 21  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Nachdem du die Kreatur erschlagen hast, steigst du rasch die andereSeite des Hügels hinab, um den Giak auszuweichen. Ermittle eineZufallszahl. |
| 21  | CHANGE_SECTION_IF_RANDOM     |    | 75 | -  |  |     |  | | 0||- |
| 21  | CHANGE_SECTION_IF_RANDOM     |    | 418 | -  |  |     |  | | 1-2||- |
| 21  | CHANGE_SECTION_IF_RANDOM     |    |486 | -  |  |     |  | | 3-9||- |
| 22  | ROLL_RANDOM     |    |  | -  |  |     |  |HUNT = +1, CAMO = +1 | -||Ermittle Zufallszahl. Wenn du die Kai-Disziplin Jagd beherrschst,darfst du  1  zu  dieser Zahl  addieren. Verfügst du  über  die  Kai-Disziplin Tarnung,  kannst du  ebenfalls 1  zu  deinem Ergebnisdazuzählen.|
| 22  | CHANGE_SECTION_IF_RANDOM     |    | 479 | -  |  |     |  | | < 1||- |
| 22  | CHANGE_SECTION_IF_RANDOM     |    | 311 | -  |  |     |  | | > 2||- |
| 23  | CHANGE_SECTION_IF_ABILITY          | -   | 160 | -  |  |     |  -|  CAMO| -|- |- |
| 23  | CHANGE_SECTION         | -   | 360 | -  |  |     |  -| | -|- |- |
| 23  | CHANGE_SECTION         | -   | 41 | -  |  |     |  -| | -|- |- |
| 24  | CHANGE_SECTION_IF_ABILITY          | -   | 98 | -  |  |     |  -|  SEARCH_OF_CLUES| -|- |- |
| 24  | CHANGE_SECTION         | -   | 413 | -  |  |     |  -| | -|- |- |
| 24  | CHANGE_SECTION         | -   | 167 | -  |  |     |  -| | -|- |- |
| 25  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 25  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 25  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 25  | CHANGE_SECTION_IF_BATTLE_WIN         | -   | 88 | -  |  |     |  -| | -|- |- |
| 25  | CHANGE_SECTION         | -   | 29 | -  |  |     |  -| | -|- |- |
| 26  | TAKE_ITEM              | x  | -   | -  | BACKPACK   - |    - |  - |  - |- |- |- |
| 26  | MODIFY_ATTRIBUTE       | -   | -   | 2  |            - |    - |  - |  - |- |- |- |
| 26  | TAKE_ITEM              | -   | -   | -  | DAGGER       |    - |  - |  - |- |- |- |
| 26  | CHANGE_SECTION         | -   | 415 | -  |            - |    - |  - |  - |- |- |- |
| 27  | TAKE_ITEM              | -   | -   | -  | DAGGER       |    - |  - |  - |- |- |- |
| 27  | TAKE_ITEM              | -   | -   | -  | WARHAMMER       |    - |  - |  - |- |- |- |
| 27  | TAKE_ITEM              | -   | -   | -  | SWORD       |    - |  - |  - |- |- |- |
| 27  | TAKE_ITEM              | -   | -   | -  | SPEER       |    - |  - |  - |- |- |- |
| 27  | TAKE_ITEM              | -   | -   | -  | BATTLESTAFF       |    - |  - |  - |- |- |- |
| 27  | CHANGE_SECTION         | -   | 93 | -  |            - |    - |  - |  - |- |- |- |
| 28  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Du hast etwa zwei Meilen durch das Baumdickicht zurückgelegt, alsder Boden vor dir zunehmend sumpfiger wird. Jetzt musst du eineZufallszahl ermitteln. |
| 28  | CHANGE_SECTION_IF_RANDOM     |    | 277 | -  |  |     |  | | >= 5||- |
| 28  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ist deine Zufallszahl eine 0–4, dann versinkt dein Pferd unvermitteltbis  zum  Bauch im  zähen Schlamm. Ermittle jetzt  eine  weitereZufallszahl. |
| 28  | CHANGE_SECTION_IF_RANDOM     |    | 480 | -  |  |     |  | | <= 7||- |
| 28  | CHANGE_SECTION_IF_RANDOM     |    | 480 | -  |  |     |  | | 8-9, NEXT NUMBER SHOULD BE 9||- |
| 28  | CHANGE_SECTION_IF_RANDOM     |    | DEAD | -  |  |     |  | | <9||- |
| 29  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Du  stößt  den  Soldaten zur  Seite  und  rennst über  die  wackeligeBrücke. Kaum hast du die Hälfte der Strecke geschafft, als dir dasunheilvolle Geräusch einer  soeben gespannten Armbrust einenSchauer über den Rücken jagt. Ermittle eine Zufallszahl. |
| 29  | CHANGE_SECTION_IF_RANDOM     |    | 264 | -  |  |     |  | | 0-4||- |
| 29  | CHANGE_SECTION_IF_RANDOM     |    | 204 | -  |  |     |  | | 5-9||- |
| 30 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |  -1 |  - |- |- |- |
| 30  | CHANGE_SECTION         | -   | 87 | -  |            - |    - |  - |  - |- |- |- |
| 31  | CHANGE_SECTION_IF_ABILITY          | -   | 212 | -  |  |     |  -|  GHOST| -|- |- |
| 31 | CHANGE_SECTION_IF_ITEM | -   | 505 | -  | GOLDENKEY    |    - |  - |  - |- |- |- |
| 31  | CHANGE_SECTION         | -   | 524 | -  |            - |    - |  - |  - |- |- |- |
| 32  | CHANGE_SECTION_IF_ABILITY          | -   | 135 | -  |  |     |  -|  CAMO| -|- |- |
| 32  | CHANGE_SECTION         | -   | 531 | -  |            - |    - |  - |  - |- |- |- |
| 33  | CHANGE_SECTION         | -   | 350 | -  |            - |    - |  - |  - |- |- |- |
| 33  | CHANGE_SECTION         | -   | 268 | -  |            - |    - |  - |  - |- |- |- |
| 34  | CHANGE_SECTION         | -   | 195 | -  |            - |    - |  - |  - |- |- |- |
| 35  | FIGHT                  | x   | 535 | -  |            - |    - |  - |  - |- |- |- |
| 36  | CHANGE_SECTION         | -   | 375 | -  |            - |    - |  - |  - |- |- |- |
| 36  | CHANGE_SECTION         | -   | 141 | -  |            - |    - |  - |  - |- |- |- |
| 36  | CHANGE_SECTION         | -   | 458 | -  |            - |    - |  - |  - |- |- |- |
| 37  | CHANGE_SECTION         | -   | 376 | -  |            - |    - |  - |  - |- |- |- |
| 37  | CHANGE_SECTION         | -   | 73  | -  |            - |    - |  - |  - |- |- |- || 35  | FIGHT                  | x   | 535 | -  |            - |    - |  - |  --: | --:| --: | --: | --: |
| 38  | TAKE_ITEM              | -   | -   | -  | HEALPOTION     |   |  4 |  - |- |- |- |
| 38  | CHANGE_SECTION         | -   | 422  | -  |            - |    - |  - |  - |- |- |- |
| 38  | CHANGE_SECTION         | -   | 330  | -  |            - |    - |  - |  - |- |- |- |
| 39  | CHANGE_SECTION         | -   | 181  | -  |            - |    - |  - |  - |- |- |- |
| 39  | CHANGE_SECTION         | -   | 207  | -  |            - |    - |  - |  - |- |- |- |
| 40  | CHANGE_SECTION         | -   | 498  | -  |            - |    - |  - |  - |- |- |- |
| 41  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 41 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |   |  !MINDLOCK |- |-2 |- |
| 41  | CHANGE_SECTION       | -   | 410 | -  |  |     |  -| | -|- |- |
| 42  | CHANGE_SECTION       | -   | 285 | -  |  |     |  -| | -|- |- |
| 42  | CHANGE_SECTION       | -   | 396 | -  |  |     |  -| | -|- |- |
| 43  | CHANGE_SECTION       | -   | 400 | -  |  |     |  -| | -|- |- |
| 44  | CHANGE_SECTION       | -   | 530 | -  |  |     |  -| | -|- |- |
| 44  | CHANGE_SECTION       | -   | 255 | -  |  |     |  -| | -|- |- |
| 45  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 45 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |   |   |- |2 |- |
| 45  | CHANGE_SECTION_IF_BATTLE_GOES_ROUNDS       | -   | 182 | -  |  |     |  -| | <=4|- |- |
| 45  | CHANGE_SECTION_IF_BATTLE_GOES_ROUNDS       | -   | 546 | -  |  |     |  -| | >=5|- |- |
| 46 | TAKE_ITEM              | -   | -   | -  | GOLD     |   3 |  - |  - |- |- |- |
| 46  | CHANGE_SECTION       | -   | 373 | -  |  |     |  -| | -|- |- |
| 47 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |  3 |   |- | |- |
| 47  | CHANGE_SECTION       | -   | 179 | -  |  |     |  -| | -|- |- |
| 48  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 48 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |   |  !MINDLOCK |- |-2 |- |
| 48  | CHANGE_SECTION_IF_BATTLE_WIN       | -   | 508 | -  |  |     |  -| | -|- |- |
| 49  | CHANGE_SECTION       | -   | 307 | -  |  |     |  -| | -|- |- |
| 50 | TAKE_ITEM              | -   | -   | -  | GEARWHEEL     |    |  - |  - |- |- |- |
| 50 | TAKE_ITEM              | -   | -   | -  | FIRESTONE     |    |  - |  - |- |- |- |
| 50 | TAKE_ITEM              | -   | -   | -  | IRONSPIKE     |    |  - |  - |- |- |- |
| 50  | ROLL_RANDOM     |    |  | -  |  |     |  | | -|| Ermittle eine Zufallszahl.|
| 50  | CHANGE_SECTION_IF_RANDOM     |    | 91 | -  |  |     |  | | 0-4||- |
| 50  | CHANGE_SECTION_IF_RANDOM     |    | 435 | -  |  |     |  | | 5-9||- |
| 51  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Die  alte  Wachturmleiter ist  morsch, und  einige ihrer  Sprossenbrechen, als du sie emporkletterst. Ermittle eine Zufallszahl.|
| 51  | CHANGE_SECTION_IF_RANDOM     |    | 197 | -  |  |    | -2 | | <=4| |- |
| 51  | CHANGE_SECTION_IF_RANDOM     |    | 500 | -  |  |     |  | | >=5||- |
| 52 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -3 | - |- |-|- |
| 52  | CHANGE_SECTION       |  -   | 382 |  -  | - | - | - | - | -|- |- |
| 53 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  1 | - |- |-|- |
| 53  | CHANGE_SECTION       |  -   | 178 |  -  | - | - | - | - | -|- |- |
| 53  | CHANGE_SECTION       |  -   | 542 |  -  | - | - | - | - | -|- |- |
| 54  | CHANGE_SECTION       |  -   | 341 |  -  | - | - | - | - | -|- |- |
| 55  | CHANGE_SECTION       |  -   | 547 |  -  | - | - | - | - | -|- |- |
| 56  | CHANGE_SECTION_IF_ABILITY          | -   | 543 | -  |  |     |  -|  GHOST| -|- |- |
| 56  | CHANGE_SECTION_IF_ABILITY          | -   | 366 | -  |  |     |  -|  ANIMAL_KNOWLEDGE| -|- |- |
| 56  | CHANGE_SECTION_IF_ABILITY          | -   | 238 | -  |  |     |  -|  THOUGHT_RAY| -|- |- |
| 56  | CHANGE_SECTION       |  -   | 339 |  -  | - | - | - | - | -|- |- |
| 57  | CHANGE_SECTION       |  -   | 252 |  -  | - | - | - | - | -|- |- |
| 57  | CHANGE_SECTION       |  -   | 162 |  -  | - | - | - | - | -|- |- |
| 58 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 58  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Es gelingt dir zwar, deine Waffe festzuhalten, doch bevor du wiederauf den Beinen bist, ist der Giak heran und hebt seinen Speer, um dirden Todesstoß zu versetzen. Ermittle eine Zufallszahl.|
| 58  | CHANGE_SECTION_IF_RANDOM     |  -  | 279 | -  | - |  -  | - |- | 0-4| |- |
| 58  | CHANGE_SECTION_IF_RANDOM     |  -  | 117 | -  | - |   -  | - |- | 5-9||- |
| 59  | CHANGE_SECTION       |  -   | 122 |  -  | - | - | - | - | -|- |- |
| 59  | CHANGE_SECTION       |  -   | 357 |  -  | - | - | - | - | -|- |- |
| 59  | CHANGE_SECTION       |  -   | 221 |  -  | - | - | - | - | -|- |- |
| 59  | CHANGE_SECTION       |  -   | 207 |  -  | - | - | - | - | -|- |- |
| 60  | FIGHT    | x   |  | -  |  |     |  | | -||- |
| 60  | CHANGE_SECTION_IF_BATTLE_WIN       | -   | 286 | -  |  |     |  -| | -|- |- |
| 60  | CHANGE_SECTION_IF_BATTLE_GOES_ROUNDS       | -   | 148 | -  |  |     |  -| | 3|- |- |
| 61  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ohne Vorwarnung endet der alte Pfad unvermittelt an einem steilen,stark bewachsenen Abhang. Der Untergrund ist hier sehr rutschigund lose. Du bist gerade dabei, dir einen Weg am Rande des Hangszu  suchen, als  du  plötzlich  ausrutschst und  kopfüber den  Hanghinabstürzt. Ermittle eine Zufallszahl|
| 61  | CHANGE_SECTION_IF_RANDOM     |  -  | 423 | -  | - |  -  | - |- | 0-4| |- |
| 61  | CHANGE_SECTION_IF_RANDOM     |  -  | 527 | -  | - |   -  | - |- | 5-9||- |
| 62 | TAKE_ITEM              | -   | -   | -  |SWORD    |    |  - |  - |- |- |- |
| 62 | TAKE_ITEM              | -   | -   | -  |BROADSWORD    |    |  - |  - |- |- |- |
| 62 | TAKE_ITEM              | -   | -   | -  |DAGGER    |    |  - |  - |- |- |- |
| 62 | TAKE_ITEM              | -   | -   | -  |SPEER    |    |  - |  - | |- |- |
| 62 | TAKE_ITEM              | -   | -   | -  |SPEER    |    |  - |  - | |- |- |
| 62 | TAKE_ITEM              | -   | -   | -  |POTION    |    |  4 |  - | |- |- |
| 62  | CHANGE_SECTION       |  -   | 242 |  -  | - | - | - | - | -|- |- |
| 63  | CHANGE_SECTION       |  -   | 263 |  -  | - | - | - | - | -|- |- |
| 64 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 64  | CHANGE_SECTION       |  -   | 453 |  -  | - | - | - | - | -|- |- |
| 65  | CHANGE_SECTION_IF_ABILITY          | -   | 452 | -  |  |     |  -|  SIXTH_SENSE| -|- |- |
| 65  | CHANGE_SECTION       |  -   | 370 |  -  | - | -2| - | - | -|- |- |
| 65  | CHANGE_SECTION       |  -   | 127 |  -  | - | | - | - | -|- |- |
| 66 | TAKE_ITEM              | -   | -   | -  | DAGGER     |    |  - |  - |- |+1|- |
| 66 | TAKE_ITEM              | -   | -   | -  | SWORD     |    |  - |  - |- |+1|- |
| 66 | TAKE_ITEM              | -   | -   | -  | MACE    |    |  - |  - |- |+1|- |
| 66 | TAKE_ITEM              | -   | -   | -  | BATTLESTAFF    |    |  - |  - |- |+1|- |
| 66 | TAKE_ITEM              | -   | -   | -  |POTION    |    |  4 |  - | |- |- |
| 66 | TAKE_ITEM              | -   | -   | -  |KAI_BATTLECRYSTAL    |    |   |  - | |- |- |
| 66 | TAKE_ITEM              | -   | -   | -  |KAI_SLEEPCRYSTAL    |    |   |  - | |- |- |
| 66 | TAKE_ITEM              | -   | -   | -  |KAI_KEY    |    |   |  - | |- |- |
| 66  | CHANGE_SECTION       |  -   | 518 |  -  | - | - | - | - | -|- |- |
| 67  | CHANGE_SECTION       |  -   | 191 |  -  | - | - | - | - | -|- |- |
| 67  | CHANGE_SECTION       |  -   | 499 |  -  | - | - | - | - | -|- |- |
| 68  | CHANGE_SECTION       |  -   | 367 |  -  | - | - | - | - | -|- |- |
| 69 | CHANGE_SECTION_IF_ITEM | -   | 40 | -  | FIREBOTTLE    |    - |  - |  - |- |- |- |
| 69  | CHANGE_SECTION       |  -   | 498 |  -  | - | - | - | - | -|- |- |
| 70  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ermittle eine Zufallszahl. Wenn du über die Kai-Disziplin SechsterSinn verfügst, kannst du 5 Punkte von deinem Ergebnis abziehen.Wenn dein Gesamtergebnis 4 oder weniger beträgt|
| 70  | CHANGE_SECTION_IF_RANDOM     |  -  | 529 | -  | - |  -  | - |- | <=4| |- |
| 70  | CHANGE_SECTION_IF_RANDOM     |  -  | 85 | -  | - |   -  | - |- | >=5||- |
| 71  | CHANGE_SECTION       |  -   | 183 |  -  | - | - | - | - | -|- |- |
| 71  | CHANGE_SECTION       |  -   | 367 |  -  | - | - | - | - | -|- |- |
| 72  | CHANGE_SECTION       |  -   | 47 |  -  | - | - | - | - | -|- |- |
| 72  | CHANGE_SECTION       |  -   | 331 |  -  | - | - | - | - | -|- |- |
| 73  | CHANGE_SECTION_IF_ABILITY          | -   | 337 | -  |  |     |  -|  ANIMAL_KNOWLEDGE| -|- |- |
| 73  | CHANGE_SECTION       |  -   | 376 |  -  | - | - | - | - | -|- |- |
| 74 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 74  | CHANGE_SECTION       |  -   | 333 |  -  | - | - | - | - | -|- |- |
| 74  | CHANGE_SECTION       |  -   | 374 |  -  | - | - | - | - | -|- |- |
| 75  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 76  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 77  | CHANGE_SECTION         | -   | 414 | -  |            - |    - |  - |  --: | --:| --: | --: | --: |
| 77  | CHANGE_SECTION         | -   | 145 | -  |            - |    - |  - |  --: | --:| --: | --: | --: |
| 78  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 78 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |   | - |- |+4 (for this fight)|- |
| 78  | CHANGE_SECTION       |  -   | 504 |  -  | - | - | - | - | -|- |- |
| 79  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 79  | CHANGE_SECTION       |  -   | 202 |  -  | - | - | - | - | -|- |- |
| 80  | CHANGE_SECTION       |  -   | 332 |  -  | - | - | - | - | -|- |- |
| 81  | CHANGE_SECTION       |  -   | 236 |  -  | - | - | - | - | -|- |- |
| 81  | CHANGE_SECTION       |  -   | 152 |  -  | - | - | - | - | -|- |- |
| 81  | CHANGE_SECTION       |  -   | 472 |  -  | - | - | - | - | -|- |- |
| 82  | CHANGE_SECTION       |  -   | 378 |  -  | - | - | - | - | -|- |- |
| 82  | CHANGE_SECTION       |  -   | 228 |  -  | - | - | - | - | -|- |- |
| 83  | CHANGE_SECTION       |  -   | 172 |  -  | - | - | - | - | -|- |- |
| 83  | CHANGE_SECTION       |  -   | 315 |  -  | - | - | - | - | -|- |- |
| 83  | CHANGE_SECTION       |  -   | 148 |  -  | - | - | - | - | -|- |- |
| 84  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 85  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 86 | MODIFY_ATTRIBUTE       | x   |   - | 1 or ENDURANCE |    -          |    - | -3  | !HUNT |- ||- |
| 86  | CHANGE_SECTION       |  -   | 469 |  -  | - | - | - | - | -|- |- |
| 87  | CHANGE_SECTION       |  -   | 406 |  -  | - | - | - | - | -|- |- |
| 88 | TAKE_ITEM              | -   | -   | -  | GOLD     |  28  |  - |  - |- ||- |
| 88 | TAKE_ITEM              | -   | -   |   | FOOD    |    |  - |  - |3||- |
| 88 | TAKE_ITEM              | -   | -   | -  | DURENIC_SWORD     |    |  - |  - |- |+1|- |
| 88  | CHANGE_SECTION       |  -   | 440 |  -  | - | - | - | - | -|- |- |
| 89  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 89  | CHANGE_SECTION       |  -   | 408 |  -  | - | - | - | - | -|- |- |
| 90  | CHANGE_SECTION       |  -   | 275 |  -  | - | - | - | - | -|- |- |
| 90  | CHANGE_SECTION       |  -   | 20 |  -  | - | - | - | - | -|- |- |
| 91  | CHANGE_SECTION       |  -   | 305 |  -  | - | - | - | - | -|- |- |
| 92  | CHANGE_SECTION       |  -   | 146 |  -  | - | - | - | - | -|- |- |
| 93  | CHANGE_SECTION       |  -   | 406 |  -  | - | - | - | - | -|- |- |
| 93  | CHANGE_SECTION       |  -   | 45 |  -  | - | - | - | - | -|- |- |
| 94  | FIGHT     | x   |  | -  |  |     |  | resistant against THOUGHT_RAY| -||- |
| 94  | CHANGE_SECTION       |  -   | 550 |  -  | - | - | - | - | -|- |- |
| 95  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 96  | CHANGE_SECTION       |  -   | 380 |  -  | - | - | - | - | -|- |- |
| 97  | CHANGE_SECTION       |  -   | 181 |  -  | - | - | - | - | -|- |- |
| 97  | CHANGE_SECTION       |  -   | 19 |  -  | - | - | - | - | -|- |- |
| 98  | CHANGE_SECTION       |  -   | 413 |  -  | - | - | - | - | -|- |- |
| 99  | CHANGE_SECTION_IF_ABILITY          | -   | 10 | -  |  |     |  -|  SIXTH_SENSE| -|- |- |
| 99  | CHANGE_SECTION       |  -   | 39 |  -  | - | - | - | - | -|- |- |
| 99  | CHANGE_SECTION       |  -   | 221 |  -  | - | - | - | - | -|- |- |
| 100  | CHANGE_SECTION_IF_WEAPON       |  -   | 476 |  -  | BATTLESTAFF OR DAGGER | - | - | - | -|- |- |
| 100 | CHANGE_SECTION       |  -   | 325 |  -  | - | - | - | - | -|- |- |
| 101 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 101  | CHANGE_SECTION_IF_ABILITY          | -   | 92 | -  |  |     |  -|  SIXTH_SENSE| -|- |- |
| 101 | CHANGE_SECTION       |  -   | 365 |  -  | - | - | - | - | -|- |- |
| 101 | CHANGE_SECTION       |  -   | 146 |  -  | - | - | - | - | -|- |- |
| 102  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 102 | CHANGE_SECTION       |  -   | 402 |  -  | - | - | - | - | -|- |- |
| 103 | CHANGE_SECTION       |  -   | 367 |  -  | - | - | - | - | -|- |- |
| 104 | CHANGE_SECTION       |  -   | 381 |  -  | - | - | - | - | -|- |- |
| 105 | CHANGE_SECTION       |  -   | 194 |  -  | - | - | - | - | -|- |- |
| 105 | CHANGE_SECTION       |  -   | 428 |  -  | - | - | - | - | -|- |- |
| 106 | CHANGE_SECTION       |  -   | 100 |  -  | - | - | - | - | -|- |- |
| 106 | CHANGE_SECTION       |  -   | 445 |  -  | - | - | - | - | -|- |- |
| 107 | CHANGE_SECTION       |  -   | 395 |  -  | - | - | - | - | -|- |- |
| 107 | CHANGE_SECTION       |  -   | 233 |  -  | - | - | - | - | -|- |- |
| 108 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -2 | - |- |-|- |
| 108 | TAKE_ITEM              | -   | -   | -  | STONE     |  WORTH 28  |  - |  - |- ||- |
| 108 | CHANGE_SECTION       |  -   | 165 |  -  | - | - | - | - | -|- |- |
| 109 | CHANGE_SECTION       |  -   | 24 |  -  | - | - | - | - | -|- |- |
| 110 | CHANGE_SECTION       |  -   | 185 |  -  | - | - | - | - | -|- |- |
| 110 | CHANGE_SECTION       |  -   | 14 |  -  | - | -1 | - | - | -|- |- |
| 110 | CHANGE_SECTION       |  -   | 329 |  -  | - | - | - | - | -|- |- |
| 111 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  1 | - |- |-|- |
| 111 | CHANGE_SECTION       |  -   | 301 |  -  | - | - | - | - | -|- |- |
| 112 | CHANGE_SECTION       |  -   | 536 |  -  | - | - | - | - | -|- |- |
| 112 | CHANGE_SECTION       |  -   | 420 |  -  | - | - | - | - | -|- |- |
| 113 | CHANGE_SECTION       |  -   | 288 |  -  | - | - | - | - | -|- |- |
| 114 | CHANGE_SECTION       |  -   | 267 |  -  | - | - | - | - | -|- |- |
| 114 | CHANGE_SECTION       |  -   | 295 |  -  | - | - | - | - | -|- |- |
| 115  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ermittle eine  Zufallszahl. Wenn du  die  Kai-Disziplin Jagdbeherrschst, kannst du 1 Punkt zur ermittelten Zahl addieren.|
| 115  | CHANGE_SECTION_IF_RANDOM     |  -  | 232 | -  | - |  -  | - |- | <=3| |- |
| 115  | CHANGE_SECTION_IF_RANDOM     |  -  | 424 | -  | - |   -  | - |- | >=4||- |
| 116 | TAKE_ITEM              | -   | -   | 1 | SALMON    |    |  - |  - |- |- |- |
| 116 | CHANGE_SECTION       |  -   | 86 |  -  | - | - | - | - | -|- |- |
| 117 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 117  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 117 | CHANGE_SECTION       |  -   | 535 |  -  | - | - | - | - | -|- |- |
| 118  | CHANGE_SECTION_IF_ABILITY          | -   | 63 | -  |  |     |  -|  SIXTH_SENSE| -|- |- |
| 118 | CHANGE_SECTION       |  -   | 303 |  -  | - | - | - | - | -|- |- |
| 118 | CHANGE_SECTION       |  -   | 263 |  -  | - | - | - | - | -|- |- |
| 118 | CHANGE_SECTION       |  -   | 348 |  -  | - | - | - | - | -|- |- |
| 119 | TAKE_ITEM              | -   | -   |   | FOOD    |    |  - |  - |1||- |
| 119 | TAKE_ITEM              | -   | -   |  | POTION    |    |  4 |  - |2 |- |- |
| 119 | CHANGE_SECTION       |  -   | 242 |  -  | - | - | - | - | -|- |- |
| 120 | CHANGE_SECTION       |  -   | 275 |  -  | - | - | - | - | -|- |- |
| 121 | CHANGE_SECTION       |  -   | 343 |  -  | - | - | - | - | -|- |- |
| 121 | CHANGE_SECTION       |  -   | 174 |  -  | - | - | - | - | -|- |- |
| 122 | CHANGE_SECTION       |  -   | 8 |  -  | - | - | - | - | -|- |- |
| 122 | CHANGE_SECTION       |  -   | 49 |  -  | - | - | - | - | -|- |- |
| 122 | CHANGE_SECTION       |  -   | 241 |  -  | - | - | - | - | -|- |- |
| 122 | CHANGE_SECTION       |  -   | 59 |  -  | - | - | - | - | -|- |- |
| 123 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 123 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -1 | - |- |-|- |
| 123 | CHANGE_SECTION       |  -   | 87 |  -  | - | - | - | - | -|- |- |
| 124  | CHANGE_SECTION_IF_ABILITY          | -   | 323 | -  |  |     |  -|  HEAL| -|- |- |
| 124 | CHANGE_SECTION       |  -   | 43 |  -  | - | - | - | - | -|- |- |
| 125 | CHANGE_SECTION       |  -   | 62 |  -  | - | - | - | - | -|- |- |
| 125 | CHANGE_SECTION       |  -   | 119 |  -  | - | - | - | - | -|- |- |
| 126  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||In einer Wolke aus Staub und losen Steinen schlitterst du den steilenAbhang hinunter, während der Kraan über dir noch immer seineKreise zieht. Anscheinend wartet er auf die Giak, um sie dir auf dieFährte zu hetzen. Ermittle eine Zufallszahl.|
| 126  | CHANGE_SECTION_IF_RANDOM     |  -  | 75 | -  | - |  -  | - |- | 0-1| |- |
| 126  | CHANGE_SECTION_IF_RANDOM     |  -  | 418 | -  | - |   -  | - |- | 2-4||- |
| 126  | CHANGE_SECTION_IF_RANDOM     |  -  | 486 | -  | - |   -  | - |- | 5-9||- |
| 127 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  3 | - |- |-|- |
| 127 | CHANGE_SECTION       |  -   | 23 |  -  | - | - | - | - | -|- |- |
| 128  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ermittle eine Zufallszahl.|
| 128  | CHANGE_SECTION_IF_RANDOM     |  -  | 484 | -  | - |  -  | - |- | 0-5| |- |
| 128  | CHANGE_SECTION_IF_RANDOM     |  -  | 265 | -  | - |   -  | - |- | 6-9||- |
| 129  | CHANGE_SECTION_IF_ABILITY          | -   | 292 | -  |  |     |  -|  SIXTH_SENSE| -|- |- |
| 129 | CHANGE_SECTION       |  -   | 213 |  -  | - | - | - | - | -|- |- |
| 129 | CHANGE_SECTION       |  -   | 9 |  -  | - | - | - | - | -|- |- |
| 130 | CHANGE_SECTION       |  -   | 16 |  -  | - | - | - | - | -|- |- |
| 131 | TAKE_ITEM              | -   | -   |  | POTION    |    |  4 |  - | |- |- |
| 131 | TAKE_ITEM              | -   | -   |  | KAI_CAPE    |    |   |  - | |- |- |
| 131 | CHANGE_SECTION       |  -   | 393 |  -  | - | - | - | - | -|- |- |
| 132 | CHANGE_SECTION       |  -   | 503 |  -  | - | - | - | - | -|- |- |
| 132 | CHANGE_SECTION       |  -   | 309 |  -  | - | - | - | - | -|- |- |
| 133 | TAKE_ITEM              | -   | -   | -  | DAGGER     |    |  - |  - |- ||- |
| 133 | TAKE_ITEM              | -   | -   | -  | GOLD     |  4  |  - |  - |- ||- |
| 133 | CHANGE_SECTION       |  -   | 9 |  -  | - | - | - | - | -|- |- |
| 134 | CHANGE_SECTION       |  -   | 362 |  -  | - | - | - | - | -|- |- |
| 134 | CHANGE_SECTION       |  -   | 7 |  -  | - | - | - | - | -|- |- |
| 135 | CHANGE_SECTION       |  -   | 209 |  -  | - | - | - | - | -|- |- |
| 135 | CHANGE_SECTION       |  -   | 467 |  -  | - | - | - | - | -|- |- |
| 136 | CHANGE_SECTION       |  -   | 46 |  -  | - | - | - | - | -|- |- |
| 136 | CHANGE_SECTION       |  -   | 373 |  -  | - | - | - | - | -|- |- |
| 137 | CHANGE_SECTION       |  -   | 517 |  -  | - | - | - | - | -|- |- |
| 137 | CHANGE_SECTION       |  -   | 190 |  -  | - | - | - | - | -|- |- |
| 138  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ermittle eine Zufallszahl. Wenn du die Kai-Disziplin Waffenkundeeiner beliebigen Waffe beherrschst, zähle 1 zur ermittelten Zahl dazu.|
| 138  | CHANGE_SECTION_IF_RANDOM     |  -  | 313 | -  | - |  -  | - |- | <=2| |- |
| 138  | CHANGE_SECTION_IF_RANDOM     |  -  | 549 | -  | - |   -  | - |- | 3-6||- |
| 138  | CHANGE_SECTION_IF_RANDOM     |  -  | 106 | -  | - |   -  | - |- | 7+||- |
| 139  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 140 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |   | - |- |-3 (for this fight)|- |
| 140  | FIGHT     | x   |  | -  |  |     |  | resistant against THOUGHT_RAY & ANIMAL_KNOWLEDGE| -||- |
| 140 | CHANGE_SECTION       |  -   | 493  |  -  | - | - | - | - | -|- |- |
| 141 | CHANGE_SECTION       |  -   | 187  |  -  | - | - | - | - | -|- |- |
| 141 | CHANGE_SECTION       |  -   | 229  |  -  | - | - | - | - | -|- |- |
| 141 | CHANGE_SECTION       |  -   | 390  |  -  | - | - | - | - | -|- |- |
| 142 | CHANGE_SECTION       |  -   | 547  |  -  | - | - | - | - | -|- |- |
| 143 | CHANGE_SECTION       |  -   | 432  |  -  | - | - | - | - | -|- |- |
| 144 | CHANGE_SECTION       |  -   | 16  |  -  | - | - | - | - | -|- |- |
| 144 | CHANGE_SECTION       |  -   | 438  |  -  | - | - | - | - | -|- |- |
| 145 | CHANGE_SECTION_IF_ITEM | -   | 364 | -  | GUILDPASS    |    - |  - |  - |- |- |- |
| 145 | CHANGE_SECTION         | -   | 356 | -  |              |    - |  - |  - |- |- |- |
| 146 | CHANGE_SECTION         | -   | 36 | -  |              |    - |  - |  - |- |- |- |
| 146 | CHANGE_SECTION         | -   | 141 | -  |              |    - |  - |  - |- |- |- |
| 146 | CHANGE_SECTION         | -   | 458 | -  |              |    - |  - |  - |- |- |- |
| 147  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 147 | CHANGE_SECTION         | -   | 520| -  |              |    - |  - |  - |- |- |- |
| 148 | CHANGE_SECTION         | -   | 399| -  |              |    - |  - |  - |- |- |- |
| 148 | CHANGE_SECTION         | -   | 519| -  |              |    - |  - |  - |- |- |- |
| 149 | CHANGE_SECTION         | -   | 31| -  |              |    - |  - |  - |- |- |- |
| 150 | CHANGE_SECTION         | -   | 422| -  |              |    - |  - |  - |- |- |- |
| 150 | CHANGE_SECTION         | -   | 330| -  |              |    - |  - |  - |- |- |- |
| 151  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 152| TAKE_ITEM              | -   | -   | -  | MAGBIFYING_GLASS|    |  - |  - |- ||- |
| 152| TAKE_ITEM              | -   | -   | -  | MESSING_SESSIOR|    |  - |  - |- ||- |
| 152 | TAKE_ITEM              | -   | -   | -  | GOLD     |  3  |  - |  - |- ||- |
| 152 | CHANGE_SECTION         | -   | 236| -  |              |    - |  - |  - |- |- |- |
| 152 | CHANGE_SECTION         | -   | 472| -  |              |    - |  - |  - |- |- |- |
| 153 | CHANGE_SECTION         | -   | 78| -  |              |    - |  - |  - |- |- |- |
| 154| TAKE_ITEM              | -   | -   | -  | IRONKEY|    |  - |  - |- ||- |
| 154 | CHANGE_SECTION         | -   | 50| -  |              |    - |  - |  - |- |- |- |
| 155 | CHANGE_SECTION         | -   | 81| -  |              |    - |  - |  - |- |- |- |
| 155 | CHANGE_SECTION         | -   | 472| -  |              |    - |  - |  - |- |- |- |
| 156 | CHANGE_SECTION         | -   | 291| -  |              |    - |  - |  - |- |- |- |
| 157  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 157  | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 157 | CHANGE_SECTION         | -   | 46| -  |              |    - |  - |  - |- |- |- |
| 157 | CHANGE_SECTION         | -   | 373| -  |              |    - |  - |  - |- |- |- |
| 158 | CHANGE_SECTION         | -   | 542| -  |              |    - |  - |  - |- |- |- |
| 158 | CHANGE_SECTION         | -   | 450| -  |              |    - |  - |  - |- |- |- |
| 159 | CHANGE_SECTION         | -   | 2| -  |              |    -2 |  - |  - |- |- |- |
| 159 | CHANGE_SECTION         | -   | 300| -  |              |     |  - |  - |- |- |- |
| 160 | CHANGE_SECTION         | -   | 360| -  |              |     |  - |  - |- |- |- |
| 161 | CHANGE_SECTION         | -   | 211| -  |              |     |  - |  - |- |- |- |
| 161 | CHANGE_SECTION         | -   | 257| -  |              |     |  - |  - |- |- |- |
| 161 | CHANGE_SECTION         | -   | 118| -  |              |     |  - |  - |- |- |- |
| 162 | CHANGE_SECTION         | -   | 496| -  |              |     |  - |  - |- |- |- |
| 163 | CHANGE_SECTION         | -   | 512| -  |              |     |  - |  - |- |- |- |
| 164  | FIGHT     | x   |  | -  |  |     |  | resistant against THOUGHT_RAY| -||- |
| 164 | CHANGE_SECTION         | -   | 196| -  |              |     |  - |  - |- |- |- |
| 165 | CHANGE_SECTION         | -   | 335| -  |              |     |  - |  - |- |- |- |
| 166 | CHANGE_SECTION         | -   | 447| -  |              |     |  - |  - |- |- |- |
| 167 | MODIFY_ATTRIBUTE       | x   |   - | -  |    -          |    - |  -2 | - |- |-|- |
| 167 | CHANGE_SECTION         | -   | 338| -  |              |     |  - |  - |- |- |- |
| 167 | CHANGE_SECTION         | -   | 53| -  |              |     |  - |  - |- |- |- |
| 168 | CHANGE_SECTION         | -   | 120| -  |              |     |  - |  - |- |- |- |
| 168 | CHANGE_SECTION         | -   | 247| -  |              |     |  - |  - |- |- |- |
| 168 | CHANGE_SECTION         | -   | 76| -  |              |     |  - |  - |- |- |- |
| 169 | CHANGE_SECTION         | -   | 534| -  |              |     |  - |  - |- |- |- |
| 169 | CHANGE_SECTION         | -   | 475| -  |              |     |  - |  - |- |- |- |
| 169 | CHANGE_SECTION         | -   | 431| -  |              |     |  - |  - |- |- |- |
| 170 | CHANGE_SECTION         | -   | 306| -  |              |     |  - |  - |- |- |- |
| 171 | CHANGE_SECTION_AND_TAKE_ITEM         | -   | 465| -  |   VORDAKJUWEL           |     |  - |  - |- |- |- |
| 171 | CHANGE_SECTION         | -   | 3| -  |              |     |  - |  - |- |- |- |
| 172 | TAKE_ITEM              | -   | -   | -  | GOLD     |  15  |  - |  - |- ||- |
| 172 | TAKE_ITEM              | -   | -   | -  | SILVERKEY (SPZ)     |    |  - |  - |- ||- |
| 172 | CHANGE_SECTION         | -   | 315| -  |              |     |  - |  - |- |- |- |
| 172 | CHANGE_SECTION         | -   | 148| -  |              |     |  - |  - |- |- |- |
| 173  | ROLL_RANDOM     |    |  | -  |  |     |  | | -||Ermittle eine  Zufallszahl. Wenn du  die  Kai-Disziplin Jagdbeherrschst, darfst du 1 zu dieser Zahl addieren. Verfügst du über dieKai-Disziplin Tarnung, kannst du ebenfalls 1 zu deinem Ergebnisdazuzählen.|
| 173  | CHANGE_SECTION_IF_RANDOM     |  -  | 479 | -  | - |  -  | - |- | <=2| |- |
| 173  | CHANGE_SECTION_IF_RANDOM     |  -  | 311 | -  | - |   -  | - |- | >=3||- |
| 174  | CHANGE_SECTION_IF_ABILITY          | -   | 460 | -  |  |     |  -|  SEARCH_OF_CLUES| -|- |- |
| 174 | CHANGE_SECTION         | -   | 37| -  |              |     |  - |  - |- |- |- |
| 174 | CHANGE_SECTION         | -   | 319| -  |              |     |  - |  - |- |- |- |
| 175 | TAKE_ITEM              | -   | -   | -  | ROPE     |  |  - |  - |- ||- |
| 175 | TAKE_ITEM              | -   | -   | -  | DAGGER    |  |  - |  - |- ||- |
| 175 | CHANGE_SECTION         | -   | 74| -  |              |     |  - |  - |- |- |- |
| 176 | CHANGE_SECTION         | -   | 201| -  |              |     |  - |  - |- |- |- |
| 177  | DEAD      |  -   |  |  -  | - | - | - | - | -|- |- |
| 178  | CHANGE_SECTION_IF_ABILITY          | -   | 454 | -  |  |     |  -|  HUNT| -|- |- |
| 178 | CHANGE_SECTION         | -   | 521| -  |              |     |  - |  - |- |- |- |
| 179 | CHANGE_SECTION         | -   | 4| -  |              |     |  - |  - |- |- |- |
| 179 | CHANGE_SECTION         | -   | 203| -  |              |     |  - |  - |- |- |- |
| 180 | CHANGE_SECTION         | -   | 334| -  |              |     |  - |  - |- |- |- |
| 180 | CHANGE_SECTION         | -   | 6| -  |              |     |  - |  - |- |- |- |
| 181 | CHANGE_SECTION         | -   | 39| -  |              |     |  - |  - |- |- |- |
| 181 | CHANGE_SECTION         | -   | 296| -  |              |     |  - |  - |- |- |- |
| 182 | FIGHT     | x   |  | -  |  |     |  | | -||- |
| 182 | CHANGE_SECTION_IF_BATTLE_WIN       | -   | 258 | -  |  |     |  -| | -|- |- |
| 183 | CHANGE_SECTION         |     | 363    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 183 | CHANGE_SECTION         |     | 78    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 183 | CHANGE_SECTION         |     | 461    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 184 | CHANGE_SECTION_IF_SKILL|     | 388    | -  |              |    - |  - |  HEALING | | --: | --: | --: |
| 184 | CHANGE_SECTION         |     | 466    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 185 | CHANGE_SECTION         |     | 492    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 186 | CHANGE_SECTION_IF_ITEM |     | 416    | -  | KAI-BATTLECRYSTAL |    - |  - |  --: | --:| --: | --: | --: |
| 186 | CHANGE_SECTION         |     | 471    | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 186 | CHANGE_SECTION_IF_ITEM |     | 312    | -  | KAI-SLEEP-CRYSTAL |    - |  - |  --: | --:| --: | --: | --: |
| 187 | FIGHT                  | x   |     | -  |              |    - |  - |  --: | imun gegen den Gedankenstrahl| --: | --: | --: |
| 187 | CHANGE_SECTION_IF_WIN  |     | 403 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 188 | CHANGE_SECTION         |     | 56  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 188 | CHANGE_SECTION         |     | 486 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 189 | CHANGE_SECTION         |     | 334 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 189 | CHANGE_SECTION         |     | 6   | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 190 | FIGHT                  |     | 509 | -  |              |    - |  - |  --: | --:| --: | --: | Wenn du deinen Gegner innerhalb von 3 Kampfrunden besiegst |
| 190 | FIGHT                  |     | 287 | -  |              |    - |  - |  --: | --:| --: | --: | Benötigst du 4 oder mehr Kampfrunden |
| 191 | FIGHT                  |     | 481 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 192 | GET_ITEM               |     |     | -  |  GOLD        |  10  |  - |  --: | --:| --: | --: | --: |
| 192 | GET_ITEM               |     |     | -  |  AXE         |    - |  - |  --: | --:| --: | --: | --: |
| 192 | CHANGE_SECTION         |     | 15  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 193 | GET_ITEM               |     |     | -  |  GRAVE_WATCHER_GEMS |1(20) |  - |  --: | --:| --: | --: | --: |
| 193 | CHANGE_SECTION         |     | 31  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 194 | FIGHT                  |     | 444 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 195 | CHANGE_SECTION         |     | 316 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 196 | GET_ITEM               |     |     | -  |  GOLD        |    7 |  - |  --: | --:| --: | --: | --: |
| 196 | GET_ITEM               |     |     | -  |  DAGGER      |    - |  - |  --: | --:| --: | --: | --: |
| 196 | GET_ITEM               |     |     | -  |  SWORD       |    - |  - |  --: | --:| --: | --: | --: |
| 196 | GET_ITEM               |     |     | -  |  LAUMSPUR-POTION|    - |  - |  --: | --:| --: | --: | --: |
| 196 | CHANGE_SECTION         |     | 330 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 196 | CHANGE_SECTION         |     | 422 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 197 | CHANGE_SECTION         |     | 51  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 197 | CHANGE_SECTION         |     | 17  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 197 | CHANGE_SECTION         |     | 380 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 197 | CHANGE_SECTION         |     | 321 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 198 | CHANGE_SECTION         |     | 80  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 199 | CHANGE_SECTION         |     | 82  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 199 | CHANGE_SECTION         |     | 180 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 199 | CHANGE_SECTION         |     | 143 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 200 | CHANGE_SECTION         |     | 487 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 201 | CHANGE_SECTION         |     | 210 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 202 | CHANGE_SECTION         |     | 528 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 203 | CHANGE_SECTION         |     | 89  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 203 | STOLEN_ITEM            |     |     | -  | BACKPACK     |    - |  - |  --: | --:| --: | --: | --: |
| 203 | CHANGE_SECTION         |     | 324 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 204 | DEATH                  |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 205 | CHANGE_SECTION         |     | 291 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 206 | CHANGE_SECTION         |     | 216 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 207 | CHANGE_SECTION         |     | 59  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 207 | CHANGE_SECTION         |     | 39  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 208 | CHANGE_SECTION         |     | 114 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 208 | CHANGE_SECTION         |     | 494 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 209 | CHANGE_SECTION         |     | 537 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 210 | CHANGE_SECTION         |     | 389 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 211 | MODIFY_SKILL           |     |     | -  |              |    - |  +1 |  --: | --:| --: | --: | --: |
| 211 | CHANGE_SECTION         |     | 118 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 212 | CHANGE_SECTION_IF_SKILL|     | 123 | -  |              |    - |  - |  --: | GEIST-UBER-MATERIE| --: | --: | --: |
| 212 | CHANGE_SECTION         |     | 524 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 213 | CHANGE_SECTION         |     | 70  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 213 | CHANGE_SECTION         |     | 346 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 214 | CHANGE_SECTION         |     | 256 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 214 | CHANGE_SECTION         |     | 115 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 215 | CHANGE_SECTION         |     | 298 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 215 | CHANGE_SECTION         |     | 189 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 215 | CHANGE_SECTION         |     | 510 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 216 | CHANGE_SECTION         |     | 530 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 216 | CHANGE_SECTION         |     | 255 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 217 | FIGHT                  |     | 511 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 218 | CHANGE_SECTION         |     | 148 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 219 | CHANGE_SECTION         |     | 449 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 219 | CHANGE_SECTION         |     | 369 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 220 | CHANGE_SECTION         |     | 66  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 220 | CHANGE_SECTION         |     | 518 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 221 | CHANGE_SECTION         |     | 42  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 221 | CHANGE_SECTION         |     | 241 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 222 | CHANGE_SECTION         |     | 381 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 222 | BROKEN_ITEM            |     |     | -  | DAGGER       |    - |  - |  --: | --:| --: | --: | --: |
| 223 | ROLL_RANDOM            |     |     | -  |              |    - |  - |  --: | --:| --: | --: | Wenn du  die  Kai-Disziplin Jagdbeherrschst, darfst du 2 Punkte zur ermittelten Zahl addieren. |
| 223 | CHANGE_SECTION_IF_RANDOM|    | 95  | -  |              |    - |  - |  --: | <3| --: | --: | --: |
| 223 | CHANGE_SECTION_IF_RANDOM|    | 522 | -  |              |    - |  - |  --: | =>4| --: | --: | --: |
| 224 | CHANGE_SECTION         |     | 547 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 225 | CHANGE_SECTION         |     | 280 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 225 | CHANGE_SECTION         |     | 350 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 226 | FIGHT                  |     | 407 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 226 | MODIFY_SKILL           |     |     | -  |              |    - | -3 |  --: | --:| --: | --: | --: |
| 227 | FIGHT                  |     | 132 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 227 | GET_ITEM               |     |     | -  | LAUMSPUR-POTION|    - |  - |  --: | --:| --: | --: | --: |
| 228 | ROLL_RANDOM            |     | 436 | -  |              |    - |  - |  --: | 0-4| --: | --: | --: |
| 228 | ROLL_RANDOM            |     | 12  | -  |              |    - |  - |  --: | 5-9| --: | --: | --: |
| 229 | GET_ITEM               |     |     | -  | KEY          |    - |  - |  --: | --:| --: | --: | --: |
| 229 | CHANGE_SECTION         |     | 310 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 230 | GET_ITEM               |     |     | -  | IRON_KEY     |    - |  - |  --: | --:| --: | --: | --: |
| 230 | CHANGE_SECTION         |     | 50  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 231 | CHANGE_SECTION_IF_SKILL|     | 391 | -  |              |    - |  - |GEIST_ÜBER_MATERIE | --:| --: | --: | --: |
| 231 | CHANGE_SECTION         |     | 177 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 232 | MODIFY_SKILL           |     |     | -  |              |    - | -3 |  --: | --:| --: | --: | --: |
| 232 | CHANGE_SECTION         |     | 387 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 233 | CHANGE_SECTION         |     | 496 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 234 | MODIFY_SKILL           |     |     | -  |              |    - | -3 |  --: | --:| --: | --: | --: |
| 234 | CHANGE_SECTION         |     | 453 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 235 | MODIFY_SKILL           |     |     | -  |              |    - | -2 |  --: | --:| --: | --: | --: |
| 235 | CHANGE_SECTION         |     | 31  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 236 | MODIFY_SKILL           |     |     | -  |              |    - |  - |  --: | --:| +2  | --: | --: |
| 236 | CHANGE_SECTION         |     | 472 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 237 | GET_ITEM               |     |     | -  | LAUMSPUR     |    - |  - |  --: | --:| --: | --: | --: |
| 237 | CHANGE_SECTION         |     | 116 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 237 | CHANGE_SECTION         |     | 86  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 238 | CHANGE_SECTION         |     | 322 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 239 | MODIFY_SKILL           |     |     | -  |              |    - | -4 |  --: | --:| --: | --: | --: |
| 239 | CHANGE_SECTION         |     | 146 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 240 | CHANGE_SECTION         |     | 40  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 240 | CHANGE_SECTION         |     | 498 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 241 | CHANGE_SECTION_IF_SKILL|     | 259 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 241 | CHANGE_SECTION         |     | 124 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 241 | CHANGE_SECTION         |     | 400 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 242 | CHANGE_SECTION_IF_ITEM |     | 544 | -  | FIRE_STONE   |    - |  - |  --: | --:| --: | --: | --: |
| 242 | CHANGE_SECTION         |     | 359 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 243 | CHANGE_SECTION         |     | 90  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 243 | MODIFY_SKILL           |     |     | -  |              |    - | -3 |  --: | --:| --: | --: |  Da du dich auf der Kutsche befindest, kannst du in diesem Fall die Kai-Disziplin der Jagd nicht anwenden.)|
| 244 | FIGHT                  |     | 31  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 244 | FIGHT                  |     | 193 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 245 | CHANGE_SECTION         |     | 490 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 245 | CHANGE_SECTION         |     | 140 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 2 | CHANGE_SECTION         |     | 381 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 222 | CHANGE_SECTION         |     | 381 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 222 | CHANGE_SECTION         |     | 381 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 249 | CHANGE_SECTION         | -   | 368 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 316 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |  8 |  --: | --:| --: | --: | --: |
| 316 | CHANGE_SECTION_IF_ITEM | -   | 271 | -  | VORDAKJUWEL  |    - |  - |  --: | --:| --: | --: | --: |
| 316 | CHANGE_SECTION         | -   | 200 | -  |            - |    - |  - |  --: | --:| --: | --: | --: |
| 364 | CHANGE_SECTION         | -   | 533 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 368 | CHANGE_SECTION         | -   | 112 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 384 | CHANGE_SECTION         | -   | 316 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 393 | CHANGE_SECTION_IF_SKILL | -   | 223 | -  | -            |    - |  - |  --: | --:| --: | --: | --: |
| 393 | CHANGE_SECTION         | -   | 412 | -  | -            |    - |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | BACKPACK     |   -2 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | HELMET       |   -2 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | DAGGER       |   -2 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | BATTLE_STAFF |   -2 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | SWORD        |   -3 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | AXE          |   -3 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | CHAIN_MAIL   |   -4 |  - |  --: | --:| --: | --: | --: |
| 414 | TAKE_ITEM              | -   | -   | -  | BROAD_SWORD  |   -4 |  - |  --: | --:| --: | --: | --: |
| 414 | CHANGE_SECTION         | -   | 145 | -  | -            |   -4 |  - |  --: | --:| --: | --: | --: |
| 420 | CHANGE_SECTION         | -   | 131 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 420 | CHANGE_SECTION         | -   | 393 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 522 | CHANGE_SECTION         | -   | 421 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 522 | CHANGE_SECTION         | -   | 347 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 522 | CHANGE_SECTION         | -   | 32  | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 533 | CHANGE_SECTION_IF_ITEM | -   | 384 | -  | GUILDPASS    |    - |  - |  --: | --:| --: | --: | --: |
| 533 | CHANGE_SECTION         | -   | 451 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 534 | Fight                  | x   | 171 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
|     |                        |     |     | -  |              |    - |  - |  --: | --:| --: | --: | --: |
































