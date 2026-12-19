# Async TCP chat with SQLite history

Two terminal clients can join a shared room, exchange messages and ask who is online. The server uses `asyncio` streams for live connections and SQLite for message history. The project explores how to keep chat state across reconnects while several sockets are active at once.

> **Privacy warning**  
> In the current [command dispatcher](client.py), `send-to` calls `send_all`. Typing a recipient's name after that command still broadcasts the text to the room. Use only disposable test messages. The separate `Client.send_to()` method implements recipient routing, but the service has no authentication or transport encryption.

## Start a two-terminal conversation

Use Python 3.10 or 3.11 for the pinned dependencies and the `match` syntax. Run commands from the same checkout so all processes see the same settings. In the first terminal, create an environment and start the server.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python migration.py
python server.py
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. The [migration](migration.py) creates `messages` and `registrations` in `db_chat.db` if they do not already exist. The server listens on `127.0.0.1:8000` by default.

Open two more terminals in the repository root, activate the same environment in each and run one command per terminal.

| Terminal | Command | Username |
| --- | --- | --- |
| 2 | `python example_client_1.py` | Vupsen |
| 3 | `python example_client_2.py` | Pupsen |

1. In Vupsen's terminal, type `status`. The reply includes the socket address, port and list of online names.
2. Type `send hello room`. Pupsen should see a timestamp and `Vupsen to all: hello room`. The originating socket does not receive its own broadcast.
3. Type `quit` in Pupsen's terminal. Reconnect with the same example script to exercise history replay. `exit` also closes a client. Stop the server with Ctrl+C.

## How messages move

[client.py](client.py) opens a connection and sends a greeting. Separate coroutines read incoming bytes and process commands. Terminal input runs in an executor so a blocking prompt can coexist with incoming messages.

[structs.py](structs.py) serializes a request as a JSON object. The client sends UTF-8 bytes and the server replies with formatted text. A direct message built by the Python method looks like this.

```json
{"username":"Vupsen","target":"one_to_one","receiver":"Pupsen","message":"hello"}
```

| Target | Server behavior |
| --- | --- |
| `hello` | Register a new name if necessary, attach the socket, replay matching messages and announce the first active connection for that name. |
| `all` | Check the sender's room quota, persist the message, send it to other sockets and increment the counter. |
| `one_to_one` | Store a recipient and send to that user's sockets plus the sender's other sessions. This path does not consume the public quota. |
| `status` | Return the requesting connection's details and the in-memory online list. |

[server.py](server.py) groups writers by username. A user leaves the online list when their last writer disconnects. [sql_queries.py](sql_queries.py) selects history relative to the **registration time**. It combines matching messages since registration, the user's own messages and a limited slice of older messages. The older slice sorts ascending before applying its limit. There is no per-session read marker, so reconnecting can replay messages already seen.

## Configuration and maintenance

[config.py](config.py) reads case-sensitive environment variables or a UTF-8 `.env` in the working directory. Defaults work for a local demonstration.

| Setting | Default | Meaning |
| --- | --- | --- |
| `HOST`, `PORT` | `127.0.0.1`, `8000` | Address shared by server and examples |
| `DB_NAME` | `db_chat.db` | SQLite file used by the migration and database helpers |
| `TZ` | `Europe/Moscow` | Time zone used when stamping messages |
| `LIMIT_SHOW_MESSAGES` | `20` | Bound on the older part of the history query |
| `LIMIT_MESSAGES` | `20` | General messages allowed per user before a reset |
| `UPDATE_PERIOD` | `60` | Minutes between global counter resets |
| `LIFETIME_MESSAGES` | `60` | Minutes subtracted to compute the cleanup threshold |

The reset task clears counters on startup and then sleeps between resets. Cleanup runs every minute, but computes its cutoff **once** before entering the loop. A long-running process therefore keeps messages beyond the intended moving window. Inspect `server.log` and `client.log` for connection and database events.

## Verification and remaining work

Stop the interactive server first. In a disposable checkout, set `DB_NAME=test_db.db` in the environment or `.env` before running the test. The test removes that file on teardown. Several server helpers read the global setting directly, even when the constructor is given another database name.

```sh
python -m unittest -v tests
```

[The integration test](tests.py) starts a server thread and checks registration, stored messages and room limits. It calls the Python methods directly, so it cannot detect the terminal routing bug. A Windows run with Python 3.12 observed only one stored message when the test expected two. The test relies on fixed sleeps between operations.

The immediate priorities are to route `send-to` correctly, add a command-level test, wait for observable delivery in the integration test and give TCP messages explicit boundaries. Currently each `read(1024)` is treated as one JSON request. TCP can split a large request or combine adjacent writes.

[Original Sprint 3 assignment in Russian](https://github.com/TimurKalinskov/async-python-sprint-3/blob/95dbdc3d115c6e76fdd2e96548f255b1d587f087/README.md)
