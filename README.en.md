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

Werewolf is a Discord bot for playing Werewolf without anyone having to narrate. It deals the roles by direct message, runs night and day in a channel on your server, counts the votes and saves the result. You can play in English or Spanish.

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en/partida/ejemplo"><picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/partida/repeticion-dia-en.gif">
    <img src="assets/partida/repeticion-noche-en.gif" alt="Animated replay of a made-up game with eight players: two nights, two votes and a village win" width="100%">
  </picture></a>
  <br><sub>Replay of a made-up game with eight players. <a href="https://werewolfdashboard.vercel.app/en/partida/ejemplo">Open it on the website</a> and go at your own pace.</sub>
</p>

## Get started

1. [Add the bot](https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384) to your server.
2. Pick the game channel with `/channel`.
3. Open a lobby with `/start`. Everyone else joins with the button or `/join`.

`/help` lists every command. Most of them also work by mentioning the bot or with the `ww!` prefix, which each server can change.

<details>
<summary>Which permissions does the bot ask for?</summary>

It does not ask for Administrator.

- **View channels, send messages, embed links and read message history.** To run the game and the votes.
- **Manage roles.** For the "Playing" role, streak roles, muting eliminated players and locking the channel when a phase calls for it.
- **Manage messages, pin messages and add reactions.** To pin the lobby and the votes, and to answer some commands with a reaction.
- **Mention @everyone, @here and all roles.** So that `/mention` can ping the configured role even if it is not mentionable.
- **Send messages in threads.** In case a game is played in a thread.
- **Create Events.** For scheduling games with `/schedule`. If the bot is already on your server, check this permission before scheduling the first game.

The `ww!` prefix needs the privileged *Message Content* intent. The bot reads the text only to recognise commands and does not store it.

If the game channel has its own permissions, for example because it is private, give the bot's role access to it.
</details>

<details>
<summary>What data does it keep?</summary>

Discord identifiers (user, server, channels and roles), the public name shown in the rankings, game statistics and each server's settings. It does not keep chat messages. If an admin turns on the UnbelievaBoat economy, its token is stored encrypted.

Details are in the [privacy policy](https://werewolfdashboard.vercel.app/en/privacy) and the [terms](https://werewolfdashboard.vercel.app/en/terms). To have your data deleted, or for any question, use the contact on the [website](https://werewolfdashboard.vercel.app/en).
</details>

<details>
<summary>Can I schedule a game?</summary>

Yes. Anyone with the **Manage Events** permission can plan it in the dashboard and create the Discord event with `/schedule`. About ten minutes before the game, the bot posts a reminder in the channel, which has to be public, and can mention up to 40 people who selected "Interested".

Selecting "Interested" does not reserve a seat: you still have to join the lobby with the button or `/join`. The host joins automatically only if listed among the interested people.
</details>

## How a game works

Each player gets a role by direct message. Night and day then take turns until one side wins.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/noche.png" alt="A wolf howls on a rock in front of the full moon" width="100%"><br><b>Night</b><br>Roles with a power act in private: they investigate, protect or attack.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/dia.png" alt="The sun rises behind the village church" width="100%"><br><b>Day</b><br>The village finds out who died and debates in the channel.</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/votacion.png" alt="Five villagers point at each other on top of a hill" width="100%"><br><b>Vote</b><br>Everyone votes on who to eliminate. Once they fall, their role is revealed.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/final.png" alt="Three villagers celebrate their win with torches" width="100%"><br><b>End</b><br>The first side to meet its goal wins.</td>
  </tr>
</table>

If you forget your role or lose the night menu, `/myrole` tells you who you are, which phase the game is in and what you have to do. Only you can see it.

## Modes

| Mode | Players | What changes |
|---|---|---|
| **Ranked** | 5 to 20 | Counts towards the server ranking. Votes are always anonymous and there can be streak rewards. |
| **Casual** | 5 to 20 | The same rules and the same deck, with nothing at stake. Anonymous voting is optional. |
| **One&nbsp;Night** | 3 to 10 | One night, one debate and one secret vote, with its own roles. At the end the bot tells who stole, who swapped cards and who voted for whom. |

## The 28 roles

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en/roles"><img src="assets/roles/retratos.png" alt="Pixel art portraits of the 28 roles: the pack, the ones on their own and the village" width="100%"></a>
</p>

There are 22 in the village, 4 in the pack and 2 on their own. The bot builds the deck from the number of players, so they do not all come up in every game.

The [encyclopedia](https://werewolfdashboard.vercel.app/en/roles) covers the 28 classic roles and the 11 One Night roles, each with a tip. [Meta and balance](https://werewolfdashboard.vercel.app/en/meta) shows how often each role comes up at each table size.

## Dashboard

You sign in to the [dashboard](https://werewolfdashboard.vercel.app/dashboard) with your Discord account. For each server it has your statistics, your achievements, the leaderboard and the game history. You can watch finished games again step by step; the replay shows only what was public, and only members of the server can see it.

Server admins change the settings there, without commands:

- the game channel and the role that `/mention` pings;
- a "Playing" role during the game and roles for win streaks;
- muting eliminated players and locking the channel during the vote or at night;
- UnbelievaBoat coins as a reward.

For the bot to give out a role, its own role has to be higher in the server's list.

## Under the hood

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/arquitectura-light-en.svg">
    <img src="assets/diagrams/arquitectura-dark-en.svg" alt="The bot, in Python, runs the games on Discord and stores the data in PostgreSQL. The website and dashboard, in Next.js, use that same database and Discord sign-in." width="600">
  </picture>
</p>

- The bot is written in Python with discord.py. The website and dashboard use Next.js 16 and React 19.
- Games are saved as they are played. If the bot restarts, it picks up from the last saved point.
- If the bot is missing a Discord permission, the game goes on and the failure is logged.
- Every change goes through automated tests and a game simulation before it is released.

The [technical case](docs/technical-case.md) describes five real problems from the project, how they were solved and which limits remain.

The source code is private; this repository presents the project. What is new in each version is in the [changelog](https://werewolfdashboard.vercel.app/en/cambios), and the [service status](https://werewolfdashboard.vercel.app/en/estado) says whether the bot, the database and the website are responding.

<p align="center">
  <img src="assets/brand/app-icon.png" width="56" alt="Werewolf icon: a howling wolf in front of a full moon"><br>
  <sub>© 2026 Werewolf. All rights reserved.<br>
  Independent project, not affiliated with Discord or UnbelievaBoat. Discord is a trademark of Discord Inc.</sub>
</p>
