# Tokyo (Play here: https://birbirty.github.io/Tokyo-The-Dice-Game/)

A dice bluffing game for 2–4 players, available in 15 languages. A single file (`index.html`), no server to run.

## Game modes

- **Play vs bots**: choose 1 to 7 bots (up to 8 players in total), optionally change the number of lives and the time limits, and press Play.
- **Random players**: pick 2, 3 or 4 players, choose **Unranked** or **Ranked**, and press Find a match. You join the first public room that is waiting, or create one and wait. The match starts by itself when the room is full. Other people need to be searching at the same time.
- **With friends**: one player creates a room and shares the 5-letter code, the others enter it under Join. Rooms hold up to 8 players, bots included. The host sees a crown next to their own name (everyone can see it) and, next to every other player, a door icon to **kick** them (they can come back) and a hammer icon to **ban** them (they can't re-enter: "You have been banned from this room."). Bans are tied to the player's name and to a device ID stored in the browser, so a determined player could get around them by changing both.
  The host can also change the **number of lives** and the **time to declare / to choose** before starting. Random-player matches always use 10 lives and 10 seconds.

## Ranked mode

Ranked is available when you search for random players. Unranked matches never change your rank, and ranked and unranked players are matched in separate queues.

- **Ranks** follow the Rainbow Six Siege ladder: Copper, Bronze, Silver, Gold, Platinum, Emerald, Diamond and Champion. Rank names are translated into every supported language. Every tier except Champion has five divisions, from V up to I. Everyone starts at Copper V.
- **Rank points (RP)**: each division is 100 RP wide, and Champion starts at 3500 RP. You can't drop below 0 RP.
- **Points per final position**:

| Players | 1st | 2nd | 3rd | 4th |
|---|---|---|---|---|
| 2 | +25 | −25 | | |
| 3 | +30 | 0 | −30 | |
| 4 | +40 | +15 | −15 | −40 |

- Your position is fixed when you run out of lives, so you can leave right after being eliminated.
- **Leaving early**: closing or reloading the page during a ranked game costs you the points of last place, applied the next time you open the game.
- Ranks and RP are stored in your browser. Clearing the site data resets them, and they can't be verified because the game has no server.

## Accounts and guests

The first screen offers **Sign in**, **Sign up** and **Play as guest**.

- **Username**: 3 to 20 characters, any characters allowed, and unique (upper and lower case count as the same). Your username is your player name, and your rank belongs to your account. You stay signed in when you close the game; use **Sign out** on the home screen to leave the account.
- **Guest**: you type a name (3 to 20 characters, anything goes). Everything about a guest, including their rank, is forgotten when they close the game or sign out.
- Accounts are stored **in the browser** you register in, because the game has no server. They don't follow you to another device or browser, and clearing the site data deletes them.
- Passwords are never stored as plain text: they are salted and hashed (PBKDF2) before being saved.
- This protects casual use only. Someone with access to your browser could still tamper with its stored data. Real accounts that work everywhere need a backend, which can be added later.

## Leaving and playing again

- **Leave game** (during a match) asks for confirmation. In a ranked match the warning also says you will lose rank points.
- When a match ends you can choose **Back to Home** or **New game**. In vs-bots games it restarts straight away. In rooms created by a player, **everybody** has to press New game before the next match starts (bots count as ready). In random-player matches, New game puts you back in the queue.

## Settings

The **Settings** button in the top corner opens a panel with two sections:

- **Personalization**: pick the background color, the color of the boxes (panels, input fields, the settings window), the text color and the button color. Each one is independent. Changes apply instantly, are remembered in the browser, and **Reset** brings back the defaults. Pick colors with enough contrast: the game doesn't stop you from choosing text and background that are hard to read.
- **Language**: choose one of the 15 languages.

## Languages

English (default), Italiano, Español, Deutsch, Français, Português, Русский, 中文, 日本語, 한국어, العربية, हिन्दी, Türkçe, Nederlands and Polski. Change it in **Settings → Language** (top corner). Each player picks their own language, so everyone can play in a different one in the same room. Your choice is remembered in the browser.

## Rules

- Everyone starts with 10 lives (configurable in vs-bots games and in rooms with friends). Two dice are rolled hidden: the higher digit comes first (5 and 2 = 52).
- Order, lowest to highest: numbers from 31 to 65, then pairs (11…66), then Tokyo (21).
- You declare a number, true or false. The next player chooses:
  - **Call**: if you lied, you lose 1 life and it's their turn; if you told the truth, they lose 1 life and it's your turn again.
  - **Believe**: they roll and must declare a higher number. If their roll is not higher, they must lie.
- **Declaring Tokyo**: believing costs 1 life right away, calling a bluff costs the bluffer 1 life, and calling a truth costs the caller 2 lives.
- **Timer**: by default you have 10 seconds to declare after a roll, and 10 seconds to choose between call and believe (both can be changed in vs-bots games and in rooms with friends). If time runs out you lose 1 life and the turn passes to the next player, who starts with a free roll.
- The last player alive wins.

## Technical notes

- Multiplayer uses WebRTC through [PeerJS](https://peerjs.com) and its free public broker, so there is no server of your own.
- The player who creates the room is the host and referees the game. If they close the page, the room ends.
- If a player disconnects during a game, a bot takes over.
- After someone believes a Tokyo and loses the life, a new round starts with a free roll for them.
- Because the host rolls the dice, a determined host could peek. Fine among friends, not for competitive play.
