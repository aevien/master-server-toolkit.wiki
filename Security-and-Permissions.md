# Security and Permissions

MST combines transport security, connection authentication, exact permission keys, account-owned
roles, and persistent cryptographic keys. These mechanisms solve different problems and should not
be treated as interchangeable.

## Connection Permission Flow

Every connection proves the `default` permission during the initial security handshake. A trusted
process can then request additional exact permissions before calling protected APIs:

- room processes request `room_server`;
- spawners request `spawner`;
- custom trusted services can request project-defined keys already configured on the master.

The master stores all granted keys on the peer. Protected module handlers check the exact key with
`HasPermission(key)` instead of inferring process identity from the highest numeric level.

## Built-In Permissions

The master Inspector always restores these entries if they are removed:

| Key | Typical role |
| --- | --- |
| `default` | Public client connection |
| `admin` | Account-assigned full administration |
| `room_server` | Trusted room process |
| `spawner` | Trusted process spawner |

Runtime levels are clamped to `0..999`. Recommended ranges are:

- `0` for public/default access;
- `1..20` for trusted user roles;
- `100..998` for server and service processes;
- `999` for full administration.

Numeric levels remain useful for coarse module thresholds, while exact keys identify trusted
capabilities. The `admin` permission is assigned by account authorization and cannot be obtained by
submitting its credential through the connection handshake.

## Credentials

Each permission entry has an Inspector-defined credential. The master can replace credentials for
existing keys at runtime:

```ini
-mstPermissionCredentials={"default":"client-secret","room_server":"room-secret","spawner":"spawner-secret"}
```

The value is an HMAC credential, not an account password. Configuring the same credential for
multiple keys reduces isolation and is not recommended for production.

For a connecting process, credential priority is:

1. non-empty connection-scoped credential for the exact key;
2. matching value from `-mstPermissionCredentials`;
3. built-in credential for the key.

Master and connecting-process values must match.

## Security Key Ring

MST stores persistent framework keys in the file selected by:

```ini
-mstSecurityKeyRingFile=Configs/mst-security.keys.json
```

The key ring must remain stable across restarts in one production environment. Deleting it causes
the master to create a new key set and can invalidate data or tokens protected by the previous keys.
Do not share one private key ring between unrelated games or environments.

## TLS and WSS

Public WebGL connections require secure WebSockets. Use either:

- MST secure mode with a readable PFX certificate and password; or
- a reviewed reverse proxy that terminates TLS and forwards to the private MST endpoint.

Do not expose an unencrypted public WebSocket endpoint carrying account or permission traffic.

## Security Checklist

- Use different credentials for `default`, `room_server`, and `spawner`.
- Keep server-only credentials outside WebGL and public client builds when clients do not need them.
- Keep the key ring persistent and backed up.
- Require exact permission keys in trusted module handlers.
- Validate platform identities on the master using the platform signature or token contract.
- Update all process builds together when the permission protocol changes.
