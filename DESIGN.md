# Nibble design

Nibble is a virtual pet that lives in your terminal and feeds on your GitHub activity. It eats when you contribute, stays healthy while your CI passes and gets happier the longer you keep a streak going. If you stop working on your projects, it eventually dies.

The idea is to give people a small, visible reason to keep their side projects alive.

## Principles

- No background process. Stats are computed from timestamps every time you open the pet.
- All data comes from GitHub, so nobody has to change how they work.
- Installation is a single binary, built and published with GoReleaser.
- The UI is text only, without emojis.

## Stats

### Food

Food tracks how much you contribute. It is computed from the `contributionCalendar` field of the GraphQL API, which returns a contribution count per day.

The food level goes from 0 to 100:

- Each contribution adds 20 points, up to 50 points per day. The daily cap keeps people from gaming it with empty commits.
- The level drops by 15 points per day.
- Below 30 the pet is hungry. At 0 it dies.

A busy day keeps the pet fed for a few days, so missing one day is not a problem. All values can be changed in the config file.

### Health

Health follows the GitHub Actions runs of the repos the user chooses to watch:

```
GET /repos/{owner}/{repo}/actions/runs?branch=<default>&per_page=5
```

- If the latest run passed, the pet is healthy.
- If it failed, the pet is sick. Several failed runs in a row make it very sick.
- Health keeps going down while the build stays broken, and recovers once a run passes again.
- A repo without workflows counts as neutral, and the pet suggests adding CI.

Repos are added with `nibble watch owner/repo`. Runs can optionally be filtered by workflow name, for repos where some workflows are not tests (deploys, linters, etc.).

### Mood

Mood depends on your streak, the number of consecutive days with at least one contribution. If you haven't contributed today yet, the streak counts from yesterday so it doesn't reset in the morning.

| Streak | Mood |
|---|---|
| 0 to 6 days | Neutral |
| 7 to 29 days | Happy |
| 30 days or more | Very happy |

When a streak breaks, the pet stays sad for 2 days. The best streak is saved.

Food and mood both come from the contribution calendar but measure different things. Food is about volume and tolerates skipped days. The streak is about consistency and resets after one day without contributions. If you commit on Monday and Wednesday, the pet is well fed but the streak goes back to 1.

### Death

When food reaches 0 the pet dies and Nibble shows a tombstone with how many days it lived and its best streak. `nibble new` starts a new pet in the neutral state.

## What the pet looks like

The pet shows one sprite at a time, picked from its most serious state:

```
dead > sick > hungry > sad > happy > neutral
```

Stat levels are shown as bars next to the sprite, along with a short message. There is no separate sprite for "very happy"; it uses the happy sprite with a different message.

## Commands

| Command | Description |
|---|---|
| `nibble` | Full view with the sprite, three stat bars, streak and a message |
| `nibble --mini` | One line for the shell prompt, e.g. `(•ᴥ•) [###--] ★12`, where `★12` is the streak. It only reads the cache, so it's fast |
| `nibble auth` | Saves a GitHub token |
| `nibble watch <owner/repo>` | Adds a repo to the health check |
| `nibble unwatch <owner/repo>` | Removes a repo from the health check |
| `nibble new` | Creates a new pet after the previous one died |

## Authentication

Nibble looks for a token in this order:

1. The `GITHUB_TOKEN` environment variable.
2. A token saved with `nibble auth`.
3. The GitHub CLI, through `gh auth token`. Users who are already logged in with `gh` don't need to set anything up.

If none is found, Nibble asks the user to run `nibble auth`.

`nibble auth` opens the GitHub page for creating a fine-grained token, which only needs read access to `Actions` and `Metadata`. The user pastes the token, Nibble checks it against the `/user` endpoint and stores it in the OS credential store (Windows Credential Manager, macOS Keychain or Linux Secret Service) using `go-keyring`. `nibble auth --logout` deletes it.

The token is never written to Nibble's config files and is only sent to `api.github.com`. If it expires or becomes invalid, Nibble asks the user to run `nibble auth` again.

Contributions to private repos only show up in the calendar if the user has enabled "Private contributions" in their GitHub profile settings.

## Files

Everything is stored in `~/.config/nibble/`:

| File | Contents |
|---|---|
| `state.json` | Pet name, birth date, best streak, whether it's dead, watched repos |
| `config.json` | Thresholds and `streak_icon` (defaults to `★`; can be set to `*` for terminals without Unicode support, or to a fire glyph for Nerd Font users) |
| `cache.json` | Last API response and when it was fetched. Refreshed after about 10 minutes |
| `skins/<name>.txt` | Custom ASCII sprites |

A skin file has one section per state: `[neutral]`, `[happy]`, `[sad]`, `[hungry]`, `[sick]` and `[dead]`. Each section contains the full sprite and a `mini:` line for the one-line view. If no skin is set, Nibble uses the default one.

## Out of scope

Nibble won't have a server, notifications or support for multiple pets.

## Code layout

```
nibble/
  main.go
  internal/github/   auth and API client
  internal/pet/      stat calculations (pure functions, easy to test)
  internal/store/    state, config and cache files
  internal/ui/       Bubble Tea views (full and mini)
  skins/default.txt
```
