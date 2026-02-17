_Owner: D&D Team | Last updated: 2026-02-17 | Status: Draft_

# Requirements & Scope

Below is a snapshot of the requirements for the project, along with key user stories and features to implement in this given term. For a full deep dive of the requirements, see the footer for the provided requirements document. 

## Condensed requirements
### Functional requirements
1. Structured text commands with AI-assisted dialogue
    - Players will be able to use language commands rather than dealing with fixed dialogue trees. 
    - Core commands available for movement (north/south/east/west), look, talk, fight, inventory, and restart. 
    - Commands are executed via the user, while AI is used to generate narrative aspects. 
2. AI driven generation
    - AI generates rooms, NPCs, dialogue, puzzles and combat narration.
    - Seeded generation and state storage ensures consistent playthroughs.
    - AI provider abstraction via call_ai().
3. Core RPG Systems
    - Character system
        - Hit points, experience, level and stats.
    - Inventory system
        - Rarity-based item system
        - Deterministic room-based loot
        - Pickup/drop persistence 
        - Visual indicator for item rarity via rendered map
4. Persistent Game State
    - Player character and world state is stored for return visits via MongoDB.
    - World state is rehydrated per session to support continued playthroughs. 

### Non-functional requirements (metrics)
- Responsiveness: 
    - Targeting a response time of 3 to 4 seconds per command, less if not prompting AI. 
- Reliability: 
    - Reliably return to previously unfinished adventures.
    - Retention of data per turn to avoid loss of progress should a crash occur. 
- Scale / projected users:
    - Ideally designed for a small userbase, with options to expand if necessary. 
- Security baseline:
    - User accounts necessary for storage of characters.
    - Passwords encrypted.

## Key user stories
- As a player, I want to converse with NPCs using normal language to make conversations feel real and natural. 
- As a player, I want a new story with new NPCs, rooms, and items on each new playthrough.
- As a player, I want to be able to return to my adventure when I am unable to complete a playthrough in one sitting. 

## Scope
### In-scope (this term)
- Single-Player implementation only
- AI-generated dialogue, room descriptions, and themes (selectable if possible)
- Core mechanics:
    - Movement
    - NPC interaction (conversations/fighting/trading)
    - Inventory management
    - Basic combat
    - End game loop

### Out-of-scope
- Large Scale deployment w/ large userbase
- Multiplayer support

## Project risks (high-level)
- Risk: TBD → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)

