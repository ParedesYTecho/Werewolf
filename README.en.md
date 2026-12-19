<p align="center">
  <img src="assets/brand/banner.png" alt="Werewolf, Pueblo Duerme: forest and mountains at night, a full moon over a gothic village" width="100%">
</p>

<p align="center"><i>The village sleeps. Suspicion wakes.</i></p>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384"><b>Add to Discord</b></a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app/en">Website</a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app/en/roles">Roles</a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app/dashboard">Dashboard</a>
  &nbsp;·&nbsp;
  <a href="docs/technical-case.md">Technical case</a>
  &nbsp;·&nbsp;
  <a href="README.md">Español</a>
</p>

Werewolf is a Discord bot for playing Werewolf without a narrator. It deals roles by direct message, runs night and day in the server channel, counts the votes and keeps a per-server leaderboard. The bot and its panel work in Spanish and English: each server picks its language.

This repository is the project's showcase. The source code is private.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/brand/icons/icon-roles-ocultos.png" width="64" alt=""><br><b>28 roles</b><br><sub>Each player gets theirs in private.</sub></td>
    <td width="50%" align="center" valign="top"><img src="assets/brand/icons/icon-dia-noche.png" width="64" alt=""><br><b>Three modes</b><br><sub>Ranked, Casual and One Night.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/brand/icons/icon-votacion.png" width="64" alt=""><br><b>Voting in the channel</b><br><sub>Every day the village decides who to eliminate.</sub></td>
    <td width="50%" align="center" valign="top"><img src="assets/brand/icons/icon-jugadores.png" width="64" alt=""><br><b>5 to 20 players</b><br><sub>One Night: 3 to 10.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/brand/icons/icon-trofeo.png" width="64" alt=""><br><b>Per-server ranking</b><br><sub>Profiles, achievements and statistics.</sub></td>
    <td width="50%" align="center" valign="middle"><a href="https://werewolfdashboard.vercel.app/en/roles"><b>See all 28 roles</b></a><br><sub>Encyclopedia on the website.</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en"><picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/web/landing-dia-en.jpg">
    <img src="assets/web/landing-noche-en.jpg" alt="Werewolf website home page: “Night falls” over a forest, with the moon at night and the sun by day" width="100%">
  </picture></a>
</p>

<p align="center"><sub>The website has a night and a day phase; the switch in the header toggles between them.</sub></p>

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en/roles"><img src="assets/roles/retratos.png" alt="Twelve pixel art portraits: Werewolf, Seer, Witch, Hunter, Cupid, Knight, White Wolf, Mayor, Harlot, Fox, Big Bad Wolf and Prince" width="640"></a>
  <br><sub>Every role has its own portrait. They show on the website and in the bot's messages.</sub>
</p>

## How a game works

1. Someone opens the lobby with `/start` and the others join with `/join` or its button. The lobby also has buttons for help, for testing direct messages and, for its creator or an admin, for managing the table.
2. Each player receives a role by direct message.
3. At night, roles with abilities act. By day the village debates and votes on who to eliminate.
4. The game ends when a side meets its goal, and the bot records the result.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/ciclo-light-en.svg">
    <img src="assets/diagrams/ciclo-dark-en.svg" alt="Game cycle: lobby, role deal, then a night, day and vote loop until there is a winner; the result then goes to the ranking." width="100%">
  </picture>
</p>

If you forget your role or lose the night menu, `/myrole` shows your role, the current phase and what you have to do. Only you can see it. If the menu for your action is still open you can reopen it from there; if the phase is over, it tells you so.

Most commands work as slash commands, by mentioning the bot, or with the `ww!` prefix, which each server can change. `/help` lists them all.

Anyone with **Manage Events** can plan a game in the dashboard and create the event with `/schedule` in a public Discord channel. About ten minutes before the game, the bot posts a reminder there and can mention up to 40 people who selected **Interested**. This does not reserve a seat. The host joins automatically if listed among the confirmed subscribers. Everyone else joins the lobby with its button or `/join`.

## Modes

- **Ranked.** The classic, competitive game: always anonymous voting and the server's rewards (streaks and coins, if enabled).
- **Casual.** Same rules and deck, optional anonymity, and no server rewards.
- **One Night.** A single night, 3 to 10 players, with its own roles. You see your card with a button, and only you can see it. Everyone acts at the same time, the debate can end early once everyone is ready, and the vote is secret. At the end the bot tells what really happened: steals, swaps, final cards and who voted for whom.

The bot builds the deck from the player count and what each role contributes. The split is calculated, but how balanced a game turns out still depends on how people play.

The [role encyclopedia](https://werewolfdashboard.vercel.app/en/roles) covers the 28 classic roles and the 11 One Night roles, each with its full text and a playing tip. [Meta and balance](https://werewolfdashboard.vercel.app/en/meta) shows how often each role comes up at each table size, computed with the same deck builder the bot uses, and lets you look at a sample table.

## Dashboard

The [dashboard](https://werewolfdashboard.vercel.app/dashboard) signs in with Discord. You pick a server first, and you can star favorites or jump back to the last one you visited. For each server, everyone sees their summary, statistics, game history, achievements, leaderboard and profile. The history groups games by day, and each game has a summary built only from what was saved. When a duration is an estimate, it is marked with "≈" and left out of the averages. The look matches the website, with a night and a day mode.

If your server tracks stats, open a finished game from your history or follow the link in Discord. Only server members can watch the replay of public events. Pause, adjust the speed or jump between rounds. If the record is incomplete, the summary is still available. In the [sample game](https://werewolfdashboard.vercel.app/en/partida/ejemplo) you can also reveal the fictional players’ roles and night actions.

Server admins also see the server's summary, statistics, reports and audit log, and can change settings from the browser:

- choose the game channel and a role that `/mention` pings when a game is about to start;
- give a "Playing" role during the game, and roles for win streaks;
- mute eliminated players in the channel;
- lock the channel during the vote and, if they turn it on, during the night;
- turn on coin rewards with UnbelievaBoat.

To manage roles, the bot's own role has to sit above the ones it assigns.

## Get started

1. [Invite the bot](https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384) to your server.
2. Type `/help` to see the commands.
3. Open a game with `/start`.

<details>
<summary>Which permissions does the bot ask for?</summary>

It does not ask for Administrator.

- **View channels, send messages, embed links and read message history.** To run the game and the votes.
- **Manage roles.** For the "Playing" role, streak roles, muting eliminated players and locking the channel when a phase calls for it.
- **Manage messages, pin messages and add reactions.** To pin the lobby and the votes, and to answer some commands with a reaction.
- **Mention @everyone, @here and all roles.** So that `/mention` can ping the configured role even if it is not mentionable.
- **Send messages in threads.** In case a game is played in a thread.
- **Create Events.** For scheduling games with `/schedule`. If the bot is already on your server, check this permission before scheduling the first game.

For the `ww!` prefix, the bot uses the privileged *Message Content* intent. It reads the text only to recognise commands and does not store it.

If the game channel has its own permissions (a private channel, for example), give the bot's role access to it.
</details>

<details>
<summary>What data does it keep?</summary>

Discord identifiers (user, server, channels, roles), public names to show in the rankings, game statistics and each server's settings. It does not keep chat messages. If an admin turns on the UnbelievaBoat economy, its token is stored encrypted.

Details are in the [privacy policy](https://werewolfdashboard.vercel.app/en/privacy) and the [terms](https://werewolfdashboard.vercel.app/en/terms). To have your data deleted, or for any question, use the contact on the [website](https://werewolfdashboard.vercel.app/en).
</details>

## About the project

Werewolf is live and maintained, with bug fixes and security updates. Published changes are in the [changelog](https://werewolfdashboard.vercel.app/en/cambios), by version. The [service status](https://werewolfdashboard.vercel.app/en/estado) page shows whether the bot is connected to Discord and whether the database and the website respond.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/arquitectura-light-en.svg">
    <img src="assets/diagrams/arquitectura-dark-en.svg" alt="Architecture: Discord and the bot (Render) talk to each other; the bot and the dashboard (Vercel) share the Supabase database; the dashboard uses Discord sign-in." width="100%">
  </picture>
</p>

- Bot: Python with discord.py. Each role has its own night logic, separate from the rest of the engine.
- Dashboard: Next.js 16 (App Router) and React 19, with Discord sign-in (Auth.js).
- Data: Supabase (PostgreSQL), shared by the bot and the dashboard, with statistics stored per server.
- Balance: a Monte Carlo simulation plays games with random role splits to measure how each side wins at each table size.
- Fault tolerance: if Discord denies a permission, the game carries on and the bot logs it instead of stopping.
- Quality: every change goes through a pull request with automated checks (compilation, tests and simulation) before reaching the main branch.

The [technical case](docs/technical-case.md) describes five concrete problems from the project, how they were solved and which limits remain.

<p align="center">
  <img src="assets/brand/app-icon.png" width="56" alt="Werewolf icon: a howling wolf in front of a full moon"><br>
  <sub>© 2026 Werewolf. All rights reserved.<br>
  Independent project, not affiliated with Discord or UnbelievaBoat. Discord is a trademark of Discord Inc.</sub>
</p>
