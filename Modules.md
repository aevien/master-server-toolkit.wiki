# Modules

MST modules are optional authoritative services discovered and initialized by a `ServerBehaviour`.
Add only the modules required by the active process.

## Built-In Modules

| Module | Responsibility | Detailed documentation |
| --- | --- | --- |
| Authentication | Accounts, sessions, guest/token login, recovery, service bindings, duplicate sessions, and blocks | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Authentication/README.md) |
| Profiles | Observable profile schema, synchronization, dirty updates, queued saves, and confirmed saves | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Profiles/README.md) |
| Rooms | Room registration, listings, access tokens, and room-player tracking | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Rooms/README.md) |
| Spawner | Spawner registration, allocation queues, room process launch, watchdogs, and finalization | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Spawner/README.md) |
| Lobbies | Lobby factories, teams, members, ready state, chat, and optional room spawning | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Lobbies/README.md) |
| Matchmaker | Aggregated games and regions from lobby, room, and spawner providers | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Matchmaker/README.md) |
| Chat | Channels, direct messages, membership, permissions, invitations, bans, and history | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Chat/README.md) |
| Groups | Persistent groups, membership, roles, and invitations | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Groups/README.md) |
| Notification | Targeted and room-wide notifications | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Notification/README.md) |
| Remote Config | Small server-owned key/value configuration exposed to clients and rooms | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/RemoteConfig/README.md) |
| Achievements | Generic achievement definitions, progress, and completion | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Achievements/README.md) |
| Leaderboards | Server-authoritative score submission, seasons, ranking, and persistence | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Leaderboards/README.md) |
| Quests | Generic quest state and progress | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Quests/README.md) |
| Analytics | Buffered analytics events and database persistence | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/AnalyticsModule/README.md) |
| Censor | Dictionary-based text filtering and configurable matching rules | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Censor/README.md) |
| Ping | Connection latency and health requests | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Ping/README.md) |
| World Rooms | Persistent world/room mapping | [README](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/WorldRooms/README.md) |
| Web Server and Dashboard | HTTP routes, controllers, administration pages, and module details | [Web Server](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/WebServer/README.md) / [Dashboard](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Modules/Dashboard/README.md) |

## Initialization

With `Look For Modules` enabled, the server discovers `BaseServerModule` components and initializes
them in dependency order. `Look In Children Only` limits discovery to the server hierarchy.

Required dependencies block initialization when unavailable. Optional dependencies influence order
when present but do not prevent startup when absent. One failed independent module does not prevent
unrelated modules from starting.

## Adding a Module

Before writing a new module:

1. Confirm the behavior does not belong in an existing module or game-specific integration.
2. Define the authoritative owner and all required permissions.
3. Add packet opcodes to `MstOpCodes` and preserve serialization order.
4. Register handlers in `Initialize(IServer)`.
5. Put per-server-run resources in the run lifecycle methods.
6. Expose useful diagnostics through `Info()` and `Details()`.
7. Add focused EditMode tests and a README beside the implementation.

See the [server runtime specification](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/MasterServer/Scripts/Server/README.md) for lifecycle and shutdown contracts.
