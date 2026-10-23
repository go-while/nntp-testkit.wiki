# NNTP Commands

What the Store server ([[Store and Groups]]) answers, from
[storehandler.go](https://github.com/go-while/nntp-testkit/blob/main/fakeserver/storehandler.go). Script and Handler mode
answer only what you give them. The streaming peer is described on
[Fake Server](Fake-Server#streaming-peer).

| Command | Replies |
|---|---|
| `CAPABILITIES` | `101`: VERSION 2, READER, LIST ACTIVE NEWSGROUPS OVERVIEW.FMT, OVER MSGID (not with `NoOver`), POST (not with `ReaderOnly`), AUTHINFO USER (until logged in), IMPLEMENTATION fakeserver |
| `MODE READER` | `200`, `201` with `ReaderOnly`; other MODE variants `501` |
| `HELP` | `100` and the command list |
| `AUTHINFO USER u` / `PASS p` | `381`, then `281` or `481`; `482` for PASS without USER; `502` when no login is configured or it is done |
| `LIST [ACTIVE [wildmat]]` | `215` "name high low y\|n" |
| `LIST NEWSGROUPS [wildmat]` | `215` "name&lt;TAB&gt;description" |
| `LIST OVERVIEW.FMT` | `215` and the fields; other LIST keywords `501` |
| `GROUP g` | `211 count low high g`; `411` |
| `LISTGROUP [g [range]]` | `211 count low high g list follows` and the numbers; `411`; `412` without a group |
| `ARTICLE`, `HEAD`, `BODY`, `STAT` `[n\|<id>]` | `220`/`221`/`222`/`223` "n &lt;id&gt;"; `412`, `420`, `423`, `430`. A number selects the current article, a message-ID doesn't |
| `NEXT`, `LAST` | `223`; `412`, `420`, `421`/`422` |
| `OVER`, `XOVER` `[range\|<id>]` | `224`; `412`, `420`, `423` for an empty range, `430` |
| `NEWGROUPS date time [GMT]` | `231`, groups whose `Created` is at or after that time (always UTC) |
| `DATE` | `111 yyyymmddhhmmss` (UTC) |
| `POST` | `340`, then `240` or `441`; `440` with `ReaderOnly` |
| `QUIT` | `205`, then the connection is closed |

- Ranges are `n`, `n-` and `n-m`.
- A wildmat takes `*`, `?`, comma lists and `!` negation.
- An unknown command gets `500`; wrong arguments `501`.
- In a generated group, an OVER, XOVER or LISTGROUP that spans more numbers
  than the generator's limit gets `503 fakeserver: ...` (see
  [Store and Groups](Store-and-Groups#generated-groups)).
- With `User` or `Pass` set, every command except CAPABILITIES, MODE, HELP,
  AUTHINFO, DATE and QUIT gets `480` until the login succeeds.

`StoreOptions` change several of these replies: `ListgroupRange`, `NoOver`,
`NoXover`, `EmptyOverReply`, `MaxOverRange`, `GroupNumbers`, `OverviewFields` (see
[Store and Groups](Store-and-Groups#storeoptions)). [[Faults]] can replace any reply.

## Not implemented

IHAVE, XHDR, HDR, XPAT, LIST HEADERS, LIST ACTIVE.TIMES, NEWNEWS, STARTTLS
and COMPRESS get `500`. A test that needs one of them can use a Handler.
