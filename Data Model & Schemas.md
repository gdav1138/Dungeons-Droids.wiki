_Owner: TBD | Last updated: 2026-01-29 | Status: Draft_

# Data Model & Schemas

## Purpose
Document ERD-level entities, migration strategy, and seed data.

## Entities
1. User
    - user_id
    - username
    - password_hash
    - _player_character_id
2. PlayerCharacter 
    - name
    - stats
    - level
    - health
3. Room
    - room_id
    - room_description
    - room_holder (coordinate system to keep track of what rooms are where)
4. NPC

## Relationships (ERD notes)
- NPCs share a space in the Room entity for now.

## Migrations strategy
- Tool: TBD
- Rules: TBD

## Seed data
- TBD

