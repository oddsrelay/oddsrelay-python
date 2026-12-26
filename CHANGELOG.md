# Changelog

## 0.2.2 (2026-12-26)

README only: the code is the same as 0.2.1.

- The polling loop asks with `format="bare"`, so a repeated call is free when nothing has changed. Before, every repeat
  was paid for.
- Every `standard` and `raw` example names its markets, which costs less: a call that names none pays for every market in
  the feed.

## 0.2.1 (2026-12-25)

- An `event_ids` list with no id in it is refused with an `OddsRelayError`. It was sent as an empty value, which the API then
  read as every event: on the raw board, at the whole board's price.
- The description and the README say in plain words what the API serves.

## 0.2.0 (2026-11-18)

- `events_state()` and `events_changes()`: each event's state in one region, and the changes after a position.
- Historical odds: `history_raw()`, `history_event()`, `closing()`, `history_files()` and `download_file()`, which
  returns the file's bytes. The priced ones take `quote=True` and `max_tokens`.
- Regions: `raw()` takes one region code or several international codes in one call (`region="us,global"`).
  README: the regions, the `region_required`, `product_not_in_region` and `date_out_of_range` error codes, and
  in-play prices.
- A reply that is neither JSON nor text is returned as bytes.

## 0.1.1 (2026-10-11)

README and package page only: the code is the same as 0.1.0.

- A "Get a key" section: where to sign up, and what the Free plan gives you.
- Links to the other OddsRelay clients, the MCP server, the Google Sheets template, the examples and the docs.

## 0.1.0 (2026-10-09)

The first version.

- One method for each GET route of the OddsRelay API, following API description version 2026-07-08.
- The key comes from `ODDSRELAY_KEY` or an argument and travels only in the `Authorization` header.
- Every request asks for gzip and the reply is decompressed.
- `quote=True` prices a call; `max_tokens=` quotes first and raises `QuoteTooHigh` above your cap.
- Conditional requests: each URL's `ETag` is sent back as `If-None-Match`, and a 304 returns `NotModified`.
- A 429 waits `Retry-After` and is retried, three requests in all.
- Errors are typed by status and carry `code` and `request_id`; a 402 carries `cost`, `remaining` and `resets_at`.
- Token and rate-limit headers on every result and error.
