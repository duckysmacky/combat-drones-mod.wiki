# Server Setup

## Requirements

- Minecraft **1.12.2** with Forge **14.23.5.2860**
- [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib) for 1.12.2 (**3.0.31**) on clients only. It
  renders the models; a dedicated server doesn't need it.

Drop `combat_drones-<version>.jar` into the server's `mods/` folder. Every player needs the same jar, plus
GeckoLib.

## Config

All balance settings are in `config/combat_drones.toml`. Nothing is hardcoded.

- `/combat_drones config_reload` (op) reloads the file in game.
- `/combat_drones reload_client_config` reloads a player's own client options.

### Useful sections

- Shot-down and EMPed behaviour is set per vehicle kind in `[state.shot_down]` and `[state.emped]`.
- The counter-drone gear has its own sections: `[pilot_detector]`, `[emp_station]`, `[emp_blast]`, `[emp_gun]`,
  `[stinger]`. There, `onContact` (`disable` or `destroy`) decides what an EMP does, and `spares` (`none`, `owner`
  or `team`) whose vehicles it leaves alone.
- Runway takeoff is tuned in `[runways]`.
- Drones fly through the world border unless `worldBorderCollision = true`.

## Teams and friendly fire

Combat Drones works with vanilla scoreboard teams.

- Damage from drones, shrapnel, rounds and rockets counts as coming from the pilot, so
  `/scoreboard teams option <team> friendlyfire false` protects teammates.
- Recon sightings and locks are shared with the owner's scoreboard team by default (`reconIntelForAllies`,
  `activeLockForAllies`).
- Teams listed in `ignoredTeams` (default `ffa`) don't share anything.
