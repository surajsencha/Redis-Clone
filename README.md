# Redis Clone

A small Redis-inspired in-memory data store written in Go. It accepts TCP clients using the Redis Serialization Protocol (RESP) and implements a focused subset of Redis commands.

## What It Does

Start the server, connect with a Redis-compatible client, and use string and list commands against an in-memory store. An append-only file (AOF) replays supported write commands when the server starts again.

## Key Features

- **RESP over TCP** - Accepts Redis-style client requests over a TCP connection.
- **String commands** - Supports `PING`, `ECHO`, `SET`, `GET`, and `DEL`.
- **Expiration** - `SET ... EX` sets a key expiry, and `TTL` reports remaining time.
- **List commands** - Supports `RPUSH` and `LRANGE`.
- **AOF replay** - Replays logged `SET`, `DEL`, and `RPUSH` commands from `database.aof`.
- **Concurrent clients** - Handles each client connection in its own goroutine.

## How It Works

```text
Redis client → TCP listener → RESP parser → command registry → in-memory store
                                                      └──────→ append-only file
```

1. The server listens for TCP connections on port `6379` by default.
2. Requests are decoded from RESP and dispatched to a command handler.
3. Commands read or update the in-memory store; supported writes are appended to the AOF.
4. On startup, the server replays the AOF to rebuild the store.

## Supported Commands

| Command | Description |
| --- | --- |
| `PING` | Check that the server responds. |
| `ECHO message` | Return a message. |
| `SET key value [EX seconds]` | Store a string, optionally with an expiry. |
| `GET key` | Read a string value. |
| `DEL key [key ...]` | Delete one or more keys. |
| `TTL key` | Return the remaining lifetime, `-1` for no expiry, or `-2` if missing. |
| `RPUSH key value [value ...]` | Append values to a list. |
| `LRANGE key start stop` | Read a range from a list. |

This is a small command subset, not a drop-in replacement for Redis.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Language | Go |
| Networking | Go TCP networking |
| Wire protocol | RESP |
| Persistence | Append-only file |

## Project Layout

```text
cmd/redis/          # Executable entry point and command-line flags
internal/server/    # TCP server and connection handling
internal/resp/      # RESP value, reader, and writer
internal/command/   # Command registry and command handlers
internal/store/     # In-memory key/value and list storage
internal/aof/       # Append-only persistence and replay
internal/config/    # Server configuration
scripts/            # Small client utilities
```

## Quick Start

### Requirements

- Go `1.26.4` or newer (the version declared in `go.mod`)
- Optional: `redis-cli` or another RESP-compatible client

### Run the server

From the repository root:

```bash
go run ./cmd/redis
```

The server listens on port `6379`. Choose a different port with:

```bash
go run ./cmd/redis --port 6380
```

### Connect with `redis-cli`

In another terminal:

```bash
redis-cli -h 127.0.0.1 -p 6379
```

Then try:

```text
PING
SET greeting "Hello, Redis"
GET greeting
SET session active EX 60
TTL session
RPUSH queue first second
LRANGE queue 0 -1
```

### Run Go checks

```bash
go test ./...
```

## Persistence and Limitations

- The AOF file is named `database.aof` and is opened relative to the server's working directory.
- Only `SET`, `DEL`, and `RPUSH` are currently written to the AOF.
- The server implements only the commands listed above; Redis modules, replication, clustering, authentication, and TLS are not included.
- This project is intended for learning and experimentation, not as a production Redis service.