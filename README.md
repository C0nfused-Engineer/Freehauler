# Freehauler

A retro vector-graphics space captain game in C++17 and [raylib](https://www.raylib.com/). You fly an independent ship through a procedurally generated, galaxy-sized setting. You can haul cargo between economies that live and breathe on their own, mine belts, skim gas giants, take contracts, and dodge pirates and customs. You can play alone or with friends on a dedicated server.

Freehauler is meant to be a fun captain game rather than a strict simulation, but the scale is real: planets, stars and distances are realistic, and 1 world unit is 5 m.

---

## Building

You need g++ (C++17) and raylib. Use the Makefile:

```
make            # both programs
make game       # freehauler(.exe): the game, which can also host a server
make server     # freehauler_server(.exe): the dedicated server alone (no window, no raylib)
make test       # build the game and run the headless tests
make clean
```

**Windows:** run `mingw32-make` from an MSYS2 / MinGW-w64 (ucrt64) shell. If raylib isn't on the default paths, pass its location:

```
make RAYLIB_INC=C:/raylib/include RAYLIB_LIB=C:/raylib/lib
```

**Tester builds:** `package.bat` builds a statically linked `freehauler.exe` and zips it with `glfw3.dll`, `parts.txt` and a short readme into `dist/Freehauler.zip`.

> Keep the source lists in `Makefile` (`SIM`, `GAME_SRC`, `SERVER_SRC`) and `package.bat` in step when you add a `.cpp`.

**Prebuilt Windows build:** download it from the [Releases](https://github.com/C0nfused-Engineer/Freehauler/releases) page.

## Running

| Command | What it does |
|---|---|
| `freehauler` | Main menu: single player (new or load), multiplayer (host or join), settings |
| `freehauler --connect HOST[:PORT] --name NAME [--password PW]` | Skip the menu and join a server (default port 23500) |
| `freehauler --server [options]` | Run a dedicated server in this console |
| `freehauler_server [options]` | The same, as a standalone program; suits a VPS |
| `freehauler --test [name]` | Headless tests: `fuel flight trade stations hz skimming comms galaxy systems maps factions targeting mining save protocol net host` (default: all) |
| `freehauler --script tour` | Scripted flight that saves screenshots (also `stations`, `menus`, `mainmenu`) |
| `freehauler --bot HOST[:PORT] [--name N] [--seconds S] [--idle]` | A headless test pilot that flies loops on a server |
| `freehauler --write-parts` | Write the built-in hull and part data out as `parts.txt` to edit |

**Server options:** `--port 23500 --password secret --max-players 16 --data server_data --seed 1977 --quiet`. Stop the server with Ctrl+C or by closing its window; it saves before exiting.

**Files beside the executable:**
- `settings.txt`: player options.
- `saves/`: single-player saves.
- `parts.txt`: hull and part data (optional).
- `server_data/`: `world.txt` plus `players/<name>.txt`.

## Controls

| Key | Action |
|---|---|
| Mouse | Aim (pitch / yaw) |
| Q / E | Roll |
| W / S | Throttle up / down |
| W + S | All stop |
| A / D | Yaw |
| Shift (hold) | Hyper inside a system / warp between systems |
| Space / MMB | Lock onto what's under the reticle (again to release) |
| Caps Lock | Toggle inertial dampeners |
| X | Power mode: travel / combat / defence |
| F | Comms: hail what the nose is on, or list contacts in the system |
| C | Contacts list |
| On a channel: 1 / 2 / 3 / 4 / 5 | Prices / local info / trade / contract board / outfit (at a shipyard or starbase) |
| LMB (hold) | Mining laser |
| M | System map; again for the sector map |
| I | Info on the target |
| R | Factions |
| T | Trade log |
| N | News |
| J | Your contracts |
| H | Hand over what a pirate demands |
| K | Call a tanker (nearly out of fuel) |
| O | Toggle orbit rings |
| Alt (hold) | Free look |
| Tab | Free the mouse pointer |
| F5 / F9 | Quick save / load (single player) |
| Esc | Close the top window, or pause |

**In the market:** W/S select, D buys and A sells. Hold Shift to buy or sell as much as you can.

---

## Current state

### Galaxy
- **Size.** About 100,000 ly across, with tens of billions of systems.
  - Space is a grid of 2.5 ly cells; each cell holds one system or none.
  - Star density follows a disc with spiral arms and a central bulge.
  - Systems are generated a sector (4×4×4 cells) at a time, as needed, and forgotten afterwards.
- **Contents.** Main-sequence stars, including multiples, with habitable zones. Planets and moons have full descriptions: type, gravity, temperature, atmosphere, water, life and settlements.
- **Belts and rings.** Asteroid belts are metallic, stony, carbonaceous or mixed; planetary rings are banded ice. Their rocks stream in only around the ship.
- **Settled space.** Humans live in one bubble around a neutral free-port home system: crowded core worlds near home, thinning to frontier outposts, then empty space.
- **Seeds.** Everything is generated from the seed (default `1977`) and never saved, so the same seed always rebuilds the same galaxy.

### Flight and ships
- **One flight model.** Every ship, the player's and every NPC's, flies by `FlyShip`, and what it can do follows from its parts and mass.
- **Sublight.** The throttle sets a speed, up to 0.99 c with relativistic acceleration. Holding a speed is free.
- **Hyper.** Inside a system, up to 0.7 AU/s. Gravity wells slow the ship near bodies ahead. Fly straight at a body and the drive stops short by itself, inside trading, scooping or docking range.
- **Warp.** Between systems, up to 0.35 ly/s. The jump is charged from a drive capacitor, and collapsing the bubble gives off a tachyon burst.
- **Power and fuel.** Reactors run on fission fuel, deuterium or helium-3 and burn fuel for exactly the power drawn. A capacitor bank covers peaks, and the power mode decides where spare output goes. Waste heat is what infrared sensors see.
- **Running out.** On an empty tank warp goes offline and hyper limps at 0.02 AU/s. Scoop fuel near a star, buy it, or call a tanker.
- **Ship design.** Six hulls: courier, hauler, prospector, cutter, freighter and bulk. Parts:
  - reactors, engines, thrusters
  - hyper and warp drives, drive capacitors, banks
  - tanks, holds, passenger cabins
  - mining lasers, scoops, gas skimmers
  - telescopes, radar, IR arrays, tachyon detectors

  Parts come in sizes and grades. Hulls can be stretched or given extra hardpoints.
- **Shipyards.** Yards build parts from their own market stock, so prices and availability vary from yard to yard. A company yard sells better grades of its specialty.
- **Moddable data.** All hull and part numbers live in `parts.txt`. Online, everyone must fly by the server's numbers; a client with different data is turned away.

### Sensors
- Nothing is seen for free. Contacts come from your own sensors, or from a port's traffic-control picture.
- **Tachyon detectors** catch warp arrivals. Detection is probabilistic, with no hard range; two or more detectors can cross their bearings to fix a position.
- **Radar** is active: it finds and tracks contacts, but anyone it sweeps knows you're there.
- **Infrared** is passive and sees heat. **Telescopes** identify ships at short range.
- Contacts move through detected → classified → identified, and fade to ghosts when lost.
- Running silent throttles the reactor down and shuts radar off.

### Economy
- **Goods.** 43 goods in three tiers: raw, refined and finished. Refined and finished goods have recipes, so a shortage upstream is felt downstream.
- **Markets.** Every inhabited world (with its stations) is one market, and so is a standalone station. Each has a population, a living standard, and industries:
  - farms and agridomes, mines, skimmers, labs, cities, and so on
  - each has a capacity, and needs labour, power (plasma cells) and materials to run
- **Market day.** Every ten minutes of game time, each market uses goods, makes goods, and trades with its system's hub. Hubs trade with nearby hubs along lanes.
- **Prices.** Price follows stock: a good at its target stock sells at base price, rising to 6× base when none is left. Your own trades move the price as the deal goes through.
- **Shipping.** Factions run fleets (bulk freighters, local haulers, tankers, liners) designed from the same parts players buy. Lane capacity, fuel burn, wear and losses to raiders are all real.
- **Law and politics.**
  - Tariffs, banned goods and customs searches; restricted-goods permits make banned cargo legal.
  - Faction actions: embargoes, subsidies, price wars, raids and buyouts.
  - Local shocks: strikes, failed harvests and booms.
  - All of it makes the news.
- **What you know.** Your price knowledge is only as fresh as your last dock, hail or bought data.
- **Investment.** You can fund new industry capacity for a share of what it earns from then on.

### Factions
- Generated from the seed:
  - the free port
  - 5–7 governments with their own laws, tariffs and patrols
  - conglomerates that own stations across every state
  - guilds you can join: traders, explorers, the colonial league, bounty hunters
  - pirate clans that haunt stretches of the frontier
- Each faction has an ideology (four axes), temperament (six traits) and goals, which `FactionAgenda` turns into what it wants next.
- Standing with each faction rises and falls with what you do.

### NPC traffic
- **Freighters and miners** physically carry the economy's goods wherever a captain is. One system further out, lane cargoes are tracked as ships in transit with arrival times.
- **Patrols** run pirates off and may scan your hold. Pickets guard sensor outposts.
- **Pirates** rob freighters and miners, and demand a cut from captains: pay up or run.
- **Paymaster ships** carry credits that can be boarded and taken. Stolen ("marked") credits are only good at a fence, for half their face value.
- All NPCs fly autopilots on the same flight model and know only what their sensors tell them.

### Contracts
- **Boards** are drawn up from what's really happening: shortages, gluts, strikes, faction agendas and guild work.
- **Kinds:** haulage, supply, smuggling, survey, courier, passage and refugees.
- **Stakes:** deadlines, cargo deposits, standing, and requirements such as guild membership or licences.
- Goods you deliver really arrive and move stocks and prices.

### Comms
- Hail any world, station or ship in the system. Replies take the light-speed round trip: seconds nearby, hours across a large system.

### Multiplayer
- An authoritative UDP server, at protocol version 22.
- **Prediction.** Clients predict their own ship and reconcile against server snapshots. Other ships are interpolated a little in the past.
- **Commands.** Player actions are `Command`s, applied locally in single player or sent to the server.
- **Hosting.** Host from the main menu, which opens the server in its own console window, or run the standalone server.
- **Progress.** Each player's progress is kept under their name; rejoin with the same name to carry on.
- **Hosting from home:** forward the UDP port (default 23500), or use Tailscale or ZeroTier.
- **Test-group limits:** names aren't real accounts, connections are IPv4 and unencrypted, and each snapshot carries up to 40 other ships (captains first, then the nearest NPCs).

### Saves
- Single-player saves are versioned plain text (`SAVE_VERSION 5`). A save holds the seed, world deltas (economy state, mined rocks, boards and so on) and the captain. Everything generated is rebuilt from the seed.

---

## Architecture

Each layer only uses the layers above it:

```
core.h            units, DVec3, hashing / per-generator RNG streams
format            numbers -> HUD text
goods.h           the 43 goods and their recipes
factions          states, companies, guilds, clans: characters and agendas
galaxy            galaxy grid, sectors, systems, worlds, belts, rings
asteroids         rocks streamed in around the ship
partsdata         parts.txt (built-in copy in partsdefault.h)
shipparts         hulls + parts -> ShipSpec
ship              flight model, drives, power, emissions
sensors           tachyon / radar / IR / telescope detection
targets.h         TargetId: stable references to things
game              World (shared), Captain (one player), GameState, StepCaptain
econ.h, economy   markets, stock, prices, trade, law, faction actions
industry          what each world makes and needs
fleet             faction ship designs and lane capacity
npc.h, npcs       freighters, miners, patrols, pirates
contract.h, contracts   boards, jobs, guilds, licences, customs
shipyard          fitting out
comms             hailing
commands          player actions as data
targetinfo, save, input, settings
render, hud, map  draw only, never change state
ui, *ui.cpp, menus   window stack, main/pause menus, game windows
net, protocol     UDP sockets, packets, reliable messages, snapshots
server, server_console, server_main, process   the dedicated server, and launching it from the game
client            prediction, reconciliation, interpolation
headless_raylib   stubs so the server builds without raylib
tests             headless tests and scripted runs
main              the loop
```

Rules the code follows:
- **Generated vs. saved.** Anything that comes from the seed is never saved. Only what changed (world deltas) and the captain are saved.
- **Separate RNG streams.** Each generator draws from its own stream, so adding a feature never reshuffles the galaxy.
- **Headless simulation.** The simulation never reads input or draws. It changes only through the fixed-timestep step and `Command`s, so it runs headless in the tests and on the server.
- **Events.** Systems emit events instead of calling each other.
- **Stable references.** Anything that remembers "which thing" stores a `TargetId`, never a pointer or name.
- **Append-only goods and parts.** Goods and part models are stored by number or order, so new ones go on the end, with a save-version bump for goods.

---

## Roadmap

### Done
- [x] **Foundation:** modules, fixed timestep, window stack, scripted input, headless tests, save/load
- [x] **Multiplayer:** dedicated server, prediction and reconciliation, hosting from the main menu
- [x] **Commodities and a dynamic economy:** 43 goods, recipes, industries, lanes, fleets, prices from stock
- [x] **Factions and reputation:** generated factions with characters and agendas; standing; laws and customs
- [x] **NPC traffic:** freighters, miners, patrols, pirates, all on the shared flight model and sensors
- [x] **Contracts:** boards built from the live economy and the factions' agendas (this is the missions step)
- [x] **Ship building:** data-driven hulls and parts, shipyards that build from stock

### Next
- [ ] **Combat.**
  - Weapons and shields as new part types in `parts.txt`, drawing power through the existing capacitor and power-mode system.
  - Hull damage.
  - NPC patrols and pirates that actually fight.
  - Bounties for the bounty hunters' guild.
  - Kept server-authoritative.
- [ ] **Factions that act.** Agendas already shape markets and contract boards; next they should move territory and ownership: wars, annexations, stations changing hands.
- [ ] **Exploration.**
  - Build on survey contracts and passive scanning into a fuller "what you know" layer.
  - Unknown systems until visited; scan data to sell.
  - Seed-generated points of interest (derelicts, anomalies), with "found" flags kept in world deltas.

### Housekeeping
- [x] Dropped stale `build_windows.bat` references; moved the prebuilt exe to Releases and stopped tracking personal saves and settings.
- [ ] Stale code comments: `main.cpp`'s code map still says goods are "ores (later: the commodity table)".
- [ ] Keep build artifacts and local data out of git: `freehauler.exe`, `saves/`, `server_data/`.
- [ ] Multiplayer hardening before a wider test: real accounts, encryption, IPv6.
