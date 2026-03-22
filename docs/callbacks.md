# Callbacks

This document describes the current event and callback flow used by the addon.

## Startup

### Host Addon

On initialization the main addon:

- Creates saved-variable storage
- Builds the host window
- Builds the minimap icon
- Registers slash commands
- Sets the current chat channel
- Sets the current game mode
- Sets the initial game stage

### Client Addon

On initialization the client addon:

- Creates client saved-variable storage
- Builds the client window
- Registers event and addon-message callbacks

## Host Game Flow

The main game button advances through a staged flow:

### `NewGame`

- Resets the game state
- Reads the gold amount entry
- Registers chat and roll listeners
- Announces the game in the selected chat channel
- Sends `CDG_NEW_GAME` to addon users

### `LastCall`

- Announces last call
- Starts a 10 second timer

### `StartRoll`

- Stops any active timer
- Verifies at least two players have joined
- Closes entry
- Opens roll collection
- Announces the correct `/roll` range

### `Status`

- Prints players who still need to roll

## Host Event Callbacks

### `CHAT_MSG_SYSTEM`

Handled by `RollCallback`.

- Parses Blizzard's roll output
- Verifies the roll range matches the active game
- Records the player's roll if that player joined the game
- Refreshes the roll status window
- Checks whether all rolls are complete

### Chat Channel Events

Handled by `ChatChannelCallback`.

The host listens to the selected channel event:

- `CHAT_MSG_RAID`
- `CHAT_MSG_RAID_LEADER`
- `CHAT_MSG_PARTY`
- `CHAT_MSG_PARTY_LEADER`
- `CHAT_MSG_GUILD`
- `CHAT_MSG_SAY`
- `CHAT_MSG_CHANNEL`

When a player sends `1` in the selected channel during the entry phase, the addon adds that player to the game.

### `PLAYER_LEAVING_WORLD`

Used to save frame state and leave the custom channel if one was joined by the addon.

## Game Resolution

When all rolls are complete:

- The addon evaluates the current game mode scoring
- Resolves any high or low tiebreakers by starting another roll phase when needed
- Calculates payout
- Announces the result
- Logs rankings
- Sends `CDG_END_GAME` to addon users
- Resets temporary game state

## Client Callbacks

### `CDG_NEW_GAME`

Handled by `NewGameCallback`.

- Stores the active game data
- Sets the correct roll range
- Auto-opens the client window if enabled
- Updates the client status text

### `CDG_END_GAME`

Handled by `GameResultsCallback`.

- Stores winner, loser, and payout
- Updates the client status text

### `CHAT_MSG_SYSTEM`

Handled by the client `RollCallback`.

- Watches for the local player's own roll
- If the current game is using guild or custom channel comms, rebroadcasts the roll through addon messages for other addon users

### `CDG_GUILD_ROLL`

Handled by `GuildRollCallback`.

- Receives rebroadcast roll text from another addon user
- Prints that roll locally as a system-style message for display

## Timers

### `TimedStart`

Called after the `LastCall` countdown.

- Moves the host to the final stage label
- Starts the rolling phase if rolls have not already started
