# WarlockExpress

**Warlock summons on demand.** WarlockExpress is a World of Warcraft addon that lets you call a Warlock summon the way you would call a ride: see which Warlocks are online, where they are and what they charge, and book one with a click. Warlocks can drive too: the Drive tab runs a queue, invites riders, opens the trade for the fare and keeps a small ledger.

WarlockExpress is a fork of [Wuber](https://github.com/WuberAddon/wuber) (GPL-3.0). It works on the same network, so it gets **every request from Wuber and Wyft players too**. It adds its own backup channels, so WarlockExpress players still find each other when Wuber's channels are locked, full or down.

Summons are paid for in game gold between players. WarlockExpress never takes or moves gold by itself, and never sends a chat line without a click of yours, except the optional auto-reply a driver switches on.

## What is different from Wuber
- **One network, more requests.** WarlockExpress speaks Wuber's protocol (prefix `WUBER`, protocol level 4.2.0) on Wuber's own channels. Wuber and Wyft riders see WarlockExpress drivers, and WarlockExpress sees their drivers and requests.
- **Backup channels.** Besides Wuber's channels, WarlockExpress holds one hidden `WExpress` channel per faction while you use it: `WExpressAH`, `WExpressBH`, `WExpressCH`… (Horde) and `WExpressAA`, `WExpressBA`… (Alliance). Every channel message is copied there. A name that is passworded, refuses you or stays silent is skipped for 30 minutes, and the next letter is used. The code is in `WarlockExpress/Net/Express.lua`.
- **A new look.** The default theme is *Express*: shadowflame purple with fel-green and soulfire-gold highlights, with new icon and art. The other themes are still in Settings, Window, Theme.
- **Its own name.** Type `/wx` or `/wexpress`. Saved data is `WExpressDB`, so WarlockExpress keeps its own settings.

Run only one of Wuber, Wyft or WarlockExpress at a time: they answer the same requests.

## Install
1. Download `WarlockExpress-<version>.zip` from the [Releases](https://github.com/WarlockExpress/WarlockExpressAddon/releases) page.
2. Unzip it so that the folder `WarlockExpress` sits inside your game's `Interface\AddOns` folder.
3. Start the game, tick WarlockExpress on the AddOns list and type `/wx`.

Useful commands: `/wx drive`, `/wx price`, `/wx ping`, `/wx map`, `/wx minimap`, `/wx status`, `/wx tips`, `/wx why`, `/wx bug`, `/wx test`.

## Run the checks
The tests run the whole addon against a fake copy of the game's API. You need Lua 5.1 (not LuaJIT) and Python 3.

    lua5.1 tools/check.lua                       # syntax, globals and bytecode
    lua5.1 tests/run.lua "express:"              # only tests whose name contains the text
    WUBER_LUA=lua5.1 bash tools/suite-par.sh .   # the whole suite in parallel shards (WUBER_SHARDS=n for fewer)

## Releases
Releases are built by GitHub Actions (`.github/workflows/release.yml`). Push a tag `v<version>`, for example `v0.0.1`. The workflow checks that the tag matches `## Version` in `WarlockExpress/WarlockExpress.toc` and `W.APP_VERSION`. It then runs the checks, builds `WarlockExpress-<version>.zip` and publishes a GitHub release with the notes from `CHANGELOG.md`. You can also start it by hand from the Actions tab (Run workflow, with a version).

## Layout
- `WarlockExpress/`: the addon (Core, Net, Drive, UI, FX, Theme, Media).
- `tests/`: the fake game (`tests/harness.lua`) and the tests.
- `tools/`: checks, and the scripts that draw the textures (`tools/brand/make_art.py` draws WarlockExpress's own art).
- `lab/`: an in-game test addon for what only the real game can show.

## Licence and credits
GNU General Public License, version 3 only (GPL-3.0-only; see `LICENSE`). WarlockExpress is based on Wuber by Anita Lift. See `NOTICE` for what was changed and for the third-party material (Inter font, SIL OFL 1.1). WarlockExpress is not made, endorsed or supported by the Wuber authors or by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.
