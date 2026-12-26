# oddsrelay

The Python client for the OddsRelay sports betting odds API. One method for each data, lookup and historical route of the
[OddsRelay API](https://oddsrelay.io/docs), which serves bookmaker odds for the UK & Ireland and 20 more regions as JSON:
raw prices in every region, and UK and Irish bookmakers matched to exchange lay prices. Standard library only, Python 3.9
and up.

Use it for an odds comparison, an arbitrage finder, an oddsmatcher for matched betting, a horse racing board, or a model
on past football, tennis or NBA prices.

## Install

```sh
pip install oddsrelay
```

## Get a key

Sign up at [app.oddsrelay.io/signup](https://app.oddsrelay.io/signup) and copy your key from the dashboard.
Free gives you 50,000 tokens for 14 days from sign-up, with no card, then no tokens until you choose a plan, on the same key. [Plans and token prices](https://oddsrelay.io/pricing).
Paid plans are for personal use. Any business, even one using the data only in-house, and any product that serves
other people runs on Enterprise; a business can try the data on Free first.

## First call

Put your key in your environment, never in your code:

```sh
export ODDSRELAY_KEY="your key"
```

```python
from oddsrelay import OddsRelay

client = OddsRelay()  # reads ODDSRELAY_KEY

# soccer is the API's key for football, and h2h is the match result
result = client.odds("standard", region="uk", sports="soccer", markets="h2h", bookmakers="ladbrokes")
for event in result.data["data"]:
    teams = f"{event['home_team']} v {event['away_team']}" if event.get("home_team") else event.get("event_name")
    print(event["commence_time"], teams)

print(result.tokens)  # what the call cost and what is left
```

No key yet? These routes answer without one:

```python
client = OddsRelay()
print(client.status().data)
print(client.coverage(region="uk").data["products"].keys())
```

## Regions

Raw prices, in-play prices, event states and historical odds come from every region `regions()` lists. `raw()` takes
one code, or several international codes in one call (`uk` is always asked alone). Every other method takes one code.

```python
page = client.raw(region="us", sports="basketball", markets="h2h")
both = client.raw(region="us,global", sports="basketball", markets="h2h")  # one board, priced as the two together
live = client.raw(region="us", sports="basketball", markets="h2h", in_play="only")  # prices on events in play
```

- The matched boards and the exchanges are served for `uk` only: elsewhere `odds()` raises `PermissionDeniedError`
  with code `product_not_in_region`.
- A call with no `region` reads `uk` when that is your account's home region. With another home region it raises
  `BadRequestError` with code `region_required`: pass `region=`.

## Methods

| Method | Route | What it returns |
|---|---|---|
| `odds(type, **filters)` | `GET /v2/odds/{type}` | Matched odds for one board type: `standard`, `2up`, `dutching`, `each-way`, `extra-place` or `bog` |
| `raw(**filters)` | `GET /v2/odds/raw` | Bookmaker and exchange prices by event, unpaired, a page at a time |
| `event(id, **filters)` | `GET /v2/odds/event/{id}` | One event's raw prices, in every market. To pay for fewer, use `raw` with `event_ids` and `markets` |
| `sports(**filters)` | `GET /v2/sports` | Sport and competition keys |
| `events(sport, **filters)` | `GET /v2/events` | Upcoming events for one sport key |
| `events_state(**filters)` | `GET /v2/events/state` | Each event's state in one region: scheduled, started, gone or merged (no tokens) |
| `events_changes(since, **filters)` | `GET /v2/events/changes` | The state changes after `since`, in order (no tokens) |
| `bookmakers(**filters)` | `GET /v2/bookmakers` | The venues you can filter on, with their keys |
| `regions()` | `GET /v2/regions` | The region codes open to your key |
| `coverage(**filters)` | `GET /v2/coverage` | Which venues and sports each product carries (keyless; more detail with a key) |
| `status(**filters)` | `GET /v2/status` | Whether each product is serving (keyless) |
| `health()` | `GET /v2/health` | When each board was last processed, and whether any is behind |
| `usage()` | `GET /v2/usage` | Tokens used and left, and what your key may read |
| `pricing()` | `GET /v2/pricing` | The token rate card |
| `openapi()` | `GET /v2/openapi.json` | The API description (keyless) |
| `healthz()` | `GET /healthz` | A plain-text liveness check (keyless) |
| `history_raw(date, sports, **filters)` | `GET /v2/historical/odds/raw` | The raw board as it stood at one moment |
| `history_event(id, from_, **filters)` | `GET /v2/historical/events/{id}/odds` | One event's price changes over a window of up to 24 hours |
| `closing(date, sports, **filters)` | `GET /v2/historical/closing` | Opening and closing prices of the events that started on one UTC day |
| `history_files(**filters)` | `GET /v2/historical/files` | The bulk day files, with each one's size and cost |
| `download_file(tier, sport, file, **filters)` | `GET /v2/historical/files/{tier}/{sport}/{file}` | One bulk file, as bytes |

Each method returns a `Result`. `result.data` is the decoded body, with every field kept, including fields the API
adds after this release.

## Filters

Every query parameter in the [API reference](https://oddsrelay.io/docs/reference) is a keyword argument. Python's
snake_case and the API's camelCase both work, so `odds_format="decimal"` and `oddsFormat="decimal"` send the same
thing. Lists become comma-separated values, `True` and `False` become `true` and `false`, a `datetime` becomes a UTC
timestamp, and `None` is left out:

```python
from datetime import datetime, timedelta, timezone

now = datetime.now(timezone.utc)
result = client.odds(
    "each-way",
    region="uk",
    sports=["horse_racing"],
    commence_time_from=now,
    commence_time_to=now + timedelta(hours=6),
)
```

The API checks every filter itself: an unknown name or value raises `BadRequestError`, and where the API lists the
accepted values, `error.get("valid")` holds them.

## Historical odds

```python
board = client.history_raw("2026-11-17T18:00:00Z", "basketball", region="us", max_tokens=cap)
moves = client.history_event(event_id, "2026-11-17T12:00:00Z", region="us")  # 24 hours from there, or pass to=
lines = client.closing("2026-11-17", "basketball", region="us")

for item in client.history_files(region="uk").data["data"]:
    print(item["name"], item["size"], item["cost"])
packed = client.download_file("closing", "soccer", "2026-11-17.csv.gz", max_tokens=cap)
with open("2026-11-17.csv.gz", "wb") as out:
    out.write(packed.data)  # a gzip CSV, saved as sent
```

Each region has its own archive with its own first day. A date before it raises `BadRequestError` with code
`date_out_of_range`, and `exc.error["earliest"]` and `exc.error["latest"]` give the range that region holds. Outside
`uk` the archive holds bookmakers only. A file is charged in full when its download starts; `quote=True` or
`max_tokens` prices it first.

A day's closing prices, and its closing file, can list a match twice, once for each stay on the board: one event id, and a
start and prices for each. So never key rows on the id alone.

## Event states

`events_state()` is a snapshot of every event's state in one region, and `events_changes()` follows it. Neither
spends tokens.

```python
snapshot = client.events_state(region="us", sports="basketball")
since = snapshot.data["meta"]["since"]  # from the first page
while True:
    log = client.events_changes(since, region="us", sports="basketball")  # the same filters as the snapshot
    for change in log.data["data"]:
        rows[change["event"]["id"]] = change["event"]
    since = log.data["meta"]["next_since"]
    if not log.data["meta"]["more"]:
        time.sleep(poll_seconds)
```

If `since` is too old the API answers 410 with code `since_expired` (an `APIError`): take a new snapshot.

## Price a call before you make it

`quote=True` asks what a call would cost instead of making it. A quote spends no tokens:

```python
quote = client.odds("standard", region="uk", sports="soccer", markets="h2h", bookmakers="ladbrokes", quote=True)
print(quote.data["cost"], quote.data["remaining"])
```

Or let the client do it. With `max_tokens`, `odds()`, `raw()`, `event()` and the priced history methods quote first and raise `QuoteTooHigh`,
without making the call, when the cost is above your cap:

```python
from oddsrelay import QuoteTooHigh

try:
    # cap: the most you will spend on this call
    result = client.raw(region="uk", sports="tennis", markets="h2h", max_tokens=cap)
except QuoteTooHigh as exc:
    print(f"this call costs {exc.cost} tokens: add filters to narrow it")
```

## Polling: spend tokens only on changes

The client keeps the `ETag` of each URL it has fetched and sends it back as `If-None-Match`. Ask for odds with
`format="bare"`, and a reply that hasn't changed is a 304, which is free:

```python
import time

while True:
    result = client.odds("standard", region="uk", sports="soccer_english_premier_league", markets="h2h",
                         bookmakers="bet365", exchanges="smarkets", format="bare")
    if not result.not_modified:
        for event in result.data:  # with format="bare", data is the list of events itself
            print(event["home_team"], "v", event["away_team"], event["markets"])
    print(result.tokens.cost, "tokens")  # 0 when nothing has changed
    time.sleep(60)
```

- A 304 gives you a `NotModified`, a subclass of `Result`, whose `data` is the list you already have.
- When anything in the list has changed, even the money available at an exchange, you get the whole new list, at the
  call's full price.
- Without `format="bare"` an odds reply carries the time it was made, so its `ETag` changes and you pay for every call.
- Name the markets you want. On `standard`, `dutching` and `raw`, a call that names none pays for every market in the
  feed, even the ones your bookmakers don't have.

## Paging

`raw()`, `sports()`, `events()`, `events_state()` and the history methods return a page at a time. Pass the next page's cursor back as `cursor`:

```python
cursor = None
while True:
    page = client.raw(region="uk", sports="tennis", markets="h2h", cursor=cursor)
    handle(page.data["data"])
    cursor = page.data["meta"].get("next_cursor")
    if not cursor:
        break
```

With `format="bare"` there is no `meta`: the cursor is `page.headers.get("X-Next-Cursor")`.

## Errors

A reply the API refuses raises an `APIError` subclass with `status`, `code`, `message`, `request_id` and `error` (the
whole error object). `APIError` and `QuoteTooHigh` are both `OddsRelayError`s. Network failures are not wrapped: a
refused connection or a timeout raises the standard library's `OSError` (such as `urllib.error.URLError`), so a
long-running loop catches `(OddsRelayError, OSError)`.

| Status | Exception |
|---|---|
| 400 | `BadRequestError` |
| 401 | `AuthenticationError` |
| 402 | `InsufficientTokensError`, with `cost`, `remaining` and `resets_at` |
| 403 | `PermissionDeniedError` |
| 410 | `APIError`, code `since_expired` |
| 404 | `NotFoundError` |
| 429 | `RateLimitError`, with `retry_after`, once the client's own retries are used up |
| 5xx | `ServerError` |

Branch on `exc.code`, never on the message, which may change. Quote `request_id` when you contact us.

```python
from oddsrelay import InsufficientTokensError

try:
    result = client.odds("standard", region="uk", sports="soccer", markets="h2h", bookmakers="ladbrokes")
except InsufficientTokensError as exc:
    print(f"needs {exc.cost} tokens, {exc.remaining} left until {exc.resets_at}")
```

A 429 is retried for you: the client waits the `Retry-After` seconds and tries again, three requests in all. Pass
your own `sleep=` to `OddsRelay()` to change how it waits.

## Tokens and rate limits

Every `Result`, and every `APIError`, carries the reply's headers:

- `tokens`: `cost`, `used`, `remaining`, `limit` and `reset`, from the `X-Tokens-*` headers
- `rate_limit`: `limit`, `remaining` and `reset`, from the `X-RateLimit-*` headers
- `headers`, `etag` and `request_id`

A header the reply did not carry reads as `None`.

## Your key

The key travels only in the `Authorization` header. The client never puts it in a URL, a log line, a `repr` or an
exception message, and it is not forwarded if a reply ever redirects. Spaces and newlines around the key, common when
it is read from a file, are dropped.

## Versions

`oddsrelay.CONTRACT_VERSION` names the version of the API description these methods follow. The API only adds to
`/v2`, so new fields and new error codes reach you without an upgrade.

## More from OddsRelay

- [oddsrelay-js](https://github.com/oddsrelay/oddsrelay-js): the JavaScript and TypeScript client, `npm install oddsrelay`
- [oddsrelay-r](https://github.com/oddsrelay/oddsrelay-r): the R client
- [oddsrelay-mcp](https://github.com/oddsrelay/oddsrelay-mcp): an MCP server that gives Claude, Cursor and other AI assistants read access, with a token cap
- [oddsrelay-sheets](https://github.com/oddsrelay/oddsrelay-sheets): formulas and a template spreadsheet for Google Sheets
- [examples](https://github.com/oddsrelay/examples): short programs to copy, one folder each
- [Libraries and tools](https://oddsrelay.io/docs/libraries), the [docs](https://oddsrelay.io/docs), the [API reference](https://oddsrelay.io/docs/reference) and the [OpenAPI file](https://api.oddsrelay.io/v2/openapi.json)
- Contact: hello@oddsrelay.io

## Licence

MIT. See [LICENSE](https://github.com/oddsrelay/oddsrelay-python/blob/main/LICENSE).
