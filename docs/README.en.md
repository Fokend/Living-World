[Русский](../README.md) | **English** | [Қазақша](README.kk.md) | [Español](README.es.md)

# Living World

![Paper 1.21.11](https://img.shields.io/badge/Paper-1.21.11-blue)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red)

A persistent, evolving world simulation plugin for **Svekla SMP**: regional ecology, settlement growth and abandonment, abstract wildlife simulation, group influence, and a world chronicle.

- **Platform:** Paper `1.21.11` (`api-version: 1.21`), Java 21
- **Build:** Gradle wrapper (`./gradlew build`)
- **Storage:** SQLite (WAL mode); JDBC driver loaded by Paper via `libraries` in `plugin.yml`
- **Release JAR:** [GitHub Releases](https://github.com/Fokend/Living-World/releases/latest)

---

## Installation

1. Copy `LivingWorld-1.0.0.jar` into your Paper 1.21.11 server's `plugins/` folder.
2. Start the server. Paper automatically downloads `sqlite-jdbc` from Maven Central (for offline servers, place `sqlite-jdbc-3.46.1.3.jar` in `libraries/org/xerial/sqlite-jdbc/3.46.1.3/`).
3. Configure `plugins/LivingWorld/config.yml` (worlds, region size) and optionally `messages.yml`.
4. Reload changes with `/lwadmin reload`.

> Region size (`general.region-size-chunks`) is locked in the database on first startup. Changing it requires removing `living-world.db`.

---

## Gameplay Overview

The world is partitioned into regions (default 256×256 blocks) that remember player activity over time:

| Player Action | Regional Effect |
|---|---|
| Chopping natural trees | Forest cover drops, exploitation rises, stability degrades over time |
| Growing trees from saplings (incl. bone meal) | Forest recovers; planter earns stewardship credit ("Guardian of Nature") |
| Hunting **wild** animals | Wildlife group population drops; severe depletion reduces natural spawns |
| Building, breeding animals, spending time | Development rises: Settlement → Active Settlement |
| Trading with villagers | Settlement can evolve into a Trade Hub |
| Abandoning a settlement | After 14 days of server uptime the settlement becomes Abandoned, then reclaimed by nature |
| Leaving nature undisturbed | Forest, wildlife, and stability gradually recover |

**Never punished:** farms (bred, spawned, or named animals are not counted as wild), dismantling player-placed logs, and ordinary mining. Living World **never modifies blocks or player builds** — abandonment is represented through region state, subtle client particles, and chronicle entries.

### Region States

`Pristine Wilderness → Emerging Settlement → Active Settlement → Trade Hub`, plus `Abandoned Settlement` and `Depleted Region`. Transitions use hysteresis thresholds and a 30-minute confirmation window to avoid rapid state flapping.

---

## Commands & Permissions

Aliases: `/lw`, `/livingworld`, `/mir`.  
Permissions: `livingworld.use` and `livingworld.name` (default: everyone), `livingworld.admin` (OP).

| Command | Description |
|---|---|
| `/world` | World overview: regions by state, average stability, recent events |
| `/world region` | Current region details: name, state, development, influence, stewards |
| `/world ecology` | Forest cover, stability, exploitation, recovery rate, wildlife trends |
| `/world history [all] [page]` | Regional or global chronicle |
| `/world top [developed\|stable\|damaged\|trade\|green]` | Region leaderboards |
| `/world name <name>` | Name a settlement (available to the dominant influence group) |
| `/world hud`, `/world notify` | Toggle region BossBar and entry ActionBar (stored in player PDC) |
| `/lwadmin reload\|save\|stats\|inspect\|set\|simulate\|reset\|purge-history` | Administration and diagnostics |

---

## Architecture & Performance

- **O(1) event accumulators:** block/mob events increment lightweight regional accumulators rolled up once per minute — no chunk or entity scanning.
- **Analytical catch-up math:** unloaded regions never stay in RAM; upon loading they analytically catch up over elapsed server uptime (`dt`) with exact exponential/logistic formulas.
- **Zero forced chunk loads:** biomes are sampled once only if already loaded (`World#isChunkLoaded`).
- **Thread-safe SQLite WAL:** game state stays strictly on the main thread; the single background storage thread consumes immutable snapshots (`RegionSnapshot`, `HistoryEvent`) from a bounded queue.
- **Public API:** exposes `LivingWorldApi` via Bukkit `ServicesManager` (`registerInfluenceResolver`, `recordTrade`, `regionAt`) plus `RegionStateChangeEvent` and `WorldHistoryEvent`.

---

## Testing & Building

```bash
./gradlew build
```

Includes **46 unit tests** (`./gradlew test`) covering simulation math, SQLite persistence, crash/corruption quarantine, cache bounds, and config validation, plus live verification on Paper 1.21.11.

---

## License & Author

© 2026 **Fokend**. [All Rights Reserved](../LICENSE).  
Use, copying, modification and distribution require written permission from the author. Distribution under another name will lead to legal action.  
Author: **Fokend**.
