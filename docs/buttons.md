# Buttons

This document describes the current button layout and behavior used by the addon UI.

## Main Window

The main host window contains two groups of controls.

### Player Controls

These buttons are shown along the top of the main window:

- `Enter`
  Sends `1` to the currently selected chat channel to enter the active game.
- `Roll!`
  Runs `/roll` using the current game mode's roll range.
- `Payout`
  Opens trade with the winner, or fills in the trade money if the trade window is already open.

### Host Controls

These controls are shown below the player row:

- Gold amount entry
  Sets the wager or base value used when a new game starts.
- `NewGame` / `LastCall` / `StartRoll` / `Status`
  This is a single stage button whose label changes as the game advances.
  - `NewGame` creates a fresh game using the selected game mode and current gold amount.
  - `LastCall` announces the final call for entries and starts a 10 second countdown.
  - `StartRoll` immediately closes entry and begins the rolling phase.
  - `Status` prints which players still need to roll.
- Game mode button
  Cycles through the available game modes.
- Chat channel button
  Cycles through the available chat targets:
  - Raid
  - Party
  - Guild
  - Say
  - Custom channel
- `Reset`
  Stops the current game and clears the active state.

## Client Window

The client popup window contains three buttons:

- `Enter`
  Sends `1` to the active game channel.
- `Roll`
  Rolls the correct range for the active game.
- `Payout`
  Opens trade with the winner or fills the trade amount if trade is already open.

## Window Behavior

- Closing either window hides it and saves its position/state.
- Right-clicking the main host window switches to the client window.
- Right-clicking the client window switches back to the host window.
- The minimap icon toggles between the host and client windows.
