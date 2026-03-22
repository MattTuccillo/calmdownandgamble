# Calm Down and Gamble

Calm Down and Gamble is a World of Warcraft gambling addon for running quick games in raid, party, guild, say, or a custom channel.

This repository is a maintained fork of the original addon, updated for WoW Midnight Patch 12.0.1.

Original author:
[Calm Down] US-Magtheridon - Gambling guild with a raiding problem.

## Supported Client

Retail WoW 12.0.1

## Features

- Host a gambling round from the main casino window
- Use raid, party, guild, say, or a custom chat channel
- Track rankings and bans in saved variables
- Show a lightweight client window for players using the addon
- Support multiple game modes:
  - HiLo
  - Inverse
  - Big2s
  - LilOnes
  - Yahtzee
  - Curling

## Slash Commands

- `/cdg`
  Toggle the addon window
- `/cdg help`
  Show command help
- `/cdg auto`
  Toggle automatic showing of the client window
- `/cdg stats`
  Print rankings to the current chat channel
- `/cdg ban <player>`
  Ban a player from entering games
- `/cdg unban <player>`
  Remove a ban
- `/cdg resetStats`
  Clear rankings
- `/cdg resetBans`
  Clear bans
- `/cdg join [channel]`
  Join the custom gambling channel
- `/cdg leave`
  Leave the custom gambling channel

## Repository Notes

- `CalmDownandGamble.lua` contains the main host/casino logic
- `CDGClient.lua` contains the client popup window logic
- `CDGGameModes.lua` defines the supported game modes
- `CDGCommon.lua` contains shared slash commands and minimap behavior
