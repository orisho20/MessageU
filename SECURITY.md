# Security notes

MessageU implements a protocol that is fixed by the course specification. It
demonstrates the mechanics of end-to-end encryption, but the protocol itself has
weaknesses that the implementation cannot fix without breaking compatibility.
**It is not suitable for real communication.**

## Threat model

Every byte that crosses a trust boundary is treated as hostile:

| Source | Untrusted by | Examples of what it could try |
|--------|--------------|-------------------------------|
| Network requests | server | forged sizes, unknown codes, slow or partial requests, connection floods |
| Server replies | client | oversized replies, malformed records, hostile user names, weak public keys |
| Other users' messages | client | terminal control sequences, faked message framing, undecryptable content |
| Local files (`server.info`, `my.info`, `myport.info`) | both | missing, truncated, corrupted or hand-edited content |

## Protocol weaknesses (inherent, documented only)

| Weakness | Consequence |
|----------|-------------|
| Requests are authenticated only by the 16-byte client id in the header. | Anyone who learns a client id (sent in clear text, and returned to every registered client by the clients list) can read and delete that client's waiting messages, or send messages in its name. |
| No transport encryption (plain TCP). | An eavesdropper sees who talks to whom, when, and how much. Message content stays encrypted. |
| Public keys are served by the server and not verified by users. | A malicious server can substitute its own valid key and read the symmetric key exchange (man-in-the-middle). |
| AES-CBC with a constant all-zero IV and no message authentication. | Identical plaintext prefixes produce identical ciphertext under the same key, and ciphertext can be altered without detection. For the same reason a wrong key is noticed only by its padding: about 1 message in 256 decrypts to garbage instead of `can't decrypt message`. |
| The symmetric key message (type 2) is not bound to its sender. | Anyone can send a victim a symmetric key that claims to come from another user. |
| No quotas, and registration is open to anyone. | A client can register and then fill the server's disk with messages, or its memory with several huge messages at once (each is held in memory while it is processed). |

## Mitigations in this implementation

**Input validation.** Every length field is compared with the bytes actually
received, every reply is parsed completely before use, and anything malformed is
rejected: error 9000 on the server, a reported error on the client. The client's
parsers and the server's request handling are fuzz-tested (see the README).

**Untrusted text on the terminal.** The server registers only names of 1-254
printable ASCII characters. The client does not rely on that: names received
from a server and message text from other users are printed with control characters (including newlines, ESC, and UTF-8 encoded C1 controls) replaced by
visible `\xNN` escapes, so a message cannot clear the screen, move the cursor,
or fake the `From:` framing of another message. Hebrew and other UTF-8 text is
kept. Terminals that interpret raw 8-bit C1 bytes are not protected, because
those bytes also occur inside valid UTF-8.

**Public key validation.** Crypto++'s `Load` accepts trailing bytes, so a
factorable 512-bit key padded to the 160-byte field loads and even passes
`Validate`. The client accepts a key only if it is the canonical encoding of a
1024-bit key that passes `Validate(level 3)`. This cannot stop the
man-in-the-middle described above, only keys that are weak by construction.

**Message size.** There is no size limit of this implementation's own: any size
the protocol's 4-byte fields allow is accepted, except where a component sets a
hard ceiling. SQLite stores at most 1,000,000,000 bytes in one row (a limit
that cannot be raised at run time), so message content can be just under that; a
larger message is answered with 9000 and discarded without being stored in memory.
Pending messages that together exceed the 4 GiB reply field are delivered over
several 604 requests. Both sides read data in 1 MiB chunks, so memory grows with
the bytes that actually arrive, never with the size a header claims: a forged
4 GiB header costs nothing. The payload of an unknown request code, or of a
message from an unregistered client id, is discarded as it arrives. The client
holds a few copies of a message while encrypting and sending it, so sending a
1 GB file takes about 4 GB of memory.

**Denial of service (server policy, not protocol).**

| Limit | Value | Why |
|-------|-------|-----|
| Payload size of requests other than 603 | exactly the size the protocol fixes | anything else is refused and never buffered |
| Concurrent connections | 32 | one thread per connection; excess connections are closed at once |
| Idle connection | 30 s without any data | a client that stops sending or reading releases its thread |
| Minimum transfer rate | 16 KiB/s on average, after the first 30 s | stops "slowloris" clients that send one byte just before each timeout, without cutting off a slow but real transfer of a large message |
| Log size | 5 MiB x 4 files | rotated, so logged junk cannot fill the disk |

**Credentials and secrets at rest.**
- `my.info` (the RSA private key) is created atomically and exclusively, with
  owner-only permissions (0600) on POSIX. It is never overwritten.
- The server creates `defensive.db` and `server.log` owner-only on POSIX and
  tightens existing ones at startup. The database holds every client id, which
  is all it takes to act as that client.
- The log records only the first 8 hex digits of client ids.
- On Windows all of these files inherit the ACL of their directory.
- Private and symmetric key copies are wiped with `CryptoPP::SecureWipeBuffer`
  when no longer needed. Copies left behind by earlier reallocations, and
  swapped memory, are out of reach, so this limits exposure without eliminating it.
- Received files are written owner-only (0600 on POSIX), never over an existing file.
- The server listens on `localhost` only.

**Known limitations.**
- Delivery is not guaranteed exactly once. If the server is killed between sending
  messages and deleting them, they are delivered again. If the client crashes after
  the server's send succeeded, they are lost: the protocol has no acknowledgement.
- The client has no network timeout: a server that accepts a
  connection and never answers blocks it until the user terminates it.

## Randomness

| Value | Generator | Required strength | Reasoning |
|-------|-----------|-------------------|-----------|
| Client id | `uuid.uuid4()` -> `os.urandom` | cryptographic | an id is all it takes to act as a client, so an outsider must not be able to guess one; 122 random bits. (Registered clients see all ids, see above) |
| Message id | `secrets.randbits(32)` -> `os.urandom` | unpredictable | random, as in the original implementation, so a client cannot count the server's messages from the ids it receives. Not `random`: Mersenne Twister's state can be rebuilt from 624 outputs, which would make the count computable again. Delivery order comes from SQLite's rowid, not from the id |
| Received-file names | `AutoSeededRandomPool` | unpredictable | files are created exclusively under a random name in a shared temporary directory, so another local user cannot plant a file or link at that name |
| AES-128 keys | `CryptoPP::AutoSeededRandomPool` (OS-seeded) | cryptographic | the original code used `_rdrand32_step` without checking for failure and overflowed buffers whose length was not a multiple of 4 |
| RSA key pairs, OAEP padding | `CryptoPP::AutoSeededRandomPool` | cryptographic | as in the course wrapper |
| AES IV | constant zero | n/a | mandated by the specification; see the weaknesses above |
| Test and fuzz inputs | `random.Random(seed)` | none | reproducibility is the requirement; the seed is printed |

No value is reduced with `%`, so modulo bias does not arise. The statistical
tests in the client test suite (uniqueness and byte-frequency chi-square) only
detect gross generator failures; no test can show that a generator is
cryptographically secure.
