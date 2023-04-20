```mermaid
---
title: Character Data Model
---
  classDiagram
      direction LR
      class KaiSkill {
        <<Enumeration>>
        + HUNTING
        + SIXT_SENSE
        + TRACKING
        + HEALING
        + ARMORY_DAGGER
        + ARMORY_SPEAR
        + ARMORY_MACE
        + ARMORY_SHORT_SWORD
        + ARMORY_WARHAMMER
        + ARMORY_SWORD
        + ARMORY_AXE
        + ARMORY_BATTLE_STAFF
        + ARMORY_BROAD_SWORD
        + MENTAL_DEFENCE
        + METAL_ATTACK
        + ANIMAL_UNDERSTANDING
        + TELEKINESIS
      }
      class Weapon {
        <<Enumeration>>
        + DAGGER
        + SPEAR
        + MACE
        + SHORT_SWORD
        + WARHAMMER
        + SWORD
        + AXE
        + BATTLE_STAFF
        + BROAD_SWORD
      }
      class Item {
        <<Enumeration>>
        + HEALTH_POTION
      }
      class SpecialItem {
        <<Enumeration>>
        + HELMET
        + CHAIN_MAIL
      }
      class Character {
        - skills : List&lt;KaiSkill&gt;
        - weaponOne : Weapon 
        - WeaponTwo : Weapon 
        - hasBackpack : Boolean
        - backpack : List&lt;Item&gt;
        - specialItems : List&lt;SpecialItem&gt;
        - food : int
        - gold : int
        - combatStrength : int
        - endurance : int
        - section : int // note            
        + addSkill(KaiSkill)
        + setWeaponOne(Weapon)
        + setWeaponTwo(Weapon)
        + removeBackpack()
        + addBackpack()
        + addItemToBackpack(Item)
        + removeItemFromBackpack(Item)
        + hasItem(Item)
        + addSpecialItem(SpecialItem)
        + removeSpecialItem(RemoveItem)
        + hasSpecialItem(Item)
        + addGold(int)
        + removeGold(int)
        + getGold(): int
        + addFood(int)
        + removeFood(int)
        + getFood(): int
        + getCombatStrength() : int
        + setCombatStrength(int) 
        + getEndurance() : int
        + setEndurance(int) 
        + setSection(int) 
        + getSection() : int 
      }
      
      Character --> "1.." KaiSkill : has
      Character --> "0..2" Weapon : uses
      Character --> "*" Item : has
      Character --> "*" SpecialItem : has
      Character .. Enemy : fight

      class Enemy {
        - name : String
        - combatStrength : int
        - endurance : int
        + getName() : String
        + setName(String) 
        + getCombatStrength() : int
        + setCombatStrength(int) 
        + getEndurance() : int
        + setEndurance(int) 
      }

```

```mermaid
---
title: Services
---
  classDiagram
      class UI {
         + render(Section)
         + waitForUserInput() : String
      }

      UI --> Section : renders

      class GameEngine {
          - ui: UI
          - diceService : DiceService
          - battleService : BattleService
          - characterService : CharacterService 
      }

      GameEngine --> UI : uses
      GameEngine --o DiceService : creates
      GameEngine --o DiceService : creates
      GameEngine --o BattleService : creates
      GameEngine --o SectionService : creates
      GameEngine --o CharacterService : creates

      class DiceService {
        + generate() : int
      }

      class CharacterService {
        + saveCharacter(Character)
        + listCharacter()
        + loadCharacter(String)
      }

      class BattleService {
        - DiceService diceService
        - calculateBattleQuotient(Character, Enemy)
        + executeBattleRound(Character, Enemy)
      }

      BattleService --> DiceService : uses

      class SectionService {
         + loadBook()
         + getSection(int) : Section
         + getStartSection()
         + getProlog()
      }

      SectionService --> "1..*" Section : manages      

      class Section {
         - number : int
         - text : String
         - image : String
         - modifications : List&lt;Modification&gt;
         - actions : List&lt;Action&gt;
      }

      class ActionType {
         <<Enumeration>>
         + CHANGE_SECTION
         + TAKE_WEAPON
         + TAKE_FOOD 
         + TAKE_BACKPACK
         + USE_KAI_SKILL_CHANGE_SECTION
         + ...
      }

      class Action {
        <<Interface>>
        + getType() : ActionType
        + changeSection(): Boolean
        + apply(Character)
        + getTargetSection(): int
      }

      Section --> "1..*" Action: has
      Action --> "1" ActionType : has


     ChangeSectionAction ..|> Action : implements
     TakeWeaponAction ..|> Action : implements
     TakeFoodAction ..|> Action : implements
     TakeBackpackAction ..|> Action : implements
     UseKaiSkillChangeSectionAction ..|> Action : implements


```