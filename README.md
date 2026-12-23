# MessageU

A small end-to-end encrypted instant-messaging system: a **Python** server that stores and forwards messages, and a **C++** console client that encrypts them so that only the recipient can read them, not even the server.

Built for the Open University of Israel course *Defensive Systems Programming (20937)*, with an emphasis on code that stays safe and predictable under malformed input, failures and hostile peers.

> **Source code is available on request.** This is a course assignment, so the solution is kept in a private repository. This page presents the design, security analysis and a recorded demo.

```
 ┌──────────┐   AES-128 ciphertext    ┌──────────┐   AES-128 ciphertext    ┌──────────┐
 │ client A │ ──────────────────────▶ │  server  │ ◀────── pull ────────── │ client B │
 └──────────┘   (key sent via RSA)    └──────────┘   (stores, can't read)   └──────────┘
```

## Features

- Registration with a server-generated UUID and a locally generated RSA-1024 key pair
- Key exchange: AES-128 session keys are sent encrypted with the recipient's RSA public key
- Store-and-forward delivery: clients pull waiting messages, so recipients can be offline
- Encrypted file transfer; received files are saved under a random name in the temporary directory
- An automatic flow that performs the whole key exchange and sends a message in one step
- Custom binary protocol over TCP, little-endian, one request per connection (stateless server)
- SQLite persistence on the server
- Defensive input handling on both sides: every size field is checked against the bytes actually received, and malformed input produces an error reply, not a crash

See [DEMO.md](DEMO.md) for a recorded session between two clients.

## Architecture

**Server** (Python 3, standard library only): one thread per connection with a cap on concurrent connections; separate modules for the wire format, request handling, SQLite storage and the record classes that mirror the database tables. Every message is validated against the protocol before it is stored, and messages are deleted only after their delivery was actually sent.

**Client** (C++17, Crypto++, Boost.Asio): a class hierarchy for requests and one for replies, each payload type validating itself on construction; a bounds-checked little-endian reader, so no reply can be read past its end; and an interactive menu loop that collects and validates all input before contacting the server.

## Protocol

All numbers are unsigned little-endian. One request and one reply per TCP connection.

**Request header** (23 bytes): client id (16) · version (1) · code (2) · payload size (4)
**Reply header** (7 bytes): version (1) · code (2) · payload size (4)

| Request | Payload                                                     | Success reply | Reply payload                              |
|---------|-------------------------------------------------------------|---------------|--------------------------------------------|
| 600 register         | name (255, null-terminated) · public key (160) | 2100 | client id (16)                               |
| 601 clients list     | —                                              | 2101 | n × (client id (16) · name (255)), requester excluded |
| 602 public key       | client id (16)                                 | 2102 | client id (16) · public key (160)            |
| 603 send message     | recipient id (16) · type (1) · size (4) · content | 2103 | recipient id (16) · message id (4)       |
| 604 waiting messages | —                                              | 2104 | n × (sender id (16) · message id (4) · type (1) · size (4) · content) |

Any failure is answered with **9000** and an empty payload. Message types: 1 request symmetric key (empty), 2 symmetric key (RSA-OAEP, 128 bytes), 3 text (AES-128-CBC), 4 file (AES-128-CBC).

## Verification

Everything below was run on Linux. The client was also cross-compiled for Windows (MinGW), and its unit tests and a full key exchange with file transfer were run under Wine.

| Check | Scope |
|-------|-------|
| Server tests | 40 protocol-level tests against a live server: every request code, malformed and fragmented requests, connection limits, slow clients, file permissions, randomness of ids |
| Client unit tests | serialization, strict reply parsing, configuration files, crypto, public-key validation, file handling |
| End-to-end test | several real client processes and a real server through the full key exchange, file transfer and automatic flow, plus a fake hostile server (false size claims, hostile user names, a weak RSA key) |
| Memory safety | AddressSanitizer, UndefinedBehaviorSanitizer and Valgrind on the unit and end-to-end tests |
| Fuzzing | libFuzzer on the client's reply and configuration parsers (millions of inputs); randomized requests against a live server |
| Static analysis | mypy --strict, bandit, ruff; cppcheck, clang-tidy (bugprone, cert, clang-analyzer); compiler warnings at -Wall -Wextra -Wpedantic |

Fuzzing showed that the client trusted user names received from the server, and review showed the consequence: names and messages could carry terminal control sequences. All such text is now escaped before it is displayed, and the fuzzer's input is kept in the test corpus.

## Development notes

I wrote the original client and server for the course assignment. I then used an AI assistant to improve them: it contributed fixes, the tests, the fuzzing and the security hardening described here and in [SECURITY.md](SECURITY.md).

## Security

The protocol is fixed by the assignment and has known weaknesses, including no authentication of the sender's client id and a constant all-zero AES IV. [SECURITY.md](SECURITY.md) describes the threat model, the protocol's weaknesses, the defensive measures in this implementation and the analysis of every use of randomness. Do not use this for real communication.
