_Owner: Dungeons N Droids Team | Last updated: 2026-04-30 | Status: Draft_

# API Spec

## Purpose
Define endpoints/contracts and provide example requests/responses.

## Base URL(s)
- Local Dev: http://127.0.0.1:500
- Prod: https://dungeonsndroids.com

## Authentication
- Session-based utilizing Flask's 'session' object
- Login required for game entry
- Passwords are hashed with bcrypt and stored in MongoDB

## Endpoints
### `GET /login`
- Purpose: Display the login/registration screen
- Auth: None required
- Response: Renders the login.html template and redirects to 'Get /' if already logged in.

### `POST /login`
- Purpose: Authenticate an existing user
- Request: Form data --> username (string) and password (string)
- Response: On success, sets up the session cookies and redirects to 'GET /'. On failure, will re-render the login.html 
with an error message. 

### `POST /register`
- Purpose: Create a new user account
- Request: Form data --> username (string) and password (string, w/ a minimum of 4 characters)
- Response: On success, sets up the session cookies and redirects to 'GET /'. On failure, will re-render the login.html 
with an error message. 

### `GET /logout`
- Purpose: Clear the current session and return to the login screen. 
- Response: Redirects to the 'GET /login'

### `GET /`
- Purpose: Load the game interface with the given game state
- Auth: Requires an active session, redirecting to `/login` if not authenticated.
- Response: Renders the gameloop.html with the game state's initial output, inventory, current room, items in the room,
and player stats. Will initialize/rehydrate game state from MongoDB.

### `POST /` 
- Purpose: Process a game command and return the updated game state
- Auth: Requires an active game session, will return a 401 response if not authenticated.
- Request: JSON

