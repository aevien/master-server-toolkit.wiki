# Game Service Bridge

The Game Service Bridge presents one client-side contract for platform identity and optional
platform features. It is separate from MST username/password authentication and master-owned
account sessions.

## Supported Service Implementations

- Editor test service
- Desktop and generic browser fallback services
- Yandex Games
- VK Games
- VK Play
- Itch.io

Each service owns its platform-specific detection, initialization, SDK calls, and validation
payload. Platform selection is not a generic URL switch because every platform has different signed
launch markers and security rules.

## Feature Modules

The bridge can expose modules for:

- player identity and authentication;
- local or cloud storage;
- advertisements;
- in-app purchases;
- analytics;
- sharing and favorites;
- platform leaderboards;
- launch referrer information.

Availability varies by platform. UI should check the module contract instead of checking the
platform name:

- `IsSupported` means the active service implements the feature;
- `IsReady` means initialization has completed;
- `IPlayerModule.IsAuthenticationSupported` means the platform can present an authentication flow.

Unsupported modules complete initialization with `IsSupported = false`, allowing UI to hide the
feature without throwing or waiting forever.

## Identity Flow

1. The service detects and initializes the current platform.
2. The player module obtains the platform player ID and authorization state.
3. The client sends the platform validation payload through the MST bridge-auth flow.
4. The master validates the signature or token with server-only credentials.
5. The validated service identity is bound to an MST account and signs into that account.

Display name and avatar URL are metadata. They never prove platform identity.

## Guest Behavior

An unauthorized platform player or fallback web/desktop player can be represented as a guest.
Guest IDs that must survive browser restarts belong in browser storage. A platform login button
should be shown only when the active player is a guest and the platform reports that authentication
is supported. Generic web fallback can instead show the game's MST login/password form.

## Platform Data

Common values should populate the shared service contract. Platform-specific launch values that do
not fit the common contract belong in `Service.Options`. Raw signed authentication data must remain
separate from display and analytics metadata.

## Security Rules

- Never place a protected platform key in WebGL or Unity Inspector settings.
- Validate signed launch parameters on the master.
- Treat client referrer data as application input, not as proof of entitlement.
- Keep purchase fulfillment server-authoritative and idempotent.
- Do not assume every platform supports the same ads, storage, purchases, or leaderboards API.

See the [Game Service Bridge source documentation](https://github.com/aevien/master-server-toolkit/blob/master/Assets/MasterServerToolkit/GameServiceBridge/README.md).
