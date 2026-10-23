# Store and Groups

A `Store` holds groups, articles and posted articles
([store.go](https://github.com/go-while/nntp-testkit/blob/main/fakeserver/store.go)). `fakeserver.Options{Store: st}` serves
it with the built-in reader ([[NNTP Commands]]). All methods are safe for
concurrent use, so a test can change the store while a server under test is
connected. Every returned value is a copy. `NewStore()` and `&Store{}` are
the same.

## Groups

```go
type Group struct {
	Name, Description string
	Low, High, Count  int64
	Posting           bool
	Created           time.Time
}
```

- A new group has `Low` 1, `High` 0, `Count` 0.
- `High` is a high-water mark, as in INN: the highest number ever given out.
  Removing articles never lowers it, and numbers are not reused.
- `Low` is the lowest existing number. A group whose articles were all
  removed has `Low` = `High`+1 and `Count` 0 (RFC 3977 6.1.1.2).
- `Count` is the number of articles; gaps are not counted.

| Method | Effect |
|---|---|
| `AddGroup(name, description)` | create a group (nothing happens if it exists); `Posting` true, `Created` now |
| `AddGroupAt(name, description, created)` | the same with a creation time, for NEWGROUPS |
| `SetPosting(group, bool)` | the y/n flag of LIST ACTIVE |
| `Group(name)`, `Groups()` | look up one group, or all sorted by name |

## Articles

```go
type Article struct {
	Number    int64
	MessageID string
	Headers   []string // "Name: value", without CRLF
	Body      []string // without CRLF and without dot-stuffing
	Date      time.Time
}
```

`AddArticle(group, a)` files a copy of `a` and returns its number:

- `a.Number` when it is above 0 (it must be free), else `High`+1. Big
  numbers work: binary groups above 6×10^10 can be set up directly.
- A missing Message-ID is taken from the header, else generated as
  `<number.group@fakeserver.invalid>`.
- A zero `Date` becomes now.
- A group that doesn't exist is created.
- To crosspost, call `AddArticle` once per group.
- Test-setup mistakes panic: an empty group name, a negative or taken
  number, a `MessageID` that differs from the Message-ID header.

When served, an article gets `Message-ID`, `Date` and `Newsgroups` (every
group it is filed in) headers if it lacks them. `a.WithDefaults(group)`
returns that version.

```go
st := fakeserver.NewStore()
st.AddGroup("alt.binaries.test", "big numbers")
n := st.AddArticle("alt.binaries.test", fakeserver.Article{
	Number:    60000000000,
	MessageID: "<big@example.invalid>",
	Headers:   []string{"From: a@example.invalid", "Subject: big"},
})
st.AddArticle("alt.binaries.test", fakeserver.Article{}) // 60000000001, Message-ID generated
st.RemoveArticle("alt.binaries.test", n)
// Group: Low 60000000001, High 60000000001, Count 1
```

| Method | Returns |
|---|---|
| `Article(group, n)` | one article |
| `ByMessageID(id)` | the first article stored under `id`, and every group and number it is in |
| `Numbers(group)` | all existing numbers, ascending |
| `Overview(group, from, to)` | the articles in `[from, to]`; `to` ≤ 0 means up to `High` |
| `Next(group, n)`, `Last(group, n)` | the next existing number above or below `n` |
| `a.Header(name)` | a header value: case-insensitive, unfolded, `""` when absent |

## Expiry and cancels

| Method | Effect |
|---|---|
| `RemoveArticle(group, n)` | remove one article; `High` stays, `Low` and `Count` follow, and `ByMessageID` forgets this location |
| `Expire(group, below)` | remove every article numbered below `below`; returns how many |
| `Cancel(id)` | remove the article from every group it is in; returns how many |

## Posted articles

POST checks the article (Newsgroups, Subject and From required, a new
Message-ID in `<...>`), records it with `AddPosted`, and files it into each
group of its Newsgroups header. `Posted()` returns what was posted;
`Articles()` on the server has the raw wire lines.

## StoreOptions

`Options.StoreOpts` changes how the Store server answers.

| Field | Effect |
|---|---|
| `User`, `Pass` | require AUTHINFO USER/PASS; 480 before it. A 480 written to a logged-in connection (also one from a fault) ends the login |
| `ReaderOnly` | greet with 201; POST gets 440 |
| `OverviewFmt` | the LIST OVERVIEW.FMT answer. It doesn't change the OVER lines |
| `GroupNumbers` | `func(conn int, g Group) Group`: the numbers GROUP, LISTGROUP and LIST ACTIVE report, per connection. The articles served stay the stored ones |
| `ListgroupRange` | `"reject"`: 501 for `LISTGROUP group range`; `"ignore"`: the whole group whatever the range |
| `NoOver`, `NoXover` | that command is unknown (500); `NoOver` also drops `OVER MSGID` from CAPABILITIES |
| `EmptyOverReply` | the reply to an OVER/XOVER range without articles, instead of 423 |
| `MaxOverRange` | the largest OVER/XOVER range; an open range ends at `High` |
| `OverRangeTooLarge` | the reply to a larger range; when nil, only the records of its first `MaxOverRange` numbers |

`st.HighestExisting` is a ready-made `GroupNumbers`: it reports the highest
existing number as `High`, like servers whose last number goes down when
the newest articles are cancelled. [[Real World Server Behaviours]] shows how
to use these options.

## Overview lines

OVER and XOVER lines always have these fields, in this order (the default
LIST OVERVIEW.FMT): Subject, From, Date, Message-ID, References, `:bytes`,
`:lines`, `Xref:full`.

- Tabs, CR, LF and NUL in header values become spaces.
- `:bytes` is head and body with CRLF line ends plus the blank line between them; `:lines` the body lines.
- Xref is the stored Xref header, else `Xref: fakeserver group:number ...`
  over every group the article is in.
