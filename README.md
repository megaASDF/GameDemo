# First-Person Sci-Fi Extraction Shooter (Vertical Slice)

Client gameplay prototype built in Unreal Engine 5 (Blueprints).

## Links
- **Gameplay Demo Video:** [https://youtu.be/N8fKqys54CQ]
- **Playable Build (.zip):** [https://drive.google.com/file/d/1WTYqUtPd-xdSOehjkVols9KU8L_MkN89/view?usp=sharing]

## Architecture & Implemented Systems
- **Character & Movement States:** Implemented grounded, sprint, crouch, and traversal states with smooth state transitions and input buffering.
- **Combat & Weapon Handling:** Built line-trace shooting, recoil recovery, ammo tracking, reload states, and hit detection feedback.
- **Loot & Extraction Loop:** Created interactive world pickups, inventory slot updates, and timed extraction zone triggers with win/loss state handling.
- **UI/HUD Synchronization:** Connected UMG widgets (health, ammo, interaction prompts, extraction timer, and menus) directly to player and inventory state events.
- **State Validation:** Tested interconnected player, weapon, and inventory transitions to resolve edge-case bugs (e.g., reloading while looting or exiting extraction zones).

## Repository Contents
- `Config/` — Engine, input mappings, and gameplay tag configurations
- `SKGSFExample.uproject` — Project descriptor
*(Binary assets and `Content/` are excluded from Git tracking due to file size; see the gameplay video and packaged build links above.)*