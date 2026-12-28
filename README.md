# AlterCPA Lite API — a skill for Claude

**Give your AI assistant the AlterCPA Lite API reference — endpoints, parameters and error codes, with OpenAPI specs — and the user guide that explains how the tracker works.**

[![License: MIT](https://img.shields.io/github/license/altercpa/skill-lite)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/altercpa/skill-lite)](https://github.com/altercpa/skill-lite/releases/latest)

**English** · [Русский](README.ru.md)

![Purr the cat runs a brass switchboard that sorts glowing click-drops into lanes — cover illustration for the AlterCPA Lite API skill](.github/assets/cover.jpg)

## What is it

[AlterCPA Lite](https://www.altercpa.pro) is a self-hosted conversion tracker for affiliate marketers.
This is a [Claude](https://claude.com) **skill** that teaches Claude its HTTP API. Ask for an
integration, a script or a report in plain words — Claude writes calls with the right endpoints,
parameters and error handling instead of guessing. Ask how the tracker itself behaves — how a flow
picks a way, what a split test does, why a visit was filtered — and Claude reads the matching page of
the user guide instead of guessing that too.

## What it covers

| Area | What you can do |
|---|---|
| **Flows, sites, domains** | tracking campaigns and split tests, site uploads and the site file manager, parked domains and their DNS |
| **Filtering and cloaking** | the filter endpoint, filter campaigns, visit journal, statistics of checked visits |
| **Blacklists** | IP, network and header block-lists |
| **Tracker data** | click registration (Click API), leads, statistics, postback templates, traffic-source books, API request and postback logs |
| **Ad-spend connectors** | cost import from Facebook, TikTok, BIGO Ads, VK, MGid, LuckyAds, Dolphin and Dolphin Cloud, FBtool, MixAdvert, AdPartner |
| **Add-on modules** | Facebook, TikTok and BIGO conversion pixels, Google Ads offline conversions, Postback 2.0 (HTTP and Telegram) — where the tracker has the module |
| **Profile, team and settings** | the API token by login and password, profile and API key reset, password recovery; creating and joining a team, its members and join key; account status and tracker settings |
| **How the tracker works** | the English user guide — flows and split tests, traffic processing methods and macros, domains, site storage and preparing sites, front servers and PrivateFlare, postbacks and pixels, goals and events, statistics and ad spend, teams, filtering and blacklists, profile and settings |
| **Add-on modules in the guide only** | Facebook comment moderation, the Telegram bot, Offio offers, the AI assistant and the second interface (inclusive design): how to use them, no API |

## Install

### Claude Code

Download [`altercpa-lite-api-skill.zip`](https://github.com/altercpa/skill-lite/releases/latest/download/altercpa-lite-api-skill.zip)
and unpack it into a skills folder:

```sh
unzip altercpa-lite-api-skill.zip -d ~/.claude/skills/     # every project
unzip altercpa-lite-api-skill.zip -d .claude/skills/       # this project only
```

On Windows unpack it into `%USERPROFILE%\.claude\skills\`.

Prefer git? Clone straight into the skills folder, and `git pull` is the whole update:

```sh
git clone https://github.com/altercpa/skill-lite.git ~/.claude/skills/altercpa-lite-api
```

### Claude.ai and Claude Desktop

In Claude's settings add a custom skill and upload the same zip.

## Try it

Nothing to call by hand — Claude loads the skill on its own whenever a request touches the
AlterCPA Lite tracker or its API. For example:

- *Write a Python script that downloads yesterday's click and lead statistics from my AlterCPA Lite tracker as CSV.*
- *How do I add an IP address to a blacklist through the API? Show me a curl call.*
- *Set up Facebook Conversions API postbacks for my flow.*
- *How does the multi-armed bandit in a split test spread traffic between the ways of a flow?*

Calls follow one pattern; the token is `{user_id}-{api_key}` from your tracker's profile page:

```
https://{tracker}/api/{app}/{func}.json?id={token}
```

## Update

Releases are tagged `vYYYY.MM.DD`. Watch the repository (*Watch → Custom → Releases*) to be
notified, then download the new zip — or run `git pull` if you cloned.

## What is inside

| Path | What |
|---|---|
| [`SKILL.md`](SKILL.md) | the skill's entry point: the rules of the API, an index of the documented functions, the guide to the user manual |
| [`references/`](references) | the reference: the common rules in `api.md`, one `api-*.md` file per API section (among them `api-profile`, `api-team`, `api-fbpix`, `api-ttpix`, `api-bgpix`, `api-gclid`, `api-p2b`) |
| [`spec/`](spec) | OpenAPI 3.1 specifications generated from the reference, one `openapi-*.json` per API section |
| [`docs/en/`](docs/en) · [`docs/ru/`](docs/ru) | the documentation in Markdown, pictures in `img/`: the user guide and the API pages. The skill reads the English user guide (the zip carries those pages, without pictures) and takes the API from `references/`. GitHub's "Source code" archives leave the pictures out too; a clone has them |

## License

[MIT](LICENSE) — use it, copy it, change it, ship it.

The mascot artwork in [`.github/assets/`](.github/assets) is © AlterCPA and is not covered by the MIT license.
