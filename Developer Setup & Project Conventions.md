_Owner: Dungeons N Droids Team | Last updated: 2026-04-30 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Python 3.10+
- Flask
- MongoDB
- Anthropic API key
- .env with URI for MongoDB and other environment variables

## Clone and setup
```bash
git clone https://github.com/gdav1138/Dungeons-Droids.git
cd Dungeons-Droids
python -m venv .venv
source .venv/bin/activate # Linux
# .venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

## Environment variables
- Create a .env file in the project root folder
    - URI = <MongoDB Atlas connection string>
    - ANTHROPIC_API_KEY = <API Key>

## Run locally
```bash
python application.py
```

Once complete, open browser to http://127.0.0.1:5000 and create an account to begin!

## Deployment
The application can be deployed in any way you see fit. Currently, ours is deployed on AWS Elastic Beanstalk.

## Repo layout (conventions)
- `/application.py`: Flask entry point --> routes, session management, login/register
- `/hello.py`: Core game state logic, handles section routing and character creation
- `/main_loop.py`: Gameplay command loop
- `/humanoid.py`: Parent Humanoid class w/ PlayerCharacter and NPC subclasses
- `/player_character.py`: Legacy file, pending removal
- `/npc.py`: Legacy file, pending removal
- `/room.py`: Dungeon layout, holds the Room class, provides navigation functions and generates the minimap
- `/map_generator.py`: Map rendering using Pillow-based image generation
- `/ai_layout.py`: Room layout planner utilizing AI
- `/item.py`: AI item generation w/ a default item creation if AI items don't validate
- `/quests.py`: Quest system
- `/xp.py`: XP award function to assist in rewarding the player and leveling up
- `/open_ai_api.py`: AI API wrapper responsible for the call_ai() function
- `/user_db.py`: User account creation, authentication, and session lookup. Utilizes bcrypt and basic CRUD
- `/all_global_vars.py`: In-memory session state container housing per-user game variables
- `/game_version.py`: Game name, versioning, and build date
- `/theme.py`: Theme selector
- `/debug_coords.py`: Debugging room grid placement

## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.

