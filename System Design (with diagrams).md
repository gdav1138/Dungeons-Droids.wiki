_Owner: D&D Team | Last updated: 2026-01-29 | Status: Draft_

# System Design (with diagrams)

Below is a high-level overview of the Dungeons & Droids project, including main components and how they communicate as well as how data flows through the system. For a full breakdown of this system design, see the footer for the relevant document. 

## Big picture
### Components
- Client/UI:
  - Web-based user interface (HTML and JavaScript)
  - Displays text output and map
  - Place for user to enter commands to interact with the game
- API/service(s):
  - Flask backend
  - OpenAI API Content
    - NPCs
    - Rooms
    - Maps
- Data store(s):
  - MongoDB (Utilizing 'Documents')
  - Stores persistent game variables:
    - Characters
    - Rooms
    - NPCs
  - Documents utilize dynamically generated ID's to assist w/ referencing other docs as needed.
  - Game world state, including rooms, NPCs, and maps, are maintained in memory per user session and rehydrated on game restart. 
- External dependencies:
  - OpenAI & MongoDB: Will require an internet connection to make the required API calls 

### Data flow
1. Player Input
  - Player can enter a command via text in the UI (move north, talk, etc.)
2. Process Command
  - UI will send the command to the backend for processing
  - The backend will parse the command and identify the next action to take (with errors for possible invalid commands if necessary)
3. State Callback
  - The backend will retrieve the necessary state given the relevant action. For example, when going into the player's inventory, the backend will retrieve the given items from the database of what is currently stored for that player in that given session. 
4. AI Generation
  - AI is invoked only when content is first encountered. For example, exploring a new room that the player has not entered before. 
  - Once generated, the content is returned in a structured JSON format for storage
5. Save State
  - After generation and resolution of the action, update the state of the session with any new relevant data. 
6. Output Results
  - The backend will then send the properly structured response to the frontend for output of the resulting action taken. 
  - Loop begins anew. 

## Diagram
```mermaid
flowchart LR
  User -->|Text Command| UI
  UI -->|HTTP Request| Backend
  Backend -->|Query / Update| MongoDB
  Backend -->|Generate Content| OpenAI
  OpenAI -->|Generated Content| Backend
  Backend -->|Output Results| UI
```

## Key assumptions
- Each session is single-player only
- AI-generated content is restricted only by the parameters in place, such as seeds, prompts, and relevant stored data. 
- World state persistence is session based.

## Notes for diagrams, images, and rich docs
- Above diagram is simplified for the purpose of this wiki. Refer to the design document in the footer for a more technical diagram under the "System Architecture" header.
