# TeamSpeak 3

> [!NOTE]
> This is the standard AMD64 version. [Click here for the ARM64 version](arm64).

## From their [Website](https://www.teamspeak.com/)

## Server Ports

| Port    | default |
|---------|---------|
| Voice   | 9987    |
| Query   | 10011   |
| File    | 30033   |

## Auto Shutdown

Optional feature, disabled by default. While nobody is online the TeamSpeak process is stopped to save
resources, and it is started again as soon as a client tries to connect.

| Variable              | Description                                        | default |
|-----------------------|----------------------------------------------------|---------|
| `AUTO_SHUTDOWN`       | Turns the feature on (`1`) or off (`0`)            | 0       |
| `AUTO_SHUTDOWN_DELAY` | Minutes without clients before the server is stopped (1-1440) | 15      |
| `SERVERADMIN_PASSWORD` | Password for the `serveradmin` query account, required for this feature (8-32 letters/numbers) | empty |

* All three variables can be changed by the user. Restart the server to apply a change.
* Only the TeamSpeak process is stopped. The container keeps running to listen for connection attempts, so the
  panel still shows the server as online.
* The first connection attempt wakes the server. If the client times out while it is starting, connect again.
* TeamSpeak only reveals who is online after a `serveradmin` login. Therefore `SERVERADMIN_PASSWORD` must be set and
  `Query Protocols` must contain `raw`. Otherwise the server keeps running and a warning is shown in the console.
* While the feature is enabled, `SERVERADMIN_PASSWORD` replaces the current `serveradmin` password on every start.
* Music bots count as clients and keep the server running.
* Only the default voice port (`SERVER_PORT`) is checked for clients and wakes the server. Do not enable this with
  several virtual servers.
* Servers created with an older version of this egg have to be reinstalled once to get `ts3_wrapper.sh`.

## Locale

The server runs with the German locale `de_DE.UTF-8`. This avoids the TeamSpeak warning
`The system locale is set to "C"`. The console output of TeamSpeak stays in English.

* The locale is built on the first start and stored in the `locale` folder of the server (about 3 MB). If the folder is
  deleted, it is built again on the next start.
* If it cannot be built, `C.UTF-8` is used instead.
* Numbers keep the decimal point (`LC_NUMERIC=C.UTF-8`).
* This also applies if Auto Shutdown is disabled. Existing servers have to be reinstalled once to get the change.
