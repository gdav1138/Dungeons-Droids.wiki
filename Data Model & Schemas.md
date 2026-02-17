_Owner: TBD | Last updated: 2026-02-17 | Status: Draft_

# Data Model & Schemas

## Purpose
Document ERD-level entities, migration strategy, and seed data.

## Entities
1. User
    - _id
    - user_id
    - username
    - password_hash
    - created_at
    - _player_character_id

2. PlayerCharacter 
    - _id
    - name
    - race
    - class
    - level
    - exp
    - health
    - mana
    - str 
    - int
    - dex
    - cha 
    - wis
    - con 
    - appearance (summary, pronouns, etc.)
    - created_at
    - section
    - theme
    - rooms_visited
    - world_map
    - inventory

3. Room
    - _id
    - description
    - visited -> bool
    - map 
    - x:
    - y:
    - items -> array

4. NPC
    - _id
    - name
    - description
    - race
    - class
    - level
    - health
    - mana
    - str
    - int
    - dex
    - inventory -> array
    - x_pos:
    - y_pos:
    - toughness
    - friendliness
    - conversations -> array
    - created_at

## Relationships (ERD notes)
- Users hold id of PlayerCharacter for referencing the DB.
- PlayerCharacter holds id's of rooms for referencing the DB.
- Rooms hold id's of NPCs present in room for referencing the DB. 

## Migrations strategy
- Tool: TBD
- Rules: TBD

## Seed data
- TBD

