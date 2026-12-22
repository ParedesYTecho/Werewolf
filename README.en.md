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
  <a href="docs/technical-case.md">Case study</a>
  &nbsp;·&nbsp;
  <a href="README.md">Español</a>
</p>

Werewolf is a Discord bot for playing Werewolf without anyone having to narrate. A few players are secretly werewolves and attack at night; by day, the village argues and votes to find them.

The bot deals the roles in private, runs night and day in a channel on your server, counts the votes and saves the result. You can play in English or Spanish. The source code is private; this repository presents the project.

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en/partida/ejemplo"><picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/partida/repeticion-movil-dia-en.gif">
    <source media="(max-width: 600px)" srcset="assets/partida/repeticion-movil-noche-en.gif">
    <source media="(prefers-color-scheme: light)" srcset="assets/partida/repeticion-dia-en.gif">
    <img src="assets/partida/repeticion-noche-en.gif" alt="Animated replay of a made-up game with eight players: two nights, two votes and a village win" width="100%">
  </picture></a>
  <br><sub>You play on Discord. This is a made-up game replayed on the website, with the roles in view. <a href="https://werewolfdashboard.vercel.app/en/partida/ejemplo">Open it</a> and go at your own pace.</sub>
</p>

## Get started

1. [Add the bot](https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384) to your server.
2. Type `/start` in the channel where you want to play. Everyone else joins the lobby with the button or `/join`.
3. With at least 5 players (3 for One Night), whoever opened the lobby presses "Start game". If nobody does, it starts on its own after 5 minutes; without enough players, it is cancelled.

In Ranked and Casual, everyone needs to have direct messages open. That is how the roles arrive, and anyone who cannot receive theirs is out of that game.

The bot starts in Spanish if your Discord server is in Spanish, and in English otherwise. You can change the language with `/setup` or in the dashboard. To keep games in one channel, an administrator can set it with `/channel`.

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

The `ww!` prefix needs the bot to be able to read message content (Discord's *Message Content* option). It uses it to recognise commands and does not store the text. Whatever a werewolf writes to the bot by direct message at night is passed on to their pack, and is not stored either.

If the game channel has its own permissions, for example because it is private, give the bot's role access to it.
</details>

<details>
<summary>What data does it keep?</summary>

Your Discord ID and name, what happens in each game (roles, votes and result), each server's settings with its channels and roles, the reports you send and a few days of technical logs. It does not keep what you write in chat. If an admin turns on the UnbelievaBoat economy, its token is stored encrypted.

Details are in the [privacy policy](https://werewolfdashboard.vercel.app/en/privacy) and the [terms](https://werewolfdashboard.vercel.app/en/terms). To have your data deleted, or for any question, use the contact on the [website](https://werewolfdashboard.vercel.app/en).
</details>

<details>
<summary>Can I schedule a game?</summary>

Yes. With the **Manage Events** permission, `/schedule` creates the Discord event. If you also manage the server, the dashboard helps you pick the time and the channel, and then you confirm in Discord with that command. The channel has to be public. About ten minutes before the game, the bot posts a reminder there and can mention up to 40 people who selected "Interested". At the set time it opens the lobby.

Selecting "Interested" does not reserve a seat: you still have to join the lobby with the button or `/join`. Whoever scheduled the game goes straight in if they selected it.
</details>

## How a game works

In Ranked and Casual, each player gets a role by direct message, and night and day alternate until one side wins:

<table>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/noche.png" alt="A wolf howls on a rock in front of the full moon" width="100%"><br><b>Night</b><br>Roles with a power act in private: they investigate, protect or attack.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/dia.png" alt="The sun rises behind the village church" width="100%"><br><b>Day</b><br>The village finds out who died and what role they had, then debates in the channel.</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/votacion.png" alt="Five villagers point at each other on top of a hill" width="100%"><br><b>Vote</b><br>The player with the most votes is eliminated and their role is revealed, unless their power saves them. If there is a tie, nobody dies.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/final.png" alt="Three villagers celebrate their win with torches" width="100%"><br><b>End</b><br>The village wins by getting rid of the werewolves. The werewolves win once they match the village in number.</td>
  </tr>
</table>

If you forget your role or lose the night menu, `/myrole` tells you who you are, which phase the game is in and what you have to do. Only you can see it.

One Night is shorter: there is a single night, in which nobody dies, and you see your card by pressing a button in the channel.

## Modes

| Mode | What changes |
|---|---|
| **Ranked**<br>5&nbsp;to&nbsp;20&nbsp;players | Counts towards the server ranking. Votes are always anonymous, and the server can reward players with coins and streak roles. |
| **Casual**<br>5&nbsp;to&nbsp;20&nbsp;players | The same rules and the same deck, with nothing at stake. Anonymous voting is optional. |
| **One&nbsp;Night**<br>3&nbsp;to&nbsp;10&nbsp;players | One night, one debate and one secret vote, with its own roles. At the end the bot reveals who stole, who swapped cards and who voted for whom. |

## The 28 roles

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/en/roles"><img src="assets/roles/retratos.png" alt="Pixel art portraits of the 28 roles: the pack, the two who play for themselves and the village" width="100%"></a>
</p>

The first four are the pack. The next two, the White Werewolf and the Tanner, each play for themselves, and the other 22 side with the village. The bot builds the deck from the number of players, so they do not all come up in every game.

The [encyclopedia](https://werewolfdashboard.vercel.app/en/roles) covers the 28 classic roles and the 11 One Night roles, each with a tip. [Meta and balance](https://werewolfdashboard.vercel.app/en/meta) shows how often each role comes up at each table size.

## Dashboard

You sign in to the [dashboard](https://werewolfdashboard.vercel.app/dashboard) with your Discord account. For each server you can see your statistics, your achievements, the leaderboard and the game history. You can watch finished games again step by step; the replay shows only what was public, and only members of the server can see it. If a game is missing data, its summary is still there.

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/dashboard/roles-movil-dia-en.jpg">
    <source media="(max-width: 600px)" srcset="assets/dashboard/roles-movil-noche-en.jpg">
    <source media="(prefers-color-scheme: light)" srcset="assets/dashboard/roles-dia-en.jpg">
    <img src="assets/dashboard/roles-noche-en.jpg" alt="Server statistics in the dashboard: win rate and games played for each role in Ranked" width="100%">
  </picture>
  <br><sub>A server's statistics: how often each role wins and how many games it has.</sub>
</p>

Server admins change the settings there, without commands:

- the bot's language, the game channel and the role that `/mention` pings;
- a "Playing" role during the game and roles for win streaks;
- muting eliminated players and also locking the channel at night (it always locks during the vote);
- coins from UnbelievaBoat, an economy bot, for the winners of Ranked games.

For the bot to give out a role, its own role has to be higher in the server's list.

## Under the hood

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/diagrams/arquitectura-movil-light-en.svg">
    <source media="(max-width: 600px)" srcset="assets/diagrams/arquitectura-movil-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/arquitectura-light-en.svg">
    <img src="assets/diagrams/arquitectura-dark-en.svg" alt="The bot, in Python, runs the games on Discord and stores the data in PostgreSQL. The website and dashboard, in Next.js, use that same database and Discord sign-in." width="600">
  </picture>
</p>

- The bot is written in Python with discord.py. The website and dashboard use Next.js 16 and React 19.
- Games are saved as they are played. If the bot restarts, it picks up from the last saved point.
- Every change goes through automated tests and a game simulation before it is released.

The [case study](docs/technical-case.md) describes five real problems from the project, how they were solved and which limits remain.

Release notes are in the [changelog](https://werewolfdashboard.vercel.app/en/cambios), and the [service status](https://werewolfdashboard.vercel.app/en/estado) says whether the bot, the database and the website are responding.

<p align="center">
  <img src="assets/brand/app-icon.png" width="56" alt="Werewolf icon: a howling wolf in front of a full moon"><br>
  <sub>© 2026 Werewolf. All rights reserved.<br>
  Independent project, not affiliated with Discord or UnbelievaBoat. Discord is a trademark of Discord Inc.</sub>
</p>
