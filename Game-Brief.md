[See Concept Document](Concept-Document)

## Game Level Requirements

- **Minimum of 1 playable level:** A community park divided into multiple sections that players clean and unlock through progression.
- **Third-Person Controller:** Standard third-person view for navigating the park.
- **Collection Mechanics:** Players explore the park, pick up trash bags, and carry a limited number of items at a time.
- **Trash Disposal:** Players deposit collected trash into designated bins. Recyclable items can be sorted for bonus points.
- **Progression:** Completing the cleanup objectives in one section unlocks access to the next section of the park.
- **HUD:** Displays the number of trash items collected, remaining trash, and cleanup progress.
- **Audio:** Ambient park sounds, music playing from an in-world radio, and sound effects for picking up and disposing of trash.
- **Menus / End Scenes:** Main menu with Play and Quit options, and a results screen showing cleanup progress, total trash collected, and options to restart or quit.

## Game Objects (High-Level)

- **Trash Bags / Litter:** Collectible objects scattered throughout the park.
- **Trash / Recycling Bins:** Designated disposal points for collected items.
- **Player Character:** Third-person character who explores the park and collects trash.
- **Park Environment:** Grassy areas, walking paths, gardens, playgrounds, benches, fountains, and other environmental objects.
- **Gates / Barriers:** Control access to park sections and open when cleanup objectives are completed.
- **Audio Sources:** Ambient park sounds, an in-world radio playing background music, and pickup/disposal sound effects.
- **HUD / Progress System:** Displays collection counts, cleanup progress, and section completion.

## Game Controls

| Action | Input |
|---|---|
| **Movement** | WASD |
| **Camera** | Mouse movement |
| **Interact / Pick Up Trash** | E |
| **Pause / Menu** | ESC |

Controls should be simple and consistent, allowing players to move around the park, collect trash, and interact with disposal bins and other objects.

## Game Flow

### Scene Flow

| Scene | Purpose |
|---|---|
| **Start Screen** | Displays the game title and options to Play or Quit. |
| **Main Gameplay** | Provides the playable park environment where players explore, collect trash, and clean designated sections. |
| **End Screen** | Displays total trash collected, cleanup progress, and options to Restart or Quit. |

> **Note:** The project may use provided third-person controller assets, environment packages, or other starter resources. Any supplied components that are outside the scope of development should be documented separately.

### Gameplay Flow

1. **Start Game:** The player begins in the first section of the park and receives an introduction to the cleanup objective.
2. **Explore Park:** The player explores the environment to locate discarded trash and collectible items.
3. **Collect Trash:** The player picks up trash bags and carries a limited number of items at a time.
4. **Dispose of Trash:** The player brings collected items to designated bins. Sorting recyclable items correctly can award bonus points.
5. **Unlock New Areas:** Once the cleanup objective for a section is complete, the next section of the park becomes accessible.
6. **Complete Cleanup:** The player cleans all park sections and reaches the end screen, which displays cleanup results and provides options to restart or quit.