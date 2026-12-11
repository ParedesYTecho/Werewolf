# Technical case: Werewolf

[Back to README](../README.en.md) · [Español](caso-tecnico.md)

Werewolf is a Discord bot for playing the social-deduction game Werewolf without a human narrator, with a web dashboard and a shared database. The source code is private. This page describes five real problems from the project, how they were handled, and which limits remain. It publishes no usage figures.

## Architecture in brief

- **Bot:** Python and discord.py. Each game lives in the channel where it was opened. Game state (players, phase, votes) is kept apart from the commands that drive it and from the engine that advances it.
- **Roles as strategies:** each role is a class with its own night logic instead of a long chain of conditionals, so adding or changing a role does not require touching the game loop.
- **Data:** Supabase (PostgreSQL), with the bot and the dashboard reading and writing the same schema.
- **Dashboard:** Next.js 16 and React 19 with Discord sign-in.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/arquitectura-light-en.svg">
    <img src="../assets/diagrams/arquitectura-dark-en.svg" alt="Architecture: Discord and the bot (Render) talk to each other; the bot and the dashboard (Vercel) share the Supabase database; the dashboard uses Discord sign-in." width="100%">
  </picture>
</p>

## 1. Computed decks instead of fixed presets

A fixed role split works for eight players and breaks at twenty. The bot builds the deck from the player count and what each role contributes, applies rules that reject unplayable combinations, and reserves three center cards for the roles that use them. The cap is 20 players (23 cards including the center ones).

To avoid relying on intuition, a Monte Carlo simulation plays games with heuristic agents and measures how each side wins at each table size. It runs as part of every pull request's checks. It measures deck tendencies, not the quality of a game played by people.

## 2. Per-server isolation

Statistics, achievements and configuration are stored per server: the key of every statistics table includes the server identifier. Even so, a project review found an isolation bug: changing the anonymity setting in one server could alter games in progress in other servers.

The bug was first reproduced with a failing test and only then fixed. The setting now affects only the server that edits it and no longer de-anonymises a Ranked game already under way. The test stays as a regression guard.

## 3. A bot that mutes itself

The bot is invited without the Administrator permission, which has a side effect: to lock a channel during voting, the permission to send messages is removed for everyone, and the bot loses its ability to speak as well.

The fix is to grant the bot that permission in the channel before locking it. If Discord refuses, the lock is skipped: a game with an open channel is preferred to a game without a voice. The invite link and the dashboard share a single permission definition so they cannot drift apart.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/canal-light-en.svg">
    <img src="../assets/diagrams/canal-dark-en.svg" alt="Channel lock: the bot grants itself permission to write before locking; if Discord refuses, the channel stays open." width="100%">
  </picture>
</p>

## 4. Discord IDs and JavaScript

Discord identifiers exceed the largest integer JavaScript can represent exactly (2^53). Parsing them with plain JSON rounds them and points at the wrong server or user. The dashboard handles those values as strings from read to write, with reads and writes that preserve the exact value.

## 5. Memory that only went up

On the hosting charts, the bot went from 226 to 478 MB in three days. The plan's limit is 512: once it gets there the process restarts and cuts off any game in progress.

Discord messages and the member cache were the first suspects. A test bench with 46,000 simulated members and 100,000 messages ruled them out: memory did not move. Running the queries the bot sends to the database every few seconds did make it grow, but only on the exact Python version the host was using (3.14.3):

| 4,000 queries | Python 3.14.3 | Python 3.14.6 |
|---|---|---|
| Memory at the start | 118 MB | 118 MB |
| Memory at the end | 145 MB and rising | 121 MB, steady |

Python 3.14 introduced an incremental garbage collector that its authors withdrew in 3.14.5 for this very reason. Each query leaves objects that point at one another, and that collector never got around to freeing them. The host was picking the version on its own; a file in the repository now pins it, and the automated checks use the same one.

## Testing and continuous integration

Every change lands through a pull request. A GitHub Actions workflow checks syntax, imports the bot (which registers every command), runs the test suite and a Monte Carlo simulation, and passing is required to merge. Confirmed defects get a regression test. Two examples: game saving used to give points and achievements to Casual and One Night, which do not score, and the bot could overwrite a setting just saved from the dashboard with a stale copy. Every write now checks a configuration revision and retries if someone else wrote first.

The rules in the rulebook are written as tests. To check that those tests are worth having, a tool breaks each rule on purpose and confirms that some test fails. Another suite generates random nights and verifies that the outcome always meets the same conditions. Day and voting in the classic mode are tested end to end with the real vote menu, and some tests run two games at once to check that they do not mix. Database queries and constraints are tested against a PostgreSQL instance running in memory.

What this does not prove: a green test run does not mean the game is fully tested. There are no tests against real Discord, the simulations use heuristic agents, and coverage is not measured.

## Known limits

If the bot restarts in the middle of a game, it resumes from the last saved point, One Night included, and tests check this stage by stage. Some things do not come back: a lobby that had not started is lost, and if the restart happens during the day, the debate and the vote start over.
