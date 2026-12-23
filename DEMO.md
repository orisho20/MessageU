# MessageU - demo session

A real session between two clients and the server, recorded from the program's own output on 2026-12-22 (only the temporary directory was renamed to `/tmp/demo`). The menu option the user chose follows `?`, and the text after each `Enter ...:` prompt is what the user typed.

**Alice**

```
? 110
Enter user name: Alice
Registered successfully as "Alice".
```

**Bob**

```
? 110
Enter user name: Bob
Registered successfully as "Bob".
```

**Alice**

```
? 120
Registered clients:
  Bob
```

**Alice**

```
? 130
Enter recipient name: Bob
Received the public key of Bob.
```

**Alice**

```
? 152
Enter recipient name: Bob
Message sent to Bob (id 2637197431).
```

**Alice**

```
? 150
Enter recipient name: Bob
Enter message: Hi Bob, this message is end-to-end encrypted.
Message sent to Bob (id 648823185).
```

**Bob**

```
? 120
Registered clients:
  Alice
```

**Bob**

```
? 140
From: Alice
Content:
symmetric key received
-----<EOM>-----

From: Alice
Content:
Hi Bob, this message is end-to-end encrypted.
-----<EOM>-----
```

**Bob**

```
? 160
Enter recipient name: Alice
Enter message: Hi Alice! Sent with the automatic flow.
[1/5] Request for waiting messages (140)
No waiting messages.
[2/5] Request for clients list (120)
  skipped: Alice is already known
[3/5] Request for public key (130)
  skipped: not needed
[4/5] Send your symmetric key (152)
  skipped: a symmetric key is already shared with Alice
[5/5] Send a text message (150)
Message sent to Alice (id 1964531107).
```

**Alice**

```
? 140
From: Bob
Content:
Hi Alice! Sent with the automatic flow.
-----<EOM>-----
```

**Alice**

```
? 153
Enter recipient name: Bob
Enter file path: /tmp/demo/notes.txt
Message sent to Bob (id 3991549384).
```

**Bob**

```
? 140
From: Alice
Content:
/tmp/demo/bob_tmp/MessageU_ff727b16650a5af3.tmp
-----<EOM>-----
```

**Alice**

```
? 153
Enter recipient name: Bob
Enter file path: /tmp/demo/missing.txt
file not found
```
