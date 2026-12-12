# Pincast skill for coding agents

Your coding agent can build a scavenger hunt, a walking tour, a park trail or a mural walk where people collect a card at each place they find. With this skill it builds them on Pincast: your app decides when a person is at a place, and Pincast records the card and keeps each person's cards, so the app needs no cards table or collections table of its own.

```sh
npx skills add pincastFM/pincast-skills
```

The `skills` command installs it for the coding agent you use, such as Claude Code, Codex or Grok Build (formerly Cursor). You need no Pincast account: your agent makes a test app without one.

## As a Claude Code plugin

In Claude Code you can add it as a plugin instead:

```
/plugin marketplace add pincastFM/pincast-skills
/plugin install pincast@pincast
```

The plugin holds the same skill and connects the Pincast MCP server at `https://mcp.pincast.fm/mcp`. With it, your agent searches the Pincast docs, looks up an error code, makes a test app, and sends and reads its card sets and collects. The server takes test keys only.

## As a Grok Build plugin

In Grok Build you can add it as a plugin instead. The plugin holds the same skill and connects the Pincast MCP server at `https://mcp.pincast.fm/mcp`. Clone this repository into `~/.cursor/plugins/local/pincast`, run **Developer: Reload Window**, and open **Customize**, where the `pincast` skill and the `pincast` MCP server now appear. On an Enterprise plan, local plugins are off by default.

To update it, pull the latest commit in that folder and reload the window again.

## What your agent does with it

- Makes a test app with no account: `npx @pincast/cli init my-app`. The command saves the key in `.env` and never prints it.
- Registers the app's card set and records a first card for a test person.
- Calls the Pincast API from your server only, which reads the key from the environment.
- Uses the `pincast` command on your machine or in CI, and the typed package `@pincast/api` in your server code.

Guides: [the MCP server](https://docs.pincast.fm/guides/mcp-server), [the pincast command](https://docs.pincast.fm/guides/pincast-command), [the typed package](https://docs.pincast.fm/guides/typed-package).

## Where your data goes

The skill and the plugin send data to these addresses and no others:

- `https://mcp.pincast.fm/mcp`, the Pincast MCP server and the connector the plugin declares. Your agent sends it docs searches and, with a test key, its test app's card sets and collects. It takes test keys only.
- `https://api.pincast.fm`, the Pincast API. Your app's server and the `pincast` command (`npx @pincast/cli`) send it your key, your card sets and your collects. Your server also sends the id.pincast.fm ID token of each person who signs in.
- `https://docs.pincast.fm`, the docs your agent searches and reads.
- `https://id.pincast.fm`, where the people using your app sign in, if your app offers sign-in.
- The npm registry, where your agent downloads `@pincast/cli`, `@pincast/api`, `@pincast/placecard-kit` and `create-pincast`.

`npx @pincast/cli init` saves the test key and the claim link in your app's `.env` as `PINCAST_KEY` and `PINCAST_CLAIM_URL`, and never prints the key, so the key stays out of your agent's conversation.

## Try it

Once you install the skill, give your agent a task such as:

> Build a park trail app where people collect a card at each stop.

Three example apps each check a different way that a person is at the place, then record the card with Pincast:

- [Park trail](https://github.com/pincastFM/pincast-park-trail-example): the server checks that the phone is within 60 m of the stop.
- [Mural walk](https://github.com/pincastFM/pincast-mural-walk-example): the person types or scans the code on the plaque beside the mural.
- [Tour stamps](https://github.com/pincastFM/pincast-tour-stamps-example): a guide holds up a QR stamp that lasts ten minutes, and the whole group scans it.

## Where the skill text comes from

`skills/pincast/SKILL.md` is a copy of https://docs.pincast.fm/skill.md. A GitHub Action copies it from the docs every six hours. If you find a mistake in it, open an issue in this repository.

## Cost

Building on Pincast is free: keys, the card kit, sign-in, test apps and a listing cost nothing.

## License

MIT. See [LICENSE](LICENSE).
