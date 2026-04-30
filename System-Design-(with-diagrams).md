_Owner: Dungeons N Droids Team | Last updated: 2026-04-30 | Status: Draft_

# System Design (with diagrams)

Below is a high-level overview of the Dungeons & Droids project, including main components and how they communicate as well as how data flows through the system. For a full breakdown of this system design, see the footer for the relevant document. 

## Big picture
### Components
- Client/UI:
  - Web-based user interface (HTML, CSS, and JavaScript)
    - Displays text input/output, inventory panel, stats panel and room name
  - Pillow-based map rendering
    - Displays a top-down map and a minimap ASCII renderer showing the dungeon grid
    - Highlights items, props, and NPCs
  - Place for user to enter commands to interact with the game
- API/service(s):
  - Flask backend
  - Anthropic Claude API (claude-haiku-4-5-20251001)
    - NPC generation (names, descriptions, dialogue, combat narration)
    - Room description generation
    - Map layout
    - Item generation (creates 1-3 items per room fitting the theme of the current run)
    - NPC negotiation and pass/block decisions
- Data store(s):
  - MongoDB Atlas (Utilizing 'Documents')
  - Stores persistent game variables via 'Collections':
    - Characters - Full player character state, including stats, inventory, equipment, quests, rooms visited and world map
    - Rooms - Room descriptions, items present in the room, and NPCs in the room
    - NPCs - NPC attributes, conversation history, and position in the dungeon map.
    - Users - account credentials and the character belonging to said account. 
  - Documents utilize dynamically generated ID's to assist w/ referencing other docs as needed. (See Data Model & Schemas)
  - Game world state, including rooms, NPCs, and maps, are maintained in memory per user session and rehydrated on game restart. 
- External dependencies:
  - Anthropic API & MongoDB: Will require an internet connection to make the required API calls 
  - bcrypt: Password hashing for user authentication
  - Pillow (PIL): Room map image generation
  - python-dotenv: Environment variables (API keys)
  
## State Management
- Game flow managed by section-based state assignment. Section's are setup in the following order:
  - Starting --> Initialize game and either start anew or load saved PlayerCharacter from the MongoDB.
    - If new: 
    - GetPlayerTheme --> Choose a world theme from medieval, steampunk, or cyberpunk.
    - GetPlayerName --> If new player, begin with assigning name
    - GetPlayerPronouns --> Setup pronouns for descriptions or skip
    - GetPlayerAppearance --> Setup more descriptions of character
    - ConfirmPlayerStats --> Assign stat points to character and confirm
  - MainGameLoop --> Main gameplay loop, houses all interactions from moving to say commands.
  - Restart --> Allows user to start a new game with a new character, beginning at the top of the game flow.

### Data flow
1. Player Input
  - Player can enter a command via text in the UI (move north, talk, etc.)
  - Player can also press the movement buttons and the restart button to input movement commands and the restart command. 
2. Process Command
  - UI will send the command to the backend for processing
  - The backend will parse the command and identify the next action to take (with errors for possible invalid commands if necessary)
3. State Callback
  - The backend will retrieve the necessary state given the relevant action. For example, when going into the player's inventory, the backend will retrieve the given items from the database of what is currently stored for that player in that given session. 
4. AI Generation
  - AI is invoked only when content is first encountered. For example, exploring a new room that the player has not entered before. 
  - Once generated, the content is returned in a structured JSON format for storage. 
5. Save State
  - After generation and resolution of the action, update the state of the session with any new relevant data. 
6. Output Results
  - The backend will then send the properly structured response to the frontend for output of the resulting action taken. 
  - Loop begins anew. 

## Diagram
```mermaid
flowchart LR
  User -->|Text Command| UI
  UI -->|HTTP Request| Flask Backend
  Flask Backend -->|Query / Update| MongoDB
  Flask Backend -->|Generate Content| Anthropic Claude API
  Flask Backend -->|Pillow| Room Map Image
  Anthropic Claude API -->|Generated Content| Backend
  Backend -->|Output Results| UI
  Room Map Image -->| UI
```

## Key assumptions
- Each session is single-player only
- AI-generated content is restricted only by the parameters in place, such as seeds, prompts, and relevant stored data. 
- World state persistence is session based.

## Notes for diagrams, images, and rich docs
- Above diagram is simplified for the purpose of this wiki. Refer to the design document in the footer for a more technical diagram under the "System Architecture" header.
