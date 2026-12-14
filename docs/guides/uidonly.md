---
sidebar_position: 6
---

# UIDONLY and Message Limits

Some servers, Yahoo Mail and AOL among them, offer two extensions that change how a client works with large mailboxes:

- **UIDONLY** ([RFC 9586](https://www.rfc-editor.org/rfc/rfc9586.html)): the server stops keeping message sequence numbers, every message is addressed by its UID.
- **MESSAGELIMIT** ([RFC 9738](https://www.rfc-editor.org/rfc/rfc9738.html)): the most messages one command may address. Yahoo advertises `MESSAGELIMIT=1000`.

ImapFlow supports both since version 2.13.0. UIDONLY is opt-in through the `uidOnly` option, and on such a session ImapFlow splits what it sends so that no command goes over the limit.

| `uidOnly` | Server offers UIDONLY | Server does not |
| --- | --- | --- |
| `false` (default) | Regular session | Regular session |
| `true` | UIDONLY session | `connect()` rejects with `UidOnlyNotSupported` |
| `'auto'` (since 2.15.0) | UIDONLY session | Regular session |

## Turning UIDONLY On

```js title="A UIDONLY session"
const { ImapFlow } = require('imapflow');

const client = new ImapFlow({
    host: 'imap.mail.yahoo.com',
    port: 993,
    secure: true,
    auth: { user: 'your.email@yahoo.com', pass: 'your-app-password' },
    uidOnly: true
});

// rejects with the code UidOnlyNotSupported if the server has no UIDONLY
await client.connect();

console.log(client.uidOnly); // true
console.log(client.messageLimit); // 1000 on Yahoo, false without a limit

let lock = await client.getMailboxLock('INBOX');
try {
    for await (let message of client.fetch('1:*', { envelope: true }, { uid: true })) {
        console.log(message.uid, message.envelope.subject);
    }
} finally {
    lock.release();
}
```

The mode lasts for the whole connection, it can not be turned off again.

## Letting the Server Decide

A server tells that it offers the mode by listing `UIDONLY` among its capabilities. With `uidOnly: 'auto'` ImapFlow reads that for you: the session is switched where the server offers the mode and stays a regular one where it does not, so the same setting works for every account. `client.uidOnly` tells which kind of session you got.

```js title="One setting for every server"
const client = new ImapFlow({ host, port: 993, secure: true, auth, uidOnly: 'auto' });
await client.connect(); // never rejects over a missing UIDONLY

if (client.uidOnly) {
    console.log('UIDONLY session, at most', client.messageLimit, 'messages per command');
}

// works on both kinds of session, as long as every range is a UID range
let uids = await client.search({ seen: false }, { uid: true });
```

Use `'auto'` only if your code addresses every message by UID (`{ uid: true }` on every call) and reads `uid` rather than `seq` from results and events. A call with sequence numbers works on a regular session and throws `UidRequired` on a UIDONLY one, so code that mixes the two would fail on some servers only. Do not decide by host name: Yahoo's server also answers for AOL and for partner domains under other names.

## What Changes on a UIDONLY Session

| Area | Behavior |
| --- | --- |
| Ranges | Every method that takes a message range needs `{ uid: true }`. Without it the call throws an error with the code `UidRequired` before anything is sent, so a range is never read in the other numbering |
| `'*'`, `'1:*'`, `{ all: true }` | Accepted as they are: they mean the same messages in both numberings |
| `search()` | Needs `{ uid: true }` and has no `seq` key |
| `seq` of a fetched message | Holds the UID. The server numbers its responses with the UID (`* 4827 UIDFETCH ...`) |
| `flags` events | `seq` and `uid` are both the UID |
| `expunge` events | Carry `uid` and `vanished: true`, never `seq` |
| `append()` | Reports `uid` (with UIDPLUS), no `seq` |

## Message Limits

On a UIDONLY session with a message limit, a command that addresses more messages than the limit is answered in part or refused. ImapFlow therefore never sends one:

- `fetch()`, `fetchAll()` and `search()` walk the mailbox a page at a time and return one complete result.
- `messageFlagsAdd()`, `messageFlagsRemove()`, `messageFlagsSet()`, `setFlagColor()`, `messageCopy()`, `messageMove()` and `messageDelete()` are sent as several commands. The UID maps of a split copy or move are merged.

```mermaid
flowchart TD
    A["fetch('1:*', query, { uid: true })"] --> B{More messages than<br/>the limit possible?}
    B -- no --> C[One UID FETCH]
    B -- yes --> D["UID FETCH from:* (PARTIAL 1:limit)"]
    D --> E{Full page?}
    E -- yes --> F[from = last UID + 1]
    F --> D
    E -- no --> G[Done]
```

A set that can not hold more UIDs than the limit, such as a list of UIDs or a short range, goes out as one command. Pages are asked for with PARTIAL ([RFC 9394](https://www.rfc-editor.org/rfc/rfc9394.html)). A server that instead stops at its limit and reports where (`OK [MESSAGELIMIT 1000 23221]`) is followed downward from that UID.

If a change fails after some of its commands completed, the method rejects with the code `PartialOperation`, and `err.details.completed` lists the UID sets that were processed:

```js title="A change that stopped halfway"
try {
    await client.messageFlagsAdd('1:*', ['\\Seen'], { uid: true });
} catch (err) {
    if (err.code === 'PartialOperation') {
        console.log('Already changed:', err.details.completed); // e.g. ['1:1000', '1001:2000']
    }
    throw err;
}
```

A failure of the first command is reported as usual (`false`), nothing was changed then.

## Without the uidOnly Option

Nothing is split. If a server then applies a command to only a part of the messages and says so, ImapFlow logs a warning and emits a `messageLimit` event, because the method that sent the command returns that part as if it were everything:

```js title="Noticing a truncated answer"
client.on('messageLimit', event => {
    // { path: 'INBOX', command: 'UID FETCH', limit: 1000, uid: 23221 }
    console.log(`${event.command} covered only the ${event.limit} messages from UID ${event.uid} up`);
});
```

To get the rest, repeat the command for the UIDs below `event.uid`.

## Error Codes

| Code | When |
| --- | --- |
| `UidOnlyNotSupported` | `connect()` with `uidOnly: true` on a server without UIDONLY. Not raised with `uidOnly: 'auto'` |
| `UidRequired` | A range or a search without `{ uid: true }` on a UIDONLY session |
| `PartialOperation` | A split change failed after a part of it was applied |
| `MessageLimitExceeded` | The server refused a command over its limit, or would not list a range that had to be walked |

## Yahoo Mail Notes

Yahoo's IMAP server differs from other servers in several ways. These were observed on `imap.mail.yahoo.com` in December 2026:

- **Authentication**: an app password works with `auth: { user, pass }`. OAuth2 needs an application Yahoo has approved for the mail scope.
- **Message limit**: `MESSAGELIMIT=1000` is advertised and applied on UIDONLY sessions. Without `uidOnly` the whole mailbox is returned as before.
- **Flags**: only `$Forwarded`, `$Junk` and `$NotJunk` exist as keywords. The flag methods drop other keywords with a warning. An `append()` with another keyword is refused by the server, the error has the code `AppendFlagsRejected` and lists the keywords in `err.details.keywords`.
- **Deleting**: a message is expunged as soon as it gets the `\Deleted` flag.
- **Change notifications**: IDLE reports new messages and flag changes about two minutes late and merged together, and a session is never told about messages another session deleted until it selects the mailbox again. Compare the UIDs from time to time instead of relying on `exists`, `flags` and `expunge` events alone.
- **No CONDSTORE**: `changedSince` is ignored, `fetch()` returns every message of the range.
- **Paged search**: with `returnOptions: [{ partial: '1:100' }]` Yahoo cuts the page out of the mailbox first and applies the other search keys afterwards, so a page can hold fewer matches than asked for while more exist. A plain `search()` on a UIDONLY session takes care of this.
- **Client identification**: Yahoo asks clients to send `os` and `os-version` in the ID command, which ImapFlow does by default, see [clientInfo](./configuration.md#clientinfo).
