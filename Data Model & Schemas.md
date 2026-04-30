_Owner: Dungeons N Droids Team | Last updated: 2026-04-30 | Status: Draft_

# Data Model & Schemas

## Purpose
Document ERD-level entities, migration strategy, and seed data.

## Entities
1. User (users Collection)
    - _id -> MongoDB ObjectId
    - user_id -> UUID string
    - username -> string (must be unique)
    - password_hash -> bcrypt hash
    - created_at -> datetime
    - _player_character_id -> ObjectId referencing a character from the `characters` collection

2. PlayerCharacter (characters collection)
    - _id -> MongoDB ObjectId
    - name -> string
    - race -> string
    - class -> string
    - level -> integer
    - exp -> integer
    - health -> integer
    - mana -> integer
    - str -> integer
    - int -> integer
    - dex -> integer
    - cha -> integer
    - wis -> integer
    - con -> integer
    - appearance -> embedded document (summary, pronouns, etc.)
    - equipment -> embedded document (weapon: <item dict>, armor: <item dict>)
    - inventory -> array of item dicts
    - quests -> array of quest dicts
    - section -> string
    - theme -> string (Medieval/Steampunk/Cyberpunk)
    - rooms_visited -> room_holder object
    - world_map -> array of room entries (room_id, x, y)
    - created_at -> datetime

3. Room (room collection)
    - _id -> MongoDB ObjectId
    - _room_identity -> string
    - description -> string (AI-generated)
    - visited -> bool
    - x -> integer
    - y -> integer
    - items -> array of item dicts
    - props -> array of prop dicts
    - _npc_id -> ObjectId reference to npcs collection
    - map_html -> string

4. NPC (npcs collection)
    - _id -> MongoDB ObjectId
    - name -> string (AI-generated)
    - description -> string (AI-generated)
    - race -> string
    - class -> string
    - level -> integer
    - health -> integer
    - mana -> integer
    - str -> integer
    - int -> integer
    - dex -> integer
    - inventory -> array
    - x_pos -> integer
    - y_pos -> integer
    - toughness -> integer (1-100)
    - friendliness -> integer (1-100)
    - conversations -> array of strings (provides dialogue history)
    - created_at -> datetime

5. Item (Currently embedded in Room and PlayerCharacter)
    - name -> string
    - type -> string (weapon, armor, accessory, consumable, junk, currecny, or tool)
    - rarity -> string (Common, Uncommon, Rare, Epic, or Legendary)
    - value -> integer (scales with `rarity`)
    - desc -> string
    - damage -> integer (1-20, only applicable to items with the `weapon` type)
    - armor -> integer (1-15, only applicable to items with the `armor` type)
    
6. Quest (Currently embedded in PlayerCharacter)
    - id -> UUID string
    - type -> string (defeat_enemies, obtain_item, or obtain_gold)
    - target -> integer (kill count or gold amount) or string (item name)
    - description -> string
    - quest_giver -> string (NPC name)
    - reward_description -> string
    - reward_xp -> integer
    - reward_gold -> integer
    - status -> `active` or `completed`
    - progress -> integer
    - rewarded -> boolean

## Relationships (ERD notes)
- Users hold id of PlayerCharacter for referencing the DB.
- PlayerCharacter holds id's of rooms for referencing the DB.
- Rooms hold id's of NPCs present in room for referencing the DB. 
- Items and Quests are embedded documents

## Migrations strategy
- Tool: TBD
- Rules: TBD

## Seed data
- TBD

