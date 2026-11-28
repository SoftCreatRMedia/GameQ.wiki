# Supported server identifiers

[Home](Home) · [Protocol families](Protocol-Families) · [Protocol options](Protocol-Options)

The table below covers all **197 instantiable protocol identifiers** currently shipped under `src/GameQ/Protocols`, including compatibility aliases and generic helpers. Abstract base classes and traits are not selectable identifiers. Pass the identifier from the first column as the server's `type`.

```php
$gameQ->addServer([
    'type' => 'css',
    'host' => '192.0.2.10:27015',
]);
```

## Choosing an identifier

Prefer the most specific game identifier instead of a generic protocol family. A specific class supplies the correct name, port offset, normalization map, join link, and protocol quirks.

The identifier is not necessarily the wire protocol. Many named games share a parser family while retaining their own name, port offset, normalization map, or join link. For example:

- `css`, `tf2`, and `arkse` use the Source family;
- `cod4` and `urbanterror` use the Quake 3 family;
- `bf2` and `minecraft` use the GameSpy 3 family;
- `ut2004` uses the Unreal 2 family;
- `bf3`, `bf4`, and `bfh` share the Frostbite-based Battlefield 3 family.

Generic identifiers such as `source`, `gamespy3`, `quake3`, `raknet`, and `unreal2` are useful for compatible servers without a named subclass. Prefer a named identifier when one exists.

Some names distinguish editions or retain compatibility aliases. `minecraft` is the Java query protocol, `minecraftbe` is the Bedrock/RakNet implementation, and `minecraftpe` remains an alias. Identifiers described as internal helpers in the table should not normally be configured directly.

Beta entries benefit from additional real-server fixtures. Stable means that the implementation has normal project coverage; it does not guarantee that the game, a public master service, or a third-party query plugin remains available.

The transport column describes the protocol class's native transport. Some identifiers additionally use an HTTP API, query plugin, or master list; see [protocol-specific options](Protocol-Options).

## Identifier table

| Identifier | Server or protocol | Family | Native transport | State |
|---|---|---|---|---|
| `aa3` | America's Army 3 | `source` | `udp` | Stable |
| `aapg` | America's Army: Proving Grounds | `source` | `udp` | Stable |
| `arksa` | ARK: Survival Ascended | `arksa` | `tcp` | Stable |
| `arkse` | ARK: Survival Evolved | `source` | `udp` | Stable |
| `arma` | ArmA Armed Assault | `gamespy2` | `udp` | Beta |
| `arma3` | Arma 3 | `source` | `udp` | Stable |
| `armareforger` | Arma Reforger | `source` | `udp` | Stable |
| `armedassault2oa` | Armed Assault 2: Operation Arrowhead | `source` | `udp` | Stable |
| `ase` | All-Seeing Eye | `ase` | `udp` | Stable |
| `atlas` | Atlas | `source` | `udp` | Stable |
| `ats` | American Truck Simulator | `source` | `udp` | Stable |
| `avorion` | Avorion | `source` | `udp` | Stable |
| `barotrauma` | Barotrauma | `source` | `udp` | Stable |
| `batt1944` | Battalion 1944 | `source` | `udp` | Stable |
| `beammp` | BeamMP | `beammp` | `udp` | Beta |
| `bf1942` | Battlefield 1942 | `gamespy` | `udp` | Stable |
| `bf2` | Battlefield 2 | `gamespy3` | `udp` | Stable |
| `bf3` | Battlefield 3 | `bf3` | `tcp` | Stable |
| `bf4` | Battlefield 4 | `bf3` | `tcp` | Stable |
| `bfbc2` | Battlefield Bad Company 2 | `bfbc2` | `tcp` | Stable |
| `bfh` | Battlefield Hardline | `bf3` | `tcp` | Stable |
| `blackmesa` | Black Mesa | `source` | `udp` | Stable |
| `brink` | Brink | `source` | `udp` | Stable |
| `buildandshoot` | Build and Shoot (piqueserver) | `buildandshoot` | `tcp` | Stable |
| `cfx` | FiveM / CitizenFX | `cfx` | `udp` | Stable |
| `cfxinfo` | CitizenFX information helper (internal) | `cfxinfo` | `tcp` | Stable |
| `cfxplayers` | CitizenFX player helper (internal) | `cfxplayers` | `tcp` | Stable |
| `chupathingy` | Chupathingy CE Delta List (experimental) | `chupathingy` | `tcp` (HTTPS directory) | Beta |
| `citadel` | Citadel | `source` | `udp` | Stable |
| `cmw` | Chivalry Medieval Warfare | `source` | `udp` | Stable |
| `cod` | Call of Duty | `quake3` | `udp` | Stable |
| `cod2` | Call of Duty 2 | `quake3` | `udp` | Stable |
| `cod4` | Call of Duty 4 | `quake3` | `udp` | Stable |
| `codmw2` | Call of Duty: Modern Warfare 2 | `quake3` | `udp` | Stable |
| `codmw3` | Call of Duty: Modern Warfare 3 | `source` | `udp` | Stable |
| `coduo` | Call of Duty: United Offensive | `quake3` | `udp` | Stable |
| `codwaw` | Call of Duty: World at War | `quake3` | `udp` | Stable |
| `conanexiles` | Conan Exiles | `source` | `udp` | Stable |
| `contagion` | Contagion | `source` | `udp` | Stable |
| `cryofall` | CryoFall | `cryofall` | `udp` | Beta |
| `crysis` | Crysis | `gamespy3` | `udp` | Stable |
| `crysis2` | Crysis 2 | `gamespy3` | `udp` | Stable |
| `crysiswars` | Crysis Wars | `gamespy3` | `udp` | Stable |
| `cs15` | Counter-Strike 1.5 | `won` | `udp` | Stable |
| `cs16` | Counter-Strike 1.6 | `source` | `udp` | Stable |
| `cs2` | Counter-Strike 2 | `source` | `udp` | Stable |
| `cs2d` | Counter-Strike 2d | `cs2d` | `udp` | Stable |
| `cscz` | Counter-Strike: Condition Zero | `source` | `udp` | Stable |
| `csgo` | Counter-Strike: Global Offensive | `source` | `udp` | Stable |
| `css` | Counter-Strike: Source | `source` | `udp` | Stable |
| `dal` | Dark and Light | `source` | `udp` | Stable |
| `dayz` | DayZ Standalone | `source` | `udp` | Stable |
| `dayzmod` | DayZ Mod | `source` | `udp` | Stable |
| `delverium` | Delverium (LodestoneServer) | `source` | `udp` | Beta |
| `dieneuekrone` | Die Neue Krone – Aufstieg zum Kaiser | `dieneuekrone` | `tcp` (HTTPS directory) | Beta |
| `dimraeth` | Dimraeth (requires WaygateServer) | `source` | `udp` | Stable |
| `dod` | Day of Defeat | `source` | `udp` | Stable |
| `dods` | Day of Defeat: Source | `source` | `udp` | Stable |
| `doom3` | Doom 3 | `doom3` | `udp` | Stable |
| `dotquery` | Dot Query Protocol (experimental) | `dotquery` | `udp` | Beta |
| `dow` | Days of War | `source` | `udp` | Stable |
| `dragonwilds` | RuneScape: Dragonwilds | `dragonwilds` | `tcp` | Beta |
| `grounded2` | Grounded 2 (requires LanternServer) | `source` | `udp` | Beta |
| `eco` | ECO Global Survival | `eco` | `tcp` | Stable |
| `egs` | Empyrion - Galactic Survival | `source` | `udp` | Stable |
| `enshrouded` | Enshrouded | `source` | `udp` | Stable |
| `eos` | Epic Online Services | `eos` | `tcp` | Stable |
| `et` | Wolfenstein Enemy Territory | `quake3` | `udp` | Stable |
| `etqw` | Enemy Territory Quake Wars | `etqw` | `udp` | Stable |
| `ets2` | Euro Truck Simulator 2 | `source` | `udp` | Stable |
| `factorio` | Factorio | `factorio` | `tcp` | Stable |
| `farmingsimulator` | Farming Simulator generic base (prefer fs13-fs25) | `farmingsimulator` | `tcp` | Stable |
| `ffe` | Fortress Forever | `source` | `udp` | Stable |
| `ffow` | Frontlines Fuel of War | `ffow` | `udp` | Stable |
| `fof` | Fistful of Frags | `source` | `udp` | Stable |
| `fs13` | Farming Simulator 2013 | `farmingsimulator` | `tcp` | Stable |
| `fs15` | Farming Simulator 2015 | `farmingsimulator` | `tcp` | Stable |
| `fs17` | Farming Simulator 2017 | `farmingsimulator` | `tcp` | Stable |
| `fs19` | Farming Simulator 2019 | `farmingsimulator` | `tcp` | Stable |
| `fs22` | Farming Simulator 2022 | `farmingsimulator` | `tcp` | Stable |
| `fs25` | Farming Simulator 2025 | `farmingsimulator` | `tcp` | Stable |
| `gamespy` | GameSpy Server | `gamespy` | `udp` | Stable |
| `gamespy2` | GameSpy2 Server | `gamespy2` | `udp` | Beta |
| `gamespy3` | GameSpy3 Server | `gamespy3` | `udp` | Stable |
| `gamespy4` | GameSpy3 Server | `gamespy3` | `udp` | Stable |
| `gmod` | Garry's Mod | `source` | `udp` | Stable |
| `grav` | GRAV Online | `source` | `udp` | Stable |
| `gtan` | Grand Theft Auto Network | `gtan` | `ssl` | Stable |
| `gtar` | Grand Theft Auto Rage | `gtar` | `ssl` | Stable |
| `had2` | Hidden & Dangerous 2 | `gamespy2` | `udp` | Beta |
| `halo` | Halo: Combat Evolved | `gamespy2` | `udp` | Beta |
| `heroslegacy` | The Hero's Legacy | `source` | `udp` | Beta |
| `hl1` | Half Life | `source` | `udp` | Stable |
| `hl2dm` | Half Life 2: Deathmatch | `source` | `udp` | Stable |
| `hll` | Hell Let Loose | `source` | `udp` | Stable |
| `hurtworld` | Hurtworld | `source` | `udp` | Stable |
| `hytaleone` | HytaleONE | `hytaleone` | `udp` | Stable |
| `insurgency` | Insurgency | `source` | `udp` | Stable |
| `insurgencysand` | Insurgency: Sandstorm | `source` | `udp` | Stable |
| `jediacademy` | Star Wars Jedi Knight: Jedi Academy | `quake3` | `udp` | Stable |
| `jedioutcast` | Star Wars Jedi Knight II: Jedi Outcast | `quake3` | `udp` | Stable |
| `justcause2` | Just Cause 2 Multiplayer | `gamespy3` | `udp` | Stable |
| `justcause3` | Just Cause 3 | `source` | `udp` | Stable |
| `killingfloor` | Killing Floor | `unreal2` | `udp` | Stable |
| `killingfloor2` | Killing Floor 2 | `source` | `udp` | Stable |
| `kingpin` | Kingpin: Life of Crime | `quake2` | `udp` | Stable |
| `kspdmp` | Kerbal Space Program DarkMultiPlayer | `kspdmp` | `tcp` | Stable |
| `l4d` | Left 4 Dead | `source` | `udp` | Stable |
| `l4d2` | Left 4 Dead 2 | `source` | `udp` | Stable |
| `lhmp` | Lost Heaven | `lhmp` | `udp` | Stable |
| `lifeisfeudal` | Life is Feudal | `source` | `udp` | Stable |
| `limpmode` | LIMP MODE | `source` | `udp` | Beta |
| `luanti` | Luanti | `luanti` | `tcp` | Stable |
| `m2mp` | Mafia 2 Multiplayer | `m2mp` | `udp` | Stable |
| `metin2` | Metin2 | `metin2` | `tcp` | Beta |
| `minecraft` | Minecraft | `gamespy3` | `udp` | Stable |
| `minecraftbe` | Minecraft Bedrock Edition | `raknet` | `udp` | Stable |
| `minecraftpe` | MinecraftPE | `raknet` | `udp` | Stable |
| `mindustry` | Mindustry | `mindustry` | `udp` | Stable |
| `minetest` | Luanti (formerly Minetest) | `minetest` | `tcp` | Stable |
| `miscreated` | Miscreated | `source` | `udp` | Stable |
| `modiverse` | Modiverse | `source` | `udp` | Stable |
| `mohaa` | Medal of honor: Allied Assault | `gamespy` | `udp` | Stable |
| `mordhau` | MORDHAU | `source` | `udp` | Stable |
| `mta` | Multi Theft Auto | `ase` | `udp` | Stable |
| `mumble` | Mumble Server | `mumble` | `tcp` | Stable |
| `nmrih` | No More Room in Hell | `source` | `udp` | Stable |
| `novalife` | Nova-Life: Amboise | `source` | `udp` | Stable |
| `ns2` | Natural Selection 2 | `source` | `udp` | Stable |
| `nuclearoption` | Nuclear Option | `source` | `udp` | Beta |
| `of` | Open Fortress | `source` | `udp` | Stable |
| `openmp` | open.mp | `openmp` | `udp` | Stable |
| `openrct2` | OpenRCT2 | `openrct2` | `tcp` | Stable |
| `openttd` | Open Transport Tycoon Deluxe | `openttd` | `udp` | Stable |
| `palworld` | Palworld | `palworld` | `tcp` | Stable |
| `pixark` | PixARK | `source` | `udp` | Stable |
| `postscriptum` | Post Scriptum | `source` | `udp` | Stable |
| `projectrealitybf2` | Project Reality: Battlefield 2 | `gamespy3` | `udp` | Stable |
| `quake2` | Quake 2 Server | `quake2` | `udp` | Stable |
| `quake3` | Quake 3 Server | `quake3` | `udp` | Stable |
| `quake4` | Quake 4 | `doom3` | `udp` | Stable |
| `quakelive` | Quake Live | `source` | `udp` | Stable |
| `raknet` | Raknet Server | `raknet` | `udp` | Stable |
| `redorchestra2` | Red Orchestra 2 | `source` | `udp` | Stable |
| `redorchestraostfront` | Red Orchestra: Ostfront 41-45 | `source` | `udp` | Stable |
| `renegadex` | Renegade X | `renegadex` | `tcp` | Stable |
| `rfactor` | rFactor | `source` | `udp` | Stable |
| `rfactor2` | rFactor2 | `source` | `udp` | Stable |
| `risingstorm2` | Rising Storm 2 | `source` | `udp` | Stable |
| `ruinstofortress` | Ruins To Fortress | `source` | `udp` | Beta |
| `rust` | Rust | `source` | `udp` | Stable |
| `samp` | San Andreas Multiplayer | `samp` | `udp` | Stable |
| `satisfactory` | Satisfactory | `satisfactory` | `udp` | Stable |
| `sco` | Sven Co-op | `source` | `udp` | Stable |
| `scum` | SCUM | `scum` | `tcp` | Stable |
| `serioussam` | Serious Sam | `gamespy` | `udp` | Stable |
| `sevendaystodie` | 7 Days to Die | `source` | `udp` | Stable |
| `ship` | The Ship | `source` | `udp` | Stable |
| `sof2` | Soldier of Fortune II | `quake3` | `udp` | Stable |
| `soldat` | Soldat | `ase` | `udp` | Stable |
| `source` | Source Server | `source` | `udp` | Stable |
| `spaceengineers` | Space Engineers | `source` | `udp` | Stable |
| `squad` | Squad | `squad` | `tcp` | Stable |
| `starmade` | StarMade | `starmade` | `tcp` | Stable |
| `stationeers` | Stationeers | `stationeers` | `tcp` | Stable |
| `srb2` | Sonic Robo Blast 2 | `srb2` | `udp` | Stable |
| `stormworks` | Stormworks | `source` | `udp` | Stable |
| `subnautica2` | Subnautica 2 (BeaconServer) | `source` | `udp` | Beta |
| `swat4` | SWAT 4 | `gamespy2` | `udp` | Beta |
| `teamspeak2` | TeamSpeak 2 | `teamspeak2` | `tcp` | Stable |
| `teamspeak3` | TeamSpeak 3 | `teamspeak3` | `tcp` | Stable |
| `teeworlds` | Teeworlds Server | `teeworlds` | `udp` | Stable |
| `terraria` | Terraria | `tshock` | `tcp` | Stable |
| `tf2` | Team Fortress 2 | `source` | `udp` | Stable |
| `theforrest` | The Forest | `source` | `udp` | Stable |
| `tibia` | Tibia | `tibia` | `tcp` | Stable |
| `tshock` | Tshock | `tshock` | `tcp` | Stable |
| `unreal2` | Unreal 2 | `unreal2` | `udp` | Stable |
| `unturned` | Unturned | `source` | `udp` | Stable |
| `uox3` | Ultima Online (UOX3) | `uox3` | `tcp` | Stable |
| `uptime` | Uptime: A Cloud Provider Sim | `source` | `udp` | Stable |
| `urbanterror` | Urban Terror | `quake3` | `udp` | Stable |
| `ut` | Unreal Tournament | `gamespy` | `udp` | Stable |
| `ut2004` | Unreal Tournament 2004 | `unreal2` | `udp` | Stable |
| `ut3` | Unreal Tournament 3 | `gamespy3` | `udp` | Stable |
| `valheim` | Valheim | `source` | `udp` | Stable |
| `vcmp` | Vice City Multiplayer | `vcmp` | `udp` | Stable |
| `ventrilo` | Ventrilo | `ventrilo` | `udp` | Stable |
| `vintagestory` | Vintage Story | `vintagestory` | `tcp` | Stable |
| `vrising` | V Rising | `source` | `udp` | Stable |
| `wardogs` | WARDOGS | `wardogs` | `tcp` | Stable |
| `warsow` | Warsow | `quake3` | `udp` | Stable |
| `windrose` | Windrose (requires Windrose+) | `windrose` | `tcp` | Beta |
| `won` | World Opponent Network | `won` | `udp` | Stable |
| `wreckfest` | Wreckfest | `source` | `udp` | Stable |
| `wurm` | Wurm Unlimited | `source` | `udp` | Stable |
| `zomboid` | Project Zomboid | `source` | `udp` | Stable |

## Query-port notes

The table intentionally does not duplicate every port offset. Normally place the client/connect port in `host`; GameQ calculates the known query port. Supply `options.query_port` when the server administrator changed it or when the protocol requires it, notably TeamSpeak. Invite-keyed virtual directory targets such as `chupathingy` are an explicit exception: omit `host` and `query_port` entirely.

Chupathingy uses the fixed public [CE Delta List](https://halo.milenko.org/api), keyed by `options.server_invite` (64 hexadecimal characters or a `halo://join/<token>` URI). It is not the existing GameSpy-based `halo` protocol and does not query a gameplay socket. Results can include name, map, mode, counts, roster names/team IDs, native version and map-pack metadata. `gq_address`, `gq_port_client` and `gq_port_query` are `null`; the directory address is never presented as the game's address. The join URI is invite-based. Private/unlisted sessions are unavailable; directory presence does not prove joinability. Password state, scores, team names, game latency and rules are not inferred. See [protocol options](Protocol-Options#chupathingy-invite-keyed-public-directory).

Delverium requires the independent [LodestoneServer](https://github.com/HumanGenome/LodestoneServer) plugin. Gameplay defaults to UDP `27016`, with Source/A2S query on UDP `27017` (+1); `options.query_port` overrides that offset. Real Delverium Demo testing with Lodestone 0.2.6 verified empty/populated INFO, PLAYER and RULES queries and a genuine joining client. Name, counts, player names/times, plugin version, game tags and native rules are available. The tested responder always reports map `Lodestone`, not the world name, and scores were zero. Its password flag remained zero even with a join password configured. Both `password` and normalized `gq_password` preserve the advertised bit; GameQ does not verify server-side enforcement. There is no direct-join URI. Standard Source player/rules switches apply. Support remains beta pending a second compatible release.

Subnautica 2 requires the independent [BeaconServer](https://github.com/HumanGenome/BeaconServer) runtime; this identifier does not query vanilla sessions. Gameplay defaults to UDP `27015`, with Source/A2S query on UDP `27017` (+2). An explicit `options.query_port` overrides that offset. Real-game testing with Beacon 0.3.135 verified empty/populated INFO, PLAYER and RULES replies, both advertised password states, and query silence after the game-plugin heartbeat expires. Results include hostname, counts, player names/durations, native version/build tags, full GameID `1962700` and four rules. `map=Awake` is the responder's fixed label, not the actual world/save name; player scores are always zero. `gq_password` describes the advertised flag only, not independently verified password enforcement. Player names may fall back to public Beacon user identifiers if the server supplies no display name. No direct-join URI is generated. Support remains beta pending captures from another compatible Beacon release.

`dotquery` implements [DQP1](https://github.com/modcommunity/dot-server-query/blob/main/addons/dot_server_query/PROTOCOL.md), not its separate A2S compatibility mode. It was tested against an actual g2gfast dedicated server and upstream ENet client. Configure the operator's actual UDP query port: there is no universal default or offset. Address-bound challenges, fragmented/plain/gzip replies, conditional revisions, players, rules and native game/build sections are supported. Extra performance/statistics sections are opt-in. Game/application labels are self-reported, not identity verification. No join URI, WebSocket transport or response-signature verification is provided. Support remains beta; see [protocol options](Protocol-Options#dot-query-protocol-dqp1).

RuneScape: Dragonwilds dedicated servers are discovered through the official Epic Online Services directory. Configure the server's UDP gameplay port in `host` (normally `7777`); the HTTPS directory query then requires an exact match for the public address and advertised bound port. GameQ reports the server name, world, map, current/capacity counts, password state, and build number. Dragonwilds does not expose player names, scores, teams, rules, or a safe direct-join URI through this interface. Incompatible game builds can be absent from the in-game list even while the directory still advertises the server, so compare the returned `version` build when diagnosing visibility.

Vanilla Dimraeth does not provide a status-query interface. The `dimraeth` identifier requires WaygateServer 0.3.6 or newer, which exposes Valve Source/A2S information, player, and rules queries over UDP. Configure the gameplay port in `host` (normally `15569`); the query port defaults to the following port (`15570`) and can be overridden with `options.query_port`. Results can include the server name, map, version, password state, player counts and list, scores, connection times, and Waygate/mod metadata. GameQ intentionally provides no direct-join URI for this integration. The standard `query_players` and `query_rules` Source options apply.

Grounded 2 does not provide a native public status-query interface. The `grounded2` identifier requires [LanternServer](https://github.com/humangenome/Lantern), which exposes Valve Source/A2S information, player, and rules queries over UDP. Configure the gameplay port in `host` (normally `7777`); the query port defaults to gameplay port + 2 (`7779`) and can be overridden with `options.query_port`. Results can include the configured server name, map, Lantern and game build versions, password state, current and maximum player counts, player rows, connection times, and Lantern instance metadata. GameQ intentionally provides no direct-join URI for this integration. The standard `query_players` and `query_rules` Source options apply.

WARDOGS uses the separately installed WDRCON administration API rather than a public native status packet. Its API port has no reliable relationship to the gameplay port, so `options.query_port` and `options.rcon_password` are required. GameQ uses only read-only WDRCON endpoints and can return server/map state, current and maximum player counts, player details, faction scores, match timing, rotation data, build/API versions, health, uptime, connection metrics, and the server ID. The WDRCON token can authorize broader administration actions outside GameQ and must be protected accordingly.

Enshrouded uses Valve's Source/A2S protocol over UDP. The official dedicated server's `queryPort` is also the advertised game port, so use that exact port in `host` (the default is `15637`). GameQ queries the same port; Enshrouded does not use the `+1` offset described by older setup information.

Uptime: A Cloud Provider Sim uses Valve's Source/A2S protocol on the dedicated server's public Steam query port, UDP `27016` by default. Configure that query port in `host`, or use `options.query_port` when the server operator changed it. GameQ can return the server name, scenario, current and maximum player counts, anonymous player rows with scores and connection times, password state, and version. The dedicated server's read-only HTTP monitoring API is loopback-only and is not queried by GameQ. Gameplay uses Steam Relay, so GameQ intentionally provides no direct join link. A2S rules and teams are not exposed by the tested server build.

Windrose is a special case: vanilla dedicated servers expose gameplay TCP/UDP ports but no documented status query. The `windrose` identifier therefore requires the optional [Windrose+](https://github.com/HumanGenome/WindrosePlus) plugin, which provides an authenticated JSON status API. GameQ uses the Windrose+ HTTP port `8780` by default; override it with `options.query_port` and provide the dashboard password with `options.dashboard_password`. Keep this dashboard on a trusted network or behind suitable HTTPS/firewall protection. See the [Windrose dedicated-server guide](https://playwindrose.com/dedicated-server-guide/) and the [Windrose+ documentation](https://github.com/HumanGenome/WindrosePlus) for server-side setup.

### Additional dedicated-server integrations

`nuclearoption` queries the official Nuclear Option dedicated server through Steam A2S. Gameplay defaults to UDP `7777`, queries to UDP `7778` (+1). The ports are independently configurable: set `options.query_port` whenever the query port is not gameplay + 1. Version 0.34.6 testing verified INFO, empty PLAYER and RULES, challenged LAN and unchallenged loopback replies, open/passworded configurations, separate custom ports, and the advertised modded flag. `map` / `gq_mapname` is the mission; native rule `ma` is the terrain. Hidden servers did not answer. No join URI is supplied. Populated/full rosters, Workshop missions and independent public-server captures remain unverified, so support is beta.

`limpmode` queries the official dedicated server's Steam A2S socket, normally UDP `27016`. Put the reachable **query socket**, not a Steam FakeIP or relay endpoint, in `host`; `query_port` can override it. Version 0.68 testing verified INFO, empty PLAYER and RULES in roleplay and drift modes, including challenge exchanges across Windows/WSL. The official guide describes this as a LAN-list socket. Remote monitoring needs the operator to make that socket reachable; Internet reachability was not verified. The reported `map` is a mode label and normalizes to `gq_gametype`, not a world name. The private/passworded server advertised `password=0`. No direct join URI, stable relay-directory identity or Steam client credentials are used. Support is beta pending populated and external-network captures.

`dieneuekrone` reads the [official Die Neue Krone directory](https://haas-lab.de/kaiser-serverlist/api/servers.php) over HTTPS. Configure the **master's gameplay address**, normally UDP `7777`, in `host`. Internal report UDP `7778` is not a public query port. One target represents a master and its aggregate human count, not one game room. Results include public master ID, name, version, room counts, room metadata and heartbeat age. `max_games` is not player capacity; no master-wide capacity, map, password state or player roster is invented. Optional `server_id` pins an exact public master ID; `directory_address` can match an advertised DNS spelling without resolving directory-supplied hostnames. Duplicate IDs, ambiguous endpoints and heartbeats older than 90 seconds are rejected. The fixed API needs no registration key or admin password; arbitrary directory URLs are not accepted. Controlled empty-master registration and live public-directory queries were verified. Multi-room fixtures exercise the supplied API using synthetic registrations, not joined game clients. Support remains beta.

`heroslegacy` queries the official The Hero's Legacy dedicated server through A2S. Gameplay defaults to UDP `7777`; the independent query socket defaults to UDP `27016`, even when gameplay changes. Supply `options.query_port` when the query socket was changed. Version 0.9.6 testing verified INFO and empty PLAYER responses, world, counts/capacity, advertised password state and native Hardcore/difficulty tags, including independently configured ports. A2S RULES did not answer and is disabled by default; LAN-only visibility did not answer either. No admin password or join URI is used. Populated/full and simultaneous-instance tests remain unverified, so support is beta.

`ruinstofortress` queries the official Ruins To Fortress dedicated server through A2S. The current tested build is **0.9.1**, with gameplay UDP `7777` and query UDP `27015`. INFO, empty PLAYER and native RULES were verified for PvP, PvE and passworded configurations. The advertised `map` is the mode and normalizes to `gq_gametype`, not a world name. No fixed custom-port offset is assumed: GameQ defaults to query `27015`, with an explicit `query_port` override. Changed gameplay ports caused the tested server to advertise query sockets that did not bind/respond; an override cannot make an absent responder available. No local administrative HTTP endpoint or RCON password is queried. Populated/full and nondefault-port configurations remain unverified. No join URI is emitted; support is beta.

If a listed game has changed its query format, open an issue with a reproducible, sanitized fixture. See [adding a protocol](Adding-a-Protocol) and [tests and fixtures](Testing).
