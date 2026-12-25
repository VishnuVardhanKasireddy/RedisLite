# RedisLite — Roadmap

## Development Milestones

### v0.1.0 — Storage Engine
- Implement in-memory key-value storage.
- Support `SET`, `GET`, `DEL`, and `EXISTS`.
- Add unit tests.

### v0.2.0 — Command Engine
- Implement command validation and execution.
- Support all initial database commands.
- Handle invalid commands and arguments.

### v0.3.0 — RESP2 Protocol
- Implement RESP2 request parsing.
- Implement response serialization.
- Handle incomplete and malformed requests.

### v0.4.0 — TCP Server
- Implement TCP socket communication.
- Accept and handle client connections.
- Connect networking with command execution.

### v0.5.0 — Persistence
- Implement Append-Only File (AOF).
- Restore database state on startup.
- Handle persistence failures.

### v0.6.0 — Key Expiration
- Implement TTL support.
- Automatically remove expired keys.

### v0.7.0 — Concurrency
- Improve handling of multiple clients.
- Introduce concurrency safely.

### v1.0.0 — Initial Release
- Complete documentation and testing.
- Fix known issues.
- Publish a stable release.