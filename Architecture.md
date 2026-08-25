# Architecture

MST separates backend operations from live gameplay networking. This distinction determines which
process owns data, which API should be used, and where security checks belong.

## Process Roles

### Master Server

The master server owns shared backend state and authoritative modules such as accounts, sessions,
profiles, room registration, lobbies, matchmaking, chat, analytics, and leaderboards. It accepts MST
socket connections from clients and trusted server processes.

### Client

The client uses `Mst.Client` and the default `IClientSocket` for backend requests. It also connects
to a room through the game's chosen networking framework for live gameplay.

### Room Server

A room owns an active game session. It validates gameplay, updates the authoritative in-room
profile, and synchronizes approved profile changes with the master. A room proves the
`room_server` permission before calling protected master APIs.

### Spawner

A spawner registers with the master, receives process-allocation requests, starts room executables,
tracks capacity, and supervises process shutdown. A spawner proves the `spawner` permission.

### Game Service Bridge

The bridge adapts platform identity, storage, advertisements, purchases, analytics, sharing, and
platform leaderboards to one client-facing contract. Platform authentication does not replace MST
account/session ownership; the validated platform identity is bound to an MST account.

## Two Networking Layers

MST networking handles backend requests such as login, profile access, room discovery, and chat.
Mirror, FishNet, or another game networking solution handles frame-to-frame room gameplay.

Do not send high-frequency movement or combat state through master-server module requests. Do not
trust room or account identity supplied only by a game client.

## Module Pattern

An authoritative module normally:

1. derives from `BaseServerModule`;
2. declares required or optional dependencies in `Awake()`;
3. registers handlers in `Initialize(IServer)`;
4. starts transport-run resources in `StartServerRun(CancellationToken)`;
5. releases run resources in `StopServerRunAsync()`;
6. exposes administrative state through `Info()` and `Details()`.

Matching client or trusted-server facades derive from `MstBaseClient` and send packets through an
`IClientSocket`. Packet serialization order is part of the network contract and must remain stable.

## Authority Rules

Every mutating server handler must verify the relevant authority:

- authenticated user identity for account-owned operations;
- exact permission key for room, spawner, or service operations;
- room, lobby, or spawner ownership where applicable;
- bounded payload size before applying profile or binary data;
- game-specific policy through an override, hook, or integrating game service.

Client packets are requests, not truth.

## Threading and Lifecycle

Master message handlers may continue asynchronously outside Unity's main thread. They must not
touch Unity scene objects, `MonoBehaviour`, or `ScriptableObject` state unless work is dispatched to
the main thread.

`StopServerAsync()` is the controlled shutdown API. It prevents new work, cancels and drains tracked
handlers, stops modules in reverse initialization order, closes the transport, and disposes peers.
`StopServer()` is a non-blocking Unity lifecycle fallback and does not guarantee final persistence
during Editor Stop, application quit, or a process crash.

MST resets mutable static framework state for Unity Enter Play Mode combinations, including disabled
Domain Reload. Integrating components must apply the same discipline to their own static events,
registries, timers, and cached Unity objects.

## Package Boundaries

- `MasterServer` contains the facade, runtime, modules, database interfaces, logging, and config.
- `Networking` contains packets, peers, sockets, dispatchers, timers, and transports.
- `Bridges` contains optional databases and game-networking adapters.
- `GameServiceBridge` contains platform-specific client services.
- `Tools` contains shared JSON, UI, terminal, and utility infrastructure.
- `Demos` contains examples and must not define framework policy.
