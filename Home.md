Welcome to the sprint-play wiki!

User Stories – Imposter Game (MVP)
Epic 1: Game Room Management
US-01: Create Game Room

As a Host (Admin)
I want to create a game room
So that I can invite my team to play during standup.

Acceptance Criteria

Host can create a room

System generates a unique room code/link

Host becomes the admin of the room

US-02: Join Game Room

As a Player
I want to join a game room using a link or room code
So that I can participate in the game.

Acceptance Criteria

Player can enter room code

Player must enter a display name

Player list updates for all users

US-03: Minimum Player Validation

As a Host
I want the game to start only if at least 3 players join
So that the game rules are valid.

Acceptance Criteria

Start button disabled if players < 3

Error message shown if start attempted early

Epic 2: Game Configuration
US-04: Configure Game Settings

As a Host
I want to set game settings before starting
So that the game fits within standup time.

Acceptance Criteria

Host can set:

Number of rounds (min 2)

Time per round

Only host can edit settings

Epic 3: Game Play (Imposter Logic)
US-05: Start Game

As a Host
I want to start the game
So that all players begin at the same time.

Acceptance Criteria

Game status changes to “In Progress”

First round starts

All players receive game start event

US-06: Assign Imposter Role

As a System
I want to randomly select one player as the Imposter
So that the game is fair.

Acceptance Criteria

One player is selected per round

Role is secret

Role resets every round

US-07: Round Timer

As a Player
I want to see a countdown timer
So that I know how much time is left in the round.

Acceptance Criteria

Timer starts with round

Timer updates in real-time

Round ends automatically at zero

Epic 4: Rounds Management
US-08: Multiple Rounds

As a Host
I want the game to run for multiple rounds
So that everyone gets a chance to be the Imposter.

Acceptance Criteria

Round count increases correctly

Roles re-assigned each round

Game ends after final round

Epic 5: Game Completion
US-09: End Game

As a Player
I want to see that the game has ended
So that I know the session is complete.

Acceptance Criteria

Game status shows “Completed”

Option to restart or leave room

Technical User Stories (Backend-Focused)
US-10: Save Room Data

As a System
I want to store room and player data in SQL Server
So that the game state is persistent.

US-11: Real-Time Updates

As a System
I want to send live updates using SignalR
So that all players stay in sync.