# LW Alliance Helper website project context

Public-facing GitHub Pages site for **LW Alliance Helper** (the
Discord bot). Hosted at <https://lwalliancehelper.com>.

**This file carries context across chat sessions.** New chats in this
repo auto-load this. Companion repo: `../lw-alliance-helper-bot` (the
bot itself) has its own `CLAUDE.md` with bot-side conventions.

---

## Working agreement

- **Solo project.** Push directly to `main`. Always fast-forward
  merge. No PRs unless explicitly asked.
- **Commit messages:** use HEREDOC. No `Co-Authored-By` / attribution
  trailer; the user opted out of it. Matches the bot repo's rule.
- **Never amend**, always make a new commit.
- GitHub Pages auto-rebuilds on push to `main`. No build step.
- **No time estimates, no S/M/L sizing.** Frame any proposal or
  audit-style fix list by *what changes for users* and *why it
  matters*, not by hours or effort buckets. This is a side project
  work takes however long it takes; don't pad write-ups with
  scope-of-work framing.

---

## Repo layout

| File | Role |
|---|---|
| `index.html` | Landing page. Hero, feature overview, day-to-day quick reference table, troubleshooting. Includes the auto-updating alliance-count badge. |
| `setup.html` | Step-by-step setup guide. Inviting the bot, sharing the Sheet, walking through each `/setup` feature wizard. |
| `commands.html` | Every slash command grouped by feature (📣 Events, 🚂 Train, 🎂 Birthdays, ⚔️ DS, 🏜️ CS, 📋 Survey, 📈 Growth, 💎 Member Sync, 🔧 Utilities). |
| `app.html` | Introduces the LW Alliance Helper app (https://app.lwalliancehelper.com): how leadership links the server, what members and leadership get, and the one Premium part (uploading screenshots for a game profile). Linked from every page's header and footer. |
| `pricing.html` | Free vs Premium comparison. Plan cards + full feature comparison table + Premium-only features. |
| `privacy.html` / `terms.html` | Legal. |
| `assets/` | Logo, premium icon, `nav.js`, `stats.json` (alliance count, and the release the bot is running). |
| `styles.css` | All styling. |

`stats.json` is updated daily by `stats_publisher.py` in the bot repo
via the GitHub Contents API. The home page's "Latest bot release" line is
written into `index.html` so it always shows, and the `version` /
`released` pair in `stats.json` replaces it once the bot has published
one. Set the written version and date at each release.

**The "Latest app release" line under it is written by hand only.** Set
it at every release of the LW Alliance Helper app (the app's
`package.json` version, and the day it reached production). The app's
`/api/health` returns its version but doesn't allow other sites to read
it, so the page can't fill it in itself until the app allows
`lwalliancehelper.com` to. The "Full release notes" link under both
lines is an invite to the Community Server's #changelog, where Kevin
posts both bot and app release notes (Kevin, 2026-11-09). Never link
the app's or bot's GitHub Releases: both repos are private.

**Support is the Community Server and email, never a GitHub link.**
The bot's repo is private, so a link into it is a 404 for a visitor.
There is no "Report an issue" or "Roadmap" link. Questions and data
removal requests point at the Community Server (a channel invite where
one channel is meant) or `lwalliancehelper@gmail.com`.

---

## Conventions

### Content principles

- **Mirror the bot's reality.** When the bot adds a slash command or
  changes a wizard step, both `commands.html` and `setup.html` need
  to reflect it. Don't let docs drift.
- **End-user audience.** `index.html` / `setup.html` /
  `commands.html` / `pricing.html` are written for alliance leaders
  (the customers), not developers.
- **Every public mention of a feature or command should be
  consistent.** If `setup.html` says a wizard has 8 steps, the
  bot's wizard prompts must say "Step X of 8", not 7.
- **Feature gating is shown explicitly.** Premium-only features
  carry the 💎 prefix. Free-tier capabilities are unmarked.

### When the bot ships a change

The bot's `CHANGELOG.md` is the source of truth for *what shipped*.
After a feature lands in the bot:

1. Check `commands.html`: does any command name, description, or
   gating line need updating?
2. Check `setup.html`: does any wizard step description need
   updating? (Step counts especially.)
3. Check `index.html`: does the feature appear in the day-to-day
   quick-reference table?
4. Check `pricing.html`: does the free/premium split need
   adjusting?
5. Skip cosmetic-only bot changes. Only update for behaviour or
   surface changes the user can see.

---

## Recent shipped highlights

| Branch / commit | What |
|---|---|
| `release/1.14.0` | Bot 1.14.0: two trains a day on Commands and Setup (send times, the timing choice, the nudge, the swap button, No second train, the opt-in conductor DM, the train wizard's 10 steps), birthdays taking the first or second train, and Leadership Duties' **Remove assigned leadership member** with what happens when someone loses the leadership role. The Schedule overview button's emoji now matches the bot. |
| `app-launch` (2026-11-09) | The LW Alliance Helper app's public launch. New `app.html` (an App link in every header and footer), the app on the home page, pricing (the app in Free; uploading screenshots for a game profile in Premium), the league guide, `/vs` on Commands and Setup (Planner setup, Link this server, My plan, the two opt-in posts), and a privacy part on what the app receives and keeps. Rides on `catchup-1.11.3`, the approved #807 and 1.11.3 copy. The home page's written release line is 1.11.4. All copy signed off by Kevin. |
| `release/1.11.2` | Setup and Commands follow the released Leadership Duties flow: separate leadership expectations and member descriptions, the named Duties Sheet tab, and config export/import. Storm setup includes the Results tab saved from the alliance app. Privacy describes duty assignments in both the Sheet and the bot, with assigned members excluded from config exports. The home page's written release line is 1.11.2. |
| `release/1.10.4` | Bot 1.10.4: the site follows the bot's wording sweep. "Select" replaces "Click" for controls (the "one-click" feature phrases stay), "start date" replaces "anchor date", button labels are in sentence case, and "guild" is "server" (the legal pages say "Discord Server ID" and "Discord Server name"). The storm sections describe the hub's **📅 Currently editing** dropdown and the storm list behind **✏️ Record attendance**, and four storm button emoji and two stale `/setup` button names were corrected to match the bot. The home page's written release line is set here at each release. |
| `release/1.10.0` | Bot 1.10.0: **Leadership Duties** (💎, `/duties`) added to commands, setup, index (feature paragraph + day-to-day row), pricing (Premium card, comparison row, Premium-only row) and privacy (what the duty list stores, including a departed member's name kept with their open position). Merges alongside the bot's 1.10.0 release. |
| `release/1.5.6` (catch-up) | Caught the site up to bot 1.4.3 → 1.5.6 after a long drift. `/train` documented as a single **hub** (was `/train overview`/`log`/`birthdays`, removed in bot 1.5.0); added **Conductor Rotation** (free, opt-in) to commands/setup/index/pricing. New **Profession Buddy System** section across all four pages (free lookup + manual; 💎 auto-assign / re-pair / self-service buttons / buddy DMs). New **Member Stats** (`/my_stats`, `/member_stats`, free). New **Outage catch-up** blurb (automatic, free). `/events` hub carried forward from the stranded `release/1.4.3` commit. Comparison table + plan cards + day-to-day table + troubleshooting all updated; three stale `/train log` refs fixed. |
| `release/1.4.0` (shipped) | Bot 1.4.0 sweep: every `/setup_*` collapsed into `/setup` hub; `/events`, `/train`, `/survey`, `/growth`, `/config`, `/premium`, `/members`, `/admin` all became command groups (e.g. `/survey post`, `/growth breakdown`); `/desertstorm` and `/canyonstorm` became event hubs with 11-button grids replacing every prior subcommand. Premium storm structured-flow feature set added (sign-up polls, roster builder with auto-fill, attendance tracking, roster history, image rendering). README replaced with a stub; legal pages bumped. |
| _previous_ | Bot 1.2.0: added Growth Breakdown (Free button + 💎 `/setup_growth_breakdown` customisation), Shiny Tasks daily announcement, Data Portability (`/export_config` + `/import_config`). Setup, commands, index, pricing all updated. |
| `799f00e` | Wizard step for alliance-customisable DM bodies (Train, Birthdays, DS reminder) |
| `b5b569a` | Catch up: added Member Roster Sync section, `/cancel` to troubleshooting, Reference IDs note |
| `b85be98` | Typography polish + alliance count badge relocation |
| `7241af8` | Privacy + Terms cover roster sync, DMs, Premium |

Total content: ~700 lines across the 4 main pages (1.4.0 expands this).

---

## Strategic notes

These mirror the bot repo's `CLAUDE.md`:

- **English only.** No localisation work until/unless the bot
  signals it (non-English alliances installing but not converting).
- **Pricing language:** single Premium tier at $4.99/mo. The
  pricing page calls out that this is via Discord App Subscriptions.
  Don't draft copy for tiers that don't exist.
- **Attribution footer feature** (a planned post-first-customer
  bot feature where public posts get a small "Sent via LW Alliance
  Helper" credit): when this ships in the bot, mention it on
  `setup.html` so leadership knows it's there + how to turn it off.

---

## Cross-repo coordination

When a change requires both repos:

1. Ship the bot change first (with tests passing).
2. Update the website to match.
3. Two separate commits, two separate fast-forward merges, two
   separate `push` calls.
4. The website always lags slightly. That's fine because GitHub
   Pages is rebuilt on push but the bot deploy on Railway happens
   on its own cycle.

For pure-website changes (typography, layout, copy polish), no bot
coordination needed.

---

## Status snapshot

Live. Bot production is at **1.5.6**. The site had drifted to roughly
bot 1.4.2 content (with a stranded `release/1.4.3` commit for the
`/events` hub), so `release/1.5.6` is the catch-up branch that brings
the docs current: `/train` hub + Conductor Rotation, Profession Buddy
System, Member Stats, and Outage catch-up. Because the matching bot
releases already shipped, this is a catch-up rather than a lockstep
release; merge `release/1.5.6` to website `main` to publish. See
`../lw-alliance-helper-bot/CLAUDE.md` for the bot side.
