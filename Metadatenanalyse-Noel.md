# Caption 1

| Abschnitt   |      Actions      | mandatory | targetSection | food | item| gold | endurance | ability |value | strength | remarks |
|-------------|:------------------| --: | --: | --:|   --:  |  --: |  -: |  -: |-: |-: | :- |
| 1  | CHANGE_SECTION             | -   | 392   | -  |   - |    - |  - |  - |- |- |- |
| 1  | CHANGE_SECTION             | -   | 497   | -  |   - |    - |  - |  - |- |- |- |
| 2  | CHANGE_SECTION             | -   | 434   | -  |   - |    - |  - |  - |- |- |- |
| 3  | CHANGE_SECTION_IF_ABILITY  | -   | 249  | -  |   - |    - |  - |  SEARCH_OF_CLUES|- |- |- |
| 3  | CHANGE_SECTION          | -   | 368   | -  |   - |    - |  - |  -|- |- |- |
| 4  | CHANGE_SECTION          | -   | 289   | -  |   - |    - |  - |  -|- |- |- |
| 4  | CHANGE_SECTION          | -   | 203   | -  |   - |    - |  - |  -|- |- |- |
| 5  | CHANGE_SECTION          | -   | 186   | -  |   - |    - |  - |  -|- |- |- |
| 6  | CHANGE_SECTION_IF_ABILITY  | -   | 326  | -  |   - |    - |  - |  SIXTH_SENSE|- |- |- |
| 6  | CHANGE_SECTION          | -   | 107   | -  |   - |    - |  - |  -|- |- |- |
| 6  | CHANGE_SECTION          | -   | 253   | -  |   - |    - |  - |  -|- |- |- |
| 7  | CHANGE_SECTION          | -   | 155   | -  |   - |    - |  - |  -|- |- |- |
| 8  | CHANGE_SECTION          | -   | 267   | -  |   - |    - |  - |  -|- |- |- |
| 8  | CHANGE_SECTION          | -   | 295   | -  |   - |    - |  - |  -|- |- |- |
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
| 18  | TAKE_DAMAGE         | -   |  | -  |  |     |  -3|  | -|- |- |
| 18  | CHANGE_SECTION_IF_ABILITY          | -   | 514 | -  |  |     |  -|  MIND_LOCK| -|- |- |
| 18  | CHANGE_SECTION         | -   | 226 | -  |  |     |  -| | -|- |- |
| 19  | TAKE_ITEM         | -   |  | -  |  SWORD|     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 307 | -  |  |     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 269 | -  |  |     |  -| | -|- |- |
| 19  | CHANGE_SECTION         | -   | 49 | -  |  |     |  -| | -|- |- |
| 20  | CHANGE_SECTION         | -   | 281 | -  |  |     |  -| | -|- |- |
| 21  | LOSE_STRENGTH      | x   |  | -  |  |     |  | | -|-1|- |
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


| 26  | TAKE_ITEM              | x  | -   | -  | BACKPACK   - |    - |  - |  - |- |- |- |
| 26  | MODIFY_ATTRIBUTE       | -   | -   | 2  |            - |    - |  - |  - |- |- |- |
| 26  | TAKE_ITEM              | -   | -   | -  | DAGGER       |    - |  - |  - |- |- |- |
| 26  | CHANGE_SECTION         | -   | 415 | -  |            - |    - |  - |  - |- |- |- |
| 35  | FIGHT                  | x   | 535 | -  |            - |    - |  - |  - |- |- |- |
| 77  | CHANGE_SECTION         | -   | 414 | -  |            - |    - |  - |  - |- |- |- |
| 77  | CHANGE_SECTION         | -   | 145 | -  |            - |    - |  - |  - |- |- |- |
| 145 | CHANGE_SECTION_IF_ITEM | -   | 364 | -  | GUILDPASS    |    - |  - |  - |- |- |- |
| 145 | CHANGE_SECTION         | -   | 356 | -  |              |    - |  - |  - |- |- |- |
| 316 | MODIFY_ATTRIBUTE       | x   |   - | -  |              |    - |  8 |  - |- |- |- |
| 316 | CHANGE_SECTION_IF_ITEM | -   | 271 | -  | VORDAKJUWEL  |    - |  - |  - |- |- |- |
| 316 | CHANGE_SECTION         | -   | 200 | -  |            - |    - |  - |  - |- |- |- |
| 364 | CHANGE_SECTION         | -   | 533 | -  |              |    - |  - |  - |- |- |- |
| 384 | CHANGE_SECTION         | -   | 316 | -  |              |    - |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | BACKPACK     |   -2 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | HELMET       |   -2 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | DAGGER       |   -2 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | BATTLE_STAFF |   -2 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | SWORD        |   -3 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | AXE          |   -3 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | CHAIN_MAIL   |   -4 |  - |  - |- |- |- |
| 414 | TAKE_ITEM              | -   | -   | -  | BROAD_SWORD  |   -4 |  - |  - |- |- |- |
| 414 | CHANGE_SECTION         | -   | 145 | -  | -            |   -4 |  - |  - |- |- |- |
| 533 | CHANGE_SECTION_IF_ITEM | -   | 384 | -  | GUILDPASS    |    - |  - |  - |- |- |- |
| 533 | CHANGE_SECTION         | -   | 451 | -  |              |    - |  - |  - |- |- |- |
 



