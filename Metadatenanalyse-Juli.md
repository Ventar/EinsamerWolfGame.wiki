# Caption 1

| Abschnitt   |      Actions      | mandatory | targetSection | food | item| gold | endurance | abilty | value | strength | enemystrengh | remarks |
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
| 41  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 41 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |   |  !MINDLOCK |- |-2 |- |
| 41  | CHANGE_SECTION       | -   | 410 | -  |  |     |  -| | -|- |- |
| 42  | CHANGE_SECTION       | -   | 285 | -  |  |     |  -| | -|- |- |
| 42  | CHANGE_SECTION       | -   | 396 | -  |  |     |  -| | -|- |- |
| 43  | CHANGE_SECTION       | -   | 400 | -  |  |     |  -| | -|- |- |
| 44  | CHANGE_SECTION       | -   | 530 | -  |  |     |  -| | -|- |- |
| 44  | CHANGE_SECTION       | -   | 255 | -  |  |     |  -| | -|- |- |
| 45  | BATTLE     | x   |  | -  |  |     |  | | -||- |
| 45 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |   |   |- |2 |- |
| 45  | CHANGE_SECTION_IF_BATTLE_GOES_ROUNDS       | -   | 182 | -  |  |     |  -| | <=4|- |- |
| 45  | CHANGE_SECTION_IF_BATTLE_GOES_ROUNDS       | -   | 546 | -  |  |     |  -| | >=5|- |- |
| 46 | TAKE_ITEM              | -   | -   | -  | GOLD     |   3 |  - |  - |- |- |- |
| 46  | CHANGE_SECTION       | -   | 373 | -  |  |     |  -| | -|- |- |
| 47 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |  3 |   |- | |- |
| 47  | CHANGE_SECTION       | -   | 179 | -  |  |     |  -| | -|- |- |
| 48  | BATTLE     | x   |  | -  |  |     |  | | -||- |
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
| 60  | BATTLE     | x   |  | -  |  |     |  | | -||- |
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
| 95  | DEATH                  | -   | 368 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 112 | CHANGE_SECTION         | -   | 536 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 112 | CHANGE_SECTION         | -   | 420 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 131 | TAKE_ITEM              | -   | -   | -  | LAUMSPUR-POTION |    - |  - |  --: | --:| --: | --: | --: |
| 131 | TAKE_ITEM              | -   | -   | -  | CENERI-DRUID_ROBE |    - |  - |  --: | --:| --: |--: | --: |
| 145 | CHANGE_SECTION_IF_ITEM | -   | 364 | -  | GUILDPASS    |    - |  - |  --: | --:| --: | --: | --: |
| 145 | CHANGE_SECTION         | -   | 356 | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 171 | CHANGE_SECTION_AND_TAKE_ITEM  | -   | 465 | -  | Vordakjuwel  |    - |  - |  --: | --:| --: | --: | --: |
| 171 | CHANGE_SECTION         | -   | 3   | -  |              |    - |  - |  --: | --:| --: | --: | --: |
| 223 | ROLL_RANDOM            | -   | -   | -  | -            |    - |  - |  --: | --:| --: | --: |  Ermittle eine Zufallszahl. Wenn du die Kai-Disziplin Jagd beherrschst, darfst du 2 Punkte zur ermittelten Zahl addieren|
| 223 | CHANGE_SECTION_IF_RANDOM | -   | 95 | -  |              |    - |  - |  --: | <3 | --: | --: | --: |
| 223 | CHANGE_SECTION_IF_RANDOM | -   | 522 | -  |              |    - |  - |  --: | >=4 | --: | --: | --: |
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
































