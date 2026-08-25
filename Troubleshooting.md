# Troubleshooting

Start with the first failing boundary. Later errors are often consequences of an earlier module,
socket, permission, or database failure.

## Client Cannot Connect

Check:

- the master completed startup and is listening;
- client and master use the same address, port, secure mode, and service name;
- no other process owns the port;
- firewall and reverse-proxy rules allow the connection;
- client and master were built from the same MST revision;
- WSS is used for a public WebGL client.

## Insufficient Permissions

Confirm:

- the permission key exists in the master Inspector;
- the connecting process requests the exact expected key;
- master and process credentials match;
- a connection-scoped credential is not unexpectedly overriding config;
- the protected module checks the intended exact key.

Rooms require `room_server`; spawners require `spawner`. The `admin` permission cannot be obtained
through the HMAC connection handshake.

## Configuration Is Ignored

Remember the priority: environment, command line, main config, imported config, default. Check for an
environment variable that overrides the file. Keep JSON on one line and inspect warnings for invalid
imports or duplicate parameters.

## A Module Did Not Initialize

Find the earliest module startup error. A required dependency blocks dependent modules, while
independent modules may continue. A failed HTTP/dashboard bind should not be mistaken for a chat,
matchmaker, or database defect that appears later.

## Database Is Locked or Unavailable

- Ensure only the intended owner opens an embedded database file.
- Dispose accessors during controlled teardown.
- Keep separate logical database files where the configured factories require them.
- Verify external database credentials, address, provider, and schema.
- Restarting the Unity Editor can release a stale native or file handle during local diagnosis, but
  lifecycle ownership still needs to be corrected if the problem repeats.

## Room Does Not Register

Confirm that the room process received its startup arguments, connected to the correct master,
completed the `room_server` permission request, and registered before accepting clients. When a
spawner launches the room, inspect the generated process arguments rather than only the room's local
`application.cfg`.

## WebGL Platform Is Not Detected

- Run the build inside the real platform container.
- Inspect the complete iframe launch URL and signed parameters.
- Disable browser extensions that block the platform SDK or advertisements during testing.
- Confirm that the service reports initialization completion and feature support separately.
- Do not add a generic forced-platform URL flag in production.

## Unity Editor Hangs on Stop

Unity lifecycle callbacks must not synchronously wait for asynchronous server shutdown. Use
`StopServerAsync()` only from an external controlled flow that can await it. `OnDestroy` and
`OnApplicationQuit` use the non-blocking fallback and provide no final-save guarantee.

## Test Runner Appears Stuck

Run the suspected fixture or test individually, inspect the latest MST test report, and verify that
the test completes every callback/task path. A watchdog or timeout test must use bounded real time
and clean all static registrations during teardown.

When reporting a defect, include the first error, complete MST channel logs, process role, build
revision, config sources, platform, and exact reproduction steps.
