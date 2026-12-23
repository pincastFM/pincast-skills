# Pincast for Claude

With this plugin, Claude can build a scavenger hunt, a walking tour, a park trail or a mural walk where people collect a card at each place they find. Your app decides when a person is at a place. Pincast records the card and keeps each person's cards, so the app needs no cards table or collections table of its own.

## What it adds

- **A skill** that teaches Claude the Pincast API: card sets, collects, sign-in, errors and retries.
- **The Pincast connector**, a remote MCP server at `https://mcp.pincast.fm/connector`. Claude uses it to search the Pincast docs, explain an error code, list Pincast's public apps, and tell you how to make a test app. With your test key, it registers card sets, records collects and reads them back on that test app. If you sign in with Pincast, it can list the apps you own. The server takes test keys only and refuses live keys.

The plugin is text and one connector address. It has no scripts, hooks or commands, and it installs no packages.

## Set it up

You can search the docs and look up error codes right away, with no account. To try your own cards, you need a free Pincast account:

1. Sign in at https://pincast.fm/developers/dashboard.
2. Tap **New app**, enter an **App name** and tap **Make app**. This accepts the [Pincast developer terms](https://pincast.fm/developers/terms).
3. Open the **Keys** tab and tap **Make a test key**.
4. Enter the key in this plugin's settings as **Pincast test key**.

Then give Claude a task, such as:

> Build a park trail app where people collect a card at each stop.

## Where your data goes

- `https://mcp.pincast.fm/connector`, the Pincast MCP server. Claude sends it docs searches and error codes. If you enter a test key, the plugin sends the key with every request to this server. Claude can then also send your test app's card sets, and collects for made-up test people. The server passes the key, card sets and collects to the Pincast API at `https://api.pincast.fm`.
- `https://id.pincast.fm`, Pincast's sign-in, only if you ask Claude to list the apps you own.

The app you build is separate from the plugin. Its server calls `https://api.pincast.fm` with its own key. It sends your card sets and, each time a person collects a card, which card, when, and that person's ID (a guest ID until they sign in). When a person signs in with Pincast, it also sends their ID token.

Pincast runs all of these addresses. The privacy policy is at https://pincast.fm/privacy.

## Examples

Each of these apps has its own way to check that a person is at the place:

- [Park trail](https://github.com/pincastFM/pincast-park-trail-example): the server checks that the phone is within 60 m of the stop.
- [Mural walk](https://github.com/pincastFM/pincast-mural-walk-example): the person types or scans the code on the plaque beside the mural.
- [Tour stamps](https://github.com/pincastFM/pincast-tour-stamps-example): a guide holds up a QR stamp that lasts ten minutes, and the whole group scans it.

## About this branch

This branch holds the plugin for Claude's directory. The repository's main branch holds a different edition for other coding agents, which uses Pincast's command-line tool. This plugin doesn't include or call that tool.

## Cost

Building on Pincast is free: keys, sign-in, test apps and a listing in Pincast's public app directory cost nothing.

## Help

Write to support@pincast.fm, or open an issue in this repository.

## License

MIT. See [LICENSE](LICENSE).
