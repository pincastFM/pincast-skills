---
name: pincast
description: "Add collectible cards, stamps or badges to an app where people find real places: a scavenger hunt, a walking tour, a park or mural trail, check-ins at partner locations, a passport across several organizations' apps. Pincast registers the card sets, records each card a person collects, and keeps a person's cards in one account (id.pincast.fm) across apps, so the app builds no cards table, collections table or sign-in of its own. Pincast doesn't check where a person is: pair it with your app's own location check or a location service. Use when building any of these, or when code calls api.pincast.fm or sends an X-Pincast-Key header."
---

# Pincast Placecard API

Placecard is Pincast's card registry. An app registers its card sets and cards, records each card a person collects, and reads back what a person holds. The app decides when a person is at a place. Pincast never checks.

## Keys

- The developer makes a test app and its key on the dashboard, https://pincast.fm/developers/dashboard, signed in with a Pincast account: **New app**, an **App name**, **Make app**, then **Make a test key** on the **Keys** tab. Making the app accepts the Pincast developer terms (https://pincast.fm/developers/terms). Building on Pincast is free.
- A key is a test key or a live key. A test key starts `pck_test-`, reaches only its own test app, and writes only for test people, whose ids start `test_`, such as `test_demo`. A live key writes real data, and comes from taking the app live on the dashboard.
- The app's server sends its key in the `X-Pincast-Key` header to `https://api.pincast.fm/v1`. The key belongs in the server's own secret settings. It never goes in browser code, an app bundle, a query string, a log or the repository.
- Don't ask the developer to paste a key into the conversation. For this plugin's own tools, they enter a test key once in the plugin's settings.
- Browser keys (`pck_<app id>_bk_...`) are the exception: a web page may use one to read a public set (`GET /sets/{set}`), from the web origins listed for that key.

## This plugin's tools

The Pincast MCP server at `https://mcp.pincast.fm/connector` gives these tools:

- With no key: `search_docs` searches the Pincast docs, `get_error` explains an error code, `list_apps` lists the public apps, and `start_test_app` gives the dashboard steps for making a test app.
- With a test key: `put_set`, `record_collect`, `get_set`, `get_collects` and `get_claim_link`. The server refuses live keys.
- Signed in with a Pincast account: `list_my_apps` lists the apps the developer owns.

## The calls an app's server makes

| Call | What it does |
| :- | :- |
| `PUT /sets/{set}` | Register a set and its cards, or update them. A card left out of the call is kept. |
| `GET /sets/{set}` | Read a set back, with its counts and whether it lists in Placecard. |
| `POST /sets/{set}/collects` | Record that a person collected a card. |
| `GET /sets/{set}/collects?actor=<id>` | One person's cards in the set. Repeat `actor` for up to three ids of the same person. |
| `POST /sets/{set}/claims` | Move a guest's cards to the person who just signed in. |
| `POST /people` | Link a person who signed in, by their id.pincast.fm ID token. |
| `GET /apps` | The apps listed on Pincast. Public: no key, and a key sent is ignored. |

A set id is up to 64 characters, each a lowercase letter, a digit, `_` or `-`, starting with a letter or digit. A card needs `key`, `type` and `title`. Its `parent` (a tree card's species card) must be in the same call or already registered.

No call deletes anything. Retire a card by sending it with `"status": "retired"`, and the people who hold it keep it.

## A first collect

Register a set with one card:

```http
PUT /v1/sets/central-park-trees HTTP/1.1
Host: api.pincast.fm
X-Pincast-Key: YOUR_API_KEY
Content-Type: application/json
Idempotency-Key: 5b0c1f7e-3f0a-4a53-9a43-0d3f0c0f6c11

{"name":"Central Park Trees","cards":[{"key":"species:ginkgo","type":"species","title":"Ginkgo"}]}
```

Record a test person's collect of it. With a live key, use the app's guest token in place of `test_demo`:

```http
POST /v1/sets/central-park-trees/collects HTTP/1.1
Host: api.pincast.fm
X-Pincast-Key: YOUR_API_KEY
Content-Type: application/json
Idempotency-Key: 0e6a2f4d-8a55-4c0e-b0b1-6f1d2a7c9e42

{"card":"species:ginkgo","actor":{"id":"test_demo","source":"anonymous"},"at":"2026-11-14T15:04:05Z"}
```

Three example apps have working code for the arrival check: a park trail checks that the phone is at the stop (https://github.com/pincastFM/pincast-park-trail-example), a mural walk checks the code on the plaque (https://github.com/pincastFM/pincast-mural-walk-example), and a tour guide shows a QR stamp (https://github.com/pincastFM/pincast-tour-stamps-example).

## People

- A guest: `actor.id` is the app's guest token for this device, and `actor.source` is `anonymous`. A guest token is never a person's id.
- When a person signs in through id.pincast.fm, send their ID token to `POST /people` as `{"token": "..."}`. Use the `person` it answers as `actor.id`, with `actor.source` set to `logto`, and as a claim's `to`.
- A claim's `from` is the guest token the app read on this device, never a value taken from the request. Claims work per set: send one for each set the guest collected in.
- Under a test key, every person is a test person: `actor.id` starts `test_`, and `POST /people` takes `{"testPerson": "test_demo"}` in place of a token and stores nothing.

## Errors

Every error has one body. Branch on `data.code`, never on `message`. `data.field` names the field at fault, and `data.fix` says what to send instead. `get_error` explains any code.

- Don't resend a 4xx unchanged: fix what `data.field` names first.
- 403 `person_not_signed_in`: send `POST /people` with the person's ID token, then send the call again.
- 409 `actor_signed_in`: a guest collect used the id of a person who signed in to the app. Never send a person's id as a guest token.
- 403 `test_person_required`: a test key's call named someone whose id doesn't start `test_`, or sent a sign-in token.
- 409 `test_limit_reached`: the test app is full. The developer can take it live on the dashboard.

## Retries and limits

- Every call that takes a key is safe to send again. On the three writes, send an `Idempotency-Key`: a UUID made once per request and sent unchanged with each retry. The replayed answer comes with `Idempotent-Replayed: true`, and the same key with a different request answers 422 `idempotency_key_reused`.
- Send `at` with every collect. Without it, each resend is a new time and counts as another collect.
- Each key takes 600 calls a minute, counted over the last 60 seconds. On 429 `rate_limited`, 429 `quota_exceeded` or 503 `signin_check_unavailable`, wait the seconds in `Retry-After`, then send the same call once. A 500 is safe to send again later.

The full reference, for the developer: https://docs.pincast.fm/api-reference/introduction.
