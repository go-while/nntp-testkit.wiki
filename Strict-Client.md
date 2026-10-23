# Strict Client

Package `client` ([doc.go](https://github.com/go-while/nntp-testkit/blob/main/client/doc.go)) is a test client for NNTP
servers. In strict mode it reports wire-level mistakes that lenient
newsreaders hide.

## Connecting

| Function | Effect |
|---|---|
| `Dial(t, addr)` | connect, read the greeting, close when the test ends; fail the test on error |
| `DialWith(t, addr, deadline)` | the same with its own deadline |
| `TryDial(addr, deadline)` | the same without `testing`; close it yourself |
| `New(t, conn)` | wrap an open `net.Conn` (TLS, `net.Pipe`, `proc` stdio); no greeting is read |
| `c.WithTB(t)` | attach a test to a `TryDial` connection |
| `c.For(t)` | a view of `c` that fails `t` instead, for subtests sharing one connection |

All of them turn strict mode on. `c.Greeting` holds the greeting line.
A deadline of 0 is the hang guard (`NNTP_TEST_DEADLINE`, default 60s).

## Commands and replies

| Method | Effect |
|---|---|
| `Cmd(format, args...)` | send one line and CRLF, read the status: `(code, line)`; fails the test on error |
| `TryCmd(...)` | the same, returning the error |
| `ReadDotLines()` / `TryReadDotLines()` | a multi-line reply: un-stuffed, line ends stripped |
| `RawUntilDot()` / `TryRawUntilDot()` | the exact bytes up to and including the terminator |
| `Send(raw)` | raw bytes, nothing added: for pipelining and POST payloads |
| `ReadLine()`, `ReadStatus()`, `ReadGreeting()` | one line, one status line, the greeting |
| `ExpectNoPending(d)` | nothing may arrive within `d` |
| `Close()` | safe to call twice, and on nil |

`Cmd` does not check the code; compare it yourself, or use
`client.ExpectCode(code, line, want...)`. `ExpectLines(got, want)`,
`ParseCode` and `Unstuff` are text helpers.

The methods without `Try` fail the test. On a `TryDial` connection without
`WithTB` they panic, so use the `Try` forms there.

## What strict mode reports

A `*client.StrictError` with one of these kinds:

| Kind | When |
|---|---|
| `BareLF` | a line ends in LF without CR |
| `BareCR` | a CR inside a line |
| `NoCRLF` | the connection ends (EOF or deadline) after data without a line end |
| `BadDotStuffing` | a line of a multi-line reply starts with `.` but is neither `..` nor the terminator |
| `NoTerminator` | a multi-line reply ends without `.\r\n` |
| `Pending` | `ExpectNoPending` saw bytes (they stay unread; `Bytes` holds them) |

`StrictError` has `Kind`, `Line` (the raw line), `Bytes` and `Err`. `Err`
is the read error and `Unwrap` returns it, so `errors.Is(err, io.EOF)`
works:

```go
lines, err := c.TryReadDotLines()
var serr *client.StrictError
if errors.As(err, &serr) && serr.Kind == client.NoTerminator {
	// the reply was cut: lines holds what arrived
}
```

Call `ExpectNoPending` after a reply to catch a stray byte or a second
status line, for example a NUL after `400 too many users`. It never
consumes data and returns nil on timeout or EOF.

With `c.Strict = false` a bare LF counts as a line end, like a lenient
newsreader.
