# Commands Panel Guide

The Bot Commands Panel allows players to issue orders and adjust behavior settings for bot-controlled forces during gameplay.

---

## Quick Reference

| Button | Function | Sub-options |
|--------|----------|-------------|
| Pause/Continue | Toggle bot actions on/off | None |
| Maneuver | Apply tactical presets | 12 maneuvers -> Bot selection |
| Set Behavior | Switch to saved profile | Saved behaviors -> Bot selection |
| Retreat | Order retreat direction | 6 directions -> Bot selection |
| Priority Target | Focus fire on unit | Enemy units -> Bot selection |
| Ignore Target | Avoid targeting unit | Enemy units -> Bot selection |
| Request Victory | End the game | None (contextual) |

---

## Menu Navigation

Most buttons use a two-level menu structure:

```
Button -> Option -> Bot Name
```

**Example:** To order an Alpha Strike maneuver:
1. Click **Maneuver**
2. Select **Alpha Strike**
3. Select **Princess_Bot** (or whichever bot should receive the order)

---

## Button Reference

### Pause/Continue Game

Pauses or resumes bot actions.

- **Type:** Toggle button (no sub-menu)
- **Availability:** Only available when no human players have live units remaining
- **Hotkey:** Space bar (in some contexts)

---

### Maneuver

Applies preset tactical behavior adjustments to modify how the bot fights.

| Maneuver | Settings Applied | Use Case |
|----------|------------------|----------|
| **Alpha Strike** | Aggression=10, Bravery=10, Avoidance=5 | All-out assault |
| **No Prisoners** | Clears ignored targets, blood feud vs all enemies | Won't hold fire on retreating units |
| **Stay At Range** | Bravery=8, Aggression=3, Avoidance=7 | Keep distance from enemies |
| **Disperse** | Herd Mentality=0 | Scatter units, reduce concentrated fire |
| **Tight Formation** | Herd Mentality=9 | Maximize unit cohesion |
| **Loose Formation** | Herd Mentality=3 | Balance flexibility and coordination |
| **Hold the Line** | Aggression=10, Bravery=4, Avoidance=2, Caution=7 | Aggressive defense |
| **Double Time March** | Avoidance=2, Caution=2 | Quick movement, minimal piloting concern |
| **Final Glory** | Aggression=10, Bravery=10, Avoidance=0, Caution=6 | Reckless charge |
| **Fall Back** | Aggression=3, Bravery=3, Avoidance=8, Caution=7 | Cautious retreat |
| **Evasive Action** | Aggression=6, Bravery=3, Avoidance=10, Caution=2 | Maximize evasion |
| **Careful Aim** | Aggression=3, Bravery=8, Avoidance=6, Caution=7 | Controlled, careful engagement |

**Menu Structure:**
```
[Maneuver] -> [Alpha Strike]    -> [Bot_Name]
           -> [No Prisoners]    -> [Bot_Name]
           -> [Stay At Range]   -> [Bot_Name]
           -> ... (12 options)
```

---

### Set Behavior

Switches the bot to a saved behavior profile. Behaviors are pre-configured combinations of all bot parameters.

**Menu Structure:**
```
[Set Behavior] -> [DEFAULT] -> [Bot_Name]
               -> [ESCAPE]  -> [Bot_Name]
               -> [Custom]  -> [Bot_Name]
               -> ... (all saved behaviors)
```

---

### Retreat

Orders the bot to retreat toward a map edge.

| Direction | Effect |
|-----------|--------|
| **North** | Retreat toward north edge |
| **South** | Retreat toward south edge |
| **East** | Retreat toward east edge |
| **West** | Retreat toward west edge |
| **Nearest Edge** | Retreat toward closest edge to each unit |
| **None** | Cancel retreat order |

**Menu Structure:**
```
[Retreat] -> [North]        -> [Bot_Name]
          -> [South]        -> [Bot_Name]
          -> [East]         -> [Bot_Name]
          -> [West]         -> [Bot_Name]
          -> [Nearest Edge] -> [Bot_Name]
          -> [None]         -> [Bot_Name]
```

---

### Priority Target

Designates an enemy unit for the bot to prioritize attacking.

**Menu Structure:**
```
[Priority Target] -> [ID:1 Atlas AS7-D]       -> [Bot_Name]
                  -> [ID:2 Hunchback HBK-4G]  -> [Bot_Name]
                  -> ... (all enemy units)
```

---

### Ignore Target

Designates an enemy unit for the bot to ignore (will not attack).

**Menu Structure:**
```
[Ignore Target] -> [ID:1 Atlas AS7-D]       -> [Bot_Name]
                -> [ID:2 Hunchback HBK-4G]  -> [Bot_Name]
                -> ... (all enemy units)
```

---

### Request Victory (Misc Button)

Declares the game over. This contextual button appears when needed.

- **Use Case:** When the bot cannot continue or the game has reached an end state
- **Type:** Single action (no sub-menu)

---

## Team Interactions

### Who Can You Command?

**Regular Players:**
- Can command any bot that is NOT an enemy (allied bots or your own bots)
- Cannot command enemy bots

**Game Masters:**
- Can command ALL bots in the game, regardless of team

### Target Selection (Priority/Ignore)

For Priority Target and Ignore Target commands:
- Only enemy units appear in the menu
- Select the enemy unit first, then choose which of YOUR bots receives the order

**Example:** If you have 2 allied bots (Bot_A, Bot_B) and there's an enemy Atlas:
1. Click **Priority Target**
2. Select **ID:5 Atlas AS7-D**
3. Choose **Bot_A** or **Bot_B** to receive the priority order

### Team Permissions Summary

| Your Role | Allied Bots | Enemy Bots | Enemy Units |
|-----------|-------------|------------|-------------|
| Player | Can command | Cannot command | Can set as priority/ignore targets |
| Game Master | Can command | Can command | Can set as priority/ignore for any bot |

---

## Usage Tips

- Commands take effect immediately
- Multiple commands can be combined (e.g., set Tight Formation + retreat North)
- Each command requires selecting which bot receives the order
- Buttons are disabled while in the game lobby; they become active once the game starts

---

## Bot Parameters Explained

The maneuver presets adjust these underlying bot behavior values:

| Parameter | Range | Description |
|-----------|-------|-------------|
| **Aggression** | 0-10 | How aggressively the bot engages enemies |
| **Bravery** | 0-10 | Willingness to take risks and engage stronger opponents |
| **Avoidance** | 0-10 | Priority on avoiding damage vs dealing damage |
| **Herd Mentality** | 0-10 | How much units stick together as a group |
| **Caution** | 0-10 | Concern for piloting skill rolls and fall risk |

Higher values mean more of that behavior. For example:
- Aggression=10 means maximum aggression
- Avoidance=0 means no attempt to avoid damage

---

## Additional Chat Commands

Beyond the Bot Commands Panel buttons, Princess bots support additional commands via chat. These provide more advanced control options.

### Command Syntax

```
BotName: abbreviation : arguments
```

**Example:** `Princess: ig : 5` (ignore unit ID 5)

### Artillery Commands

For off-board artillery control, see the dedicated **[Bot Artillery Control Guide](bot-artillery-tutorial.md)**.

Artillery fire orders include:
- **Cease Fire** (HALT) - Stop all artillery
- **Free Fire** (AUTO) - Resume AI control
- **Adjust Fire** (SINGLE) - Single ranging shot
- **Fire for Effect** (VOLLEY) - All units fire once
- **Fixed Barrage** (BARRAGE) - Sustained fire

**Quick Example:**
```
Princess: ar : VOLLEY SMOKE 0815-0816-0817
```

---

### Ignore Commands

| Command | Abbreviation | Description | Example |
|---------|--------------|-------------|---------|
| Ignore Player | `ip` | Ignore all units from a player | `Princess: ip : PlayerName` |
| Ignore Turrets | `it` | Ignore all turrets | `Princess: it` |
| Clear Ignored | `cl` | Reset ignore list | `Princess: cl` |

---

### Waypoint Commands

Control bot movement paths with waypoints.

| Command | Abbreviation | Description | Example |
|---------|--------------|-------------|---------|
| Add Waypoint | `aw` | Add waypoint for unit | `Princess: aw : unitId hexX hexY` |
| Remove Waypoint | `rw` | Remove waypoint | `Princess: rw : unitId hexX hexY` |
| Clear Waypoints | `cw` | Clear unit's waypoints | `Princess: cw : unitId` |
| Clear All Waypoints | `nw` | Clear all waypoints | `Princess: nw` |
| Set Waypoints | `sw` | Set waypoints for unit | `Princess: sw : unitId hex1-hex2-hex3` |

---

### Targeting Commands

| Command | Abbreviation | Description | Example |
|---------|--------------|-------------|---------|
| Priority Target | `pr` | Prioritize attacking unit | `Princess: pr : 5` |
| Ignore Target | `ig` | Don't attack unit | `Princess: ig : 5` |
| Target Ground | `ta` | Target hex for area fire | `Princess: ta : 0815` |
| Blood Feud | `bf` | Mark player as dishonorable | `Princess: bf : PlayerID` |

---

### Behavior Commands

| Command | Abbreviation | Description | Example |
|---------|--------------|-------------|---------|
| Set Behavior | `be` | Switch behavior profile | `Princess: be : DEFAULT` |
| Show Behavior | `sh` | Display current settings | `Princess: sh` |
| Aggression | `ag` | Set aggression (0-10) | `Princess: ag : 8` |
| Bravery | `br` | Set bravery (0-10) | `Princess: br : 6` |
| Caution | `ca` | Set caution (0-10) | `Princess: ca : 5` |
| Avoidance | `av` | Set avoidance (0-10) | `Princess: av : 7` |
| Herding | `he` | Set herd mentality (0-10) | `Princess: he : 4` |
| Flee | `fl` | Set retreat edge (0-5) | `Princess: fl : 0` |

**Retreat Edge Values:**
- 0 = North
- 1 = South
- 2 = West
- 3 = East
- 4 = Nearest
- 5 = None

---

### Utility Commands

| Command | Abbreviation | Description |
|---------|--------------|-------------|
| List Commands | `li` | Show all available commands |
| Show Dishonored | `di` | Show blood feud list |

---

## Complete Chat Command Reference

| Abbreviation | Full Command | Purpose |
|--------------|--------------|---------|
| `ag` | aggression | Set aggression level |
| `ar` | artillery | Control off-board artillery |
| `av` | avoid | Set avoidance level |
| `aw` | add-waypoint | Add movement waypoint |
| `be` | behavior | Switch behavior profile |
| `bf` | blood-feud | Mark enemy as dishonorable |
| `br` | bravery | Set bravery level |
| `ca` | caution | Set caution level |
| `cl` | clear-ignored-targets | Clear ignore list |
| `cw` | clear-waypoints | Clear unit's waypoints |
| `di` | show-dishonored | Show blood feud list |
| `fl` | flee | Set retreat direction |
| `he` | herding | Set herd mentality |
| `ig` | ignore-target | Ignore specific unit |
| `ip` | ignore-player | Ignore player's units |
| `it` | ignore-turrets | Ignore all turrets |
| `li` | list-commands | List available commands |
| `nw` | clear-all-waypoints | Clear all waypoints |
| `pr` | prioritize | Prioritize target |
| `rw` | remove-waypoint | Remove waypoint |
| `sh` | show-behavior | Show current settings |
| `sw` | set-waypoints | Set unit waypoints |
| `ta` | target | Target ground hex |
