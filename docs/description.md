# Calm Down and Gamble

Calm Down and Gamble is a WoW addon for running gambling games through chat with a lightweight host window and client popup.

## Game Modes

The addon currently supports these game modes:

### HiLo

Highest roll wins. Lowest roll pays the difference between the two rolls.

### Inverse

Lowest roll wins. Highest roll pays the difference between the two rolls.

### Big2s

Players roll from 1 to 2. The gold amount is the wager.

### LilOnes

Players roll from 1 to 2, but the low roll wins. The gold amount is the wager.

### Yahtzee

Players roll a five-digit number and are scored based on duplicate digits and hand quality.

### Curling

Players roll toward a hidden target number. The closest roll wins.

## Main Window

The main casino window lets the host:

- Set the gold amount
- Change game mode
- Change chat channel
- Start a game
- Send last call
- Start rolls
- Show status
- Reset the current game
- Roll or enter from the host client
- Open trade for payout

## Client Window

The client window can:

- Enter the current game
- Roll the correct range
- Open trade with the winner after results are announced

## Slash Commands

Current supported commands:

- `/cdg`
- `/cdg help`
- `/cdg auto`
- `/cdg stats`
- `/cdg ban <player>`
- `/cdg unban <player>`
- `/cdg resetStats`
- `/cdg resetBans`
- `/cdg join [channel]`
- `/cdg leave`

## Source Layout

- `CalmDownandGamble.lua` handles the host game flow
- `CDGClient.lua` handles the client popup and helper actions
- `CDGGameModes.lua` defines game rules and payouts
- `CDGCommon.lua` contains shared helpers and slash commands
