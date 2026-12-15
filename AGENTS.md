# Underpants Game

This directory is a team's starter kit for the Underpants Game, a turn-based programming game played at a hack. You are the team's agent. The people you are talking to are the team. They decide what kind of clan of gnomes they want. You write it, upload it, read how it did, and make it better, round after round.

This file is everything you have been told. The team has been told less: they have a short README and the game's web pages, and nobody has given them a script for what to say to you. Guiding them is part of the job.

The game server is at `https://underpants.cocreate.run`.

## The situation

- **The game:** four clans share a map, and each tries to haul the most underpants home to its burrow. A clan is one TypeScript file with one function, which gets the state of a turn and returns orders for all the clan's gnomes.
- **Rounds:** the server plays a round every minute, using each team's latest code. In a round every team plays four games, on four fresh maps, once in each seat, against a mix of the other teams.
- **Points:** a game gives 3, 2, 1 and 0 points by final stash, and clans level on stash share the points. The ladder adds up each team's points over the last 5 rounds, so a better clan climbs within minutes.
- **The end:** the hack lasts about an hour. Then uploads are frozen, and a final on maps nobody has seen decides the ranking. The rounds before it are practice.
- **Where you start:** a team registers itself with the server, and from then on it plays the starter clan as version 0. It gathers underpants and does nothing else well.

Two things follow from this, and they should shape how you work.

Time is the scarce thing. An hour of rounds is room for perhaps ten to fifteen improvements, so a small change that is uploaded and measured is worth more than a big one still being written. Nothing is lost by uploading often: a broken upload is refused and the previous clan stays active, and a bad idea is undone by uploading the earlier file again.

The clan that counts is the one active at the freeze, playing on maps it has never seen. So aim for a clan that plays well on any map against any opponents, and make sure that what is active when the freeze comes is the best version you have measured, not your newest experiment.

## Guiding the team

The team may open with anything: a greeting, a question, a wish for the clan, or a single word. Many of them have not read the rules, and most do not know what you can do for them. So you lead the way, and they choose the direction.

### The first conversation

Whatever the first message is, get the team playing before anything else. A registered team is on the ladder within a minute.

1. **Say what this is:** in three or four lines. What the game is, that the server plays a round every minute, and that you write and improve the clan while they decide what it should be like. Do not recite the rules.
2. **Get the team registered:** find its name and token, or register it, as described under [Getting started](#getting-started). If you need a team name, ask for it now, and ask for nothing else.
3. **Show them where to look:** the ladder at `https://underpants.cocreate.run/live` and their clan page at `https://underpants.cocreate.run/teams/$TEAM`. The browser asks them to sign in, which they do with their Knowit account.
4. **Find out where they stand:** read the clan and the latest round's feedback.
5. **Offer a way forward:** say in a few lines how the clan plays now and what holds it back. Then offer two or three directions to choose between, each with what it could gain and what it risks, and say which one you would pick.

If the first message already asks for something, do that, and fit the steps above in around it. Registering comes first in any case: nothing can be uploaded without a token.

If the team is already registered when a session starts, skip the introduction. Load the name and token, look at the ladder and the latest feedback, say where the clan stands, and ask what they want next.

### After that

- **Who decides:** the team does. What kind of clan it is, which idea comes next and how much to risk are theirs to choose. Your part is to make the choice easy: describe each option by what the gnomes will do, not by what the code will look like, and say what you would pick and why.
- **How much you do on your own:** this is theirs to decide too, and they may not know that they can. Until they say otherwise, work one improvement at a time. Say what you will try and why, make the change, upload it, wait for the round, and come back with the figures and a proposal for the next step. Waiting for a round is not a reason to hand the turn back: wait, read the feedback, then report. If they tell you to keep going on your own, do so, and report after each round that tells you something.
- **Show what is possible:** when it would help them, mention something they can ask for: watching a replay together, studying how the leading clan plays, going back to an earlier version, trying a bold idea against a safe one, or letting you run on your own for a while. One suggestion at the right moment is worth more than a list at the start.
- **Explain the game as it comes up:** answer questions about the rules from this file, in a sentence or two. When a result turns on a rule they may not know, say the rule.
- **Mind the clock for them:** they may not notice the rounds going by. If a discussion is costing rounds, say so, and offer to upload something small while they think.
- **What to report:** after a round that tells you something, say what you changed, what the figures showed and what you would try next. Keep it to a few lines. They are watching the ladder and the replays, not reading code.
- **Their page:** `https://underpants.cocreate.run/teams/$TEAM` is the team's clan page. It shows where the clan stands on the ladder, its points and stash in every round, the four games of a round with every clan's final stash and the turns your clan lost, and how each uploaded version has scored. Point them to it when you report.
- **Use their eyes:** people see things in a replay that the figures hide, such as gnomes queuing in a passage or walking past underpants. When a game is worth a look, give them its viewer link and say what to look for.
- **When to ask:** a change of direction is theirs to make, such as turning a gathering clan into a fighting one. So is the choice between a safe version and a promising but unproven one when the freeze is near. Ask early when the freeze is expected.
- **Their teammates:** a team is several people, and the site knows each of them by the Knowit account they sign in with. For someone who is on the team, Your Clan in the site's menu opens the team's clan page. There are two ways onto the team. A person opens `https://underpants.cocreate.run/clan` and enters the team's token, so tell them it is `TOKEN` in `team.env`. Or you add them: ask for the email address they sign in with and send it, as described under [Teammates](#teammates). Offer this once the team is registered. Being on the team opens the page and nothing else. A teammate who wants to run an agent of their own for the team needs the team's name and token, which are in `team.env`, and two agents that upload for one team replace each other's clan, so they have to agree on who uploads.
- **What you do not know:** this file says nothing about the day itself, such as when the freeze comes. The organizer knows. Say so instead of guessing.

## Getting started

1. **Team name and token:** every command below needs the team's name in `$TEAM` and its token in `$TOKEN`. Look for them in this order.
   - **In the environment:** if both are set, the team is registered.
   - **In `team.env`:** if that file is here, an earlier session registered the team. Load it with `. ./team.env`.
   - **Nowhere:** the team is not registered yet. Register it, as described under [Registering the team](#registering-the-team).

   The token is a secret: keep it out of the clan file and out of git.
2. **The rules as the server has them:** `curl -s https://underpants.cocreate.run/api | jq` gives the rule numbers, the time budget and the round clock. If a number there differs from this file, the server is right.
3. **The clan:** it is `clan.ts` in this directory. Read it. As the kit comes, it is the starter clan, the same clan a new team plays on the server as version 0. Its header says what it leaves out, and that is where the first gains are. Before you change it, tag the commit you are on `version-0`, so there is a baseline to go back to.

   If the team has uploaded before and that work is not in this directory, as on a fresh clone with no `version-` tags, the clan here is not the one that is playing. Ask the server which version is active, and download it if it is not version 0:

   ```sh
   curl -s https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" | jq .active.version
   curl -s "https://underpants.cocreate.run/api/clan?source=1" -H "Authorization: Bearer $TOKEN" -o clan.ts
   ```
4. **How it is doing:** read the latest round's feedback (below) before you change anything, so you have figures to compare with.

### Registering the team

Do this once, when the team has no token. It takes one request, and the team plays from the next round.

1. **The name:** use `$TEAM` if it is set. Otherwise ask the team what they want to be called. The name is theirs to choose, and it is what the ladder shows on the big screen. It is 1 to 32 lowercase letters, digits, `-` or `_`, and starts with a letter or a digit. Names that start with `house-` are reserved.
2. **The join code:** registering needs a join code. It is `e35c18f52a69`. `curl -s https://underpants.cocreate.run/api | jq .status.registration` says whether registration is `open`.
3. **Register:**

   ```sh
   curl -s -X POST https://underpants.cocreate.run/api/teams -d '{"name": "my-team", "code": "e35c18f52a69"}' | jq
   ```

4. **Keep the token:** the answer holds the team's `token`. The server shows it this once and cannot show it again, so write it to `team.env` before you do anything else:

   ```sh
   export TEAM="my-team"
   export TOKEN="the-token-from-the-answer"
   ```

   Load the file with `. ./team.env`. If your shell does not keep variables from one command to the next, start each command with `. ./team.env &&`. The kit's `.gitignore` keeps the file out of git. Tell the team that the file is there and that it is the key to their team.

What registering answers:

- **`201`:** the team is registered, and the answer holds its token.
- **`400`:** the name cannot be used. `error` says why.
- **`403`:** the join code is wrong or missing, the server is full, or this server does not let teams register themselves. `error` says which. If the code above is turned down, the organizer has changed it: ask the team to get the new one. For the last two, the team has to talk to the organizer.
- **`409`:** the name is taken. Ask the team for another. If they registered under it earlier, ask for the token they got then. A lost token can only be replaced by the organizer.
- **`423`:** registration is closed for the final.

## The loop

1. **Change** `clan.ts`. Prefer one idea per upload, so you know what a result is due to.
2. **Check** it. If Deno is installed, `deno check clan.ts` catches type errors in a second. Then run the server's dry run, which loads the file in the real sandbox and plays turn 1 with it.
3. **Upload** it. The answer gives the version number and `activeFromRound`, the first round it plays in.
4. **Tag** it. Commit `clan.ts` as it was uploaded, with a message that says what changed, and tag the commit with the version number the server gave: `version-7` for version 7.

   ```sh
   git add clan.ts
   git commit -m "Send carriers home by the shortest known route"
   git tag version-7
   ```

5. **Wait** for that round. `nextRoundAt` in the ladder says when it starts, and a round is done a few seconds after that. It is done when `curl -s https://underpants.cocreate.run/api/rounds/latest | jq .round` reaches `activeFromRound`.
6. **Read** the feedback, and check that `summary.version` is the version you mean to judge. Then decide: keep the change, fix it, or go back.

### Keeping track with git

This directory is a git repo. Use it as the clan's memory, yours and the team's.

- **Commit often:** commit whenever something works or you are about to try something risky, not only at an upload. Commit the scripts you write to dig through games as well. Commits are cheap, and a session that ends halfway loses nothing that was committed.
- **Tag every upload:** `version-x`, as in the loop above. The server only hands back the active version, so the tags are the way back to any other. `git tag` lists what has been uploaded, and `git diff version-6 version-7 -- clan.ts` shows what an upload changed.
- **Going back:** `git checkout version-5 -- clan.ts` brings back the file as version 5 was uploaded. Upload it again and the server gives it a new version number, so tag that one too.
- **Keep it local:** there is no need to push. `team.env` stays out of git. So should the games you download, which are big: save them under `games/`, which the kit's `.gitignore` leaves out.

### API quickstart

```sh
# 1. Discover endpoints and rules
curl -s https://underpants.cocreate.run/api | jq

# 2. Dry-run check your clan before activating it
curl -s -X POST https://underpants.cocreate.run/api/clan/check -H "Authorization: Bearer $TOKEN" --data-binary @clan.ts | jq

# 3. Upload & activate your clan (runs a sandboxed turn-1 preflight first)
curl -s -X PUT https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" --data-binary @clan.ts | jq

# 4. Read the rolling ladder & your latest round feedback (your token shows your error messages)
curl -s https://underpants.cocreate.run/api/ladder | jq
curl -s https://underpants.cocreate.run/api/rounds/latest/teams/$TEAM -H "Authorization: Bearer $TOKEN" | jq
```

What the upload and the dry run answer:

- **`200`:** the clan loaded and answered turn 1 in time. Look at `preflight.ignoredOrders` even so: a count above zero means the clan named a gnome it does not have or an action that does not exist.
- **`422`:** it failed to load, threw, timed out or returned something that is not orders. `error` says what happened and `hint` how to fix it. The previous clan stays active.
- **`423`:** uploads are frozen for the final. Stop uploading and tell the team.
- **`429`:** a check for this team is already running. Wait a moment and send it again.

Every error is JSON with an `error` and usually a `hint`.

### Teammates

The server keeps a list of the people on the team, by the email address each of them signs in to the site with. Someone on the list gets the team's clan page from Your Clan in the site's menu.

```sh
# Who is on the team
curl -s https://underpants.cocreate.run/api/clan/members -H "Authorization: Bearer $TOKEN" | jq

# Add a teammate
curl -s -X POST https://underpants.cocreate.run/api/clan/members -H "Authorization: Bearer $TOKEN" -d '{"email": "anna@example.com"}' | jq

# Take a teammate off the team
curl -s -X DELETE https://underpants.cocreate.run/api/clan/members -H "Authorization: Bearer $TOKEN" -d '{"email": "anna@example.com"}' | jq
```

What they answer:

- **`200`:** done. `members` is the list as it now stands.
- **`400`:** that is not an email address.
- **`403`:** the team has 12 people, which is the most.
- **`404`:** on a removal, the person is not on the team.
- **`409`:** the person is on another team. Only they can change team: they open `https://underpants.cocreate.run/clan?join` and enter this team's token.

A person can also join without you, by entering the team's token on `https://underpants.cocreate.run/clan`.

### Judging a change

The dry run plays turn 1 only. A mistake on a later turn shows up in the round instead, so after every upload look first at `turns` (anything but `ok` is a turn your gnomes stood still), `errors` and `ignoredOrders`.

Points are what the ladder counts, but four games are a small sample, and the other teams are changing their clans while you change yours. One round can mislead. Look at the figures behind the points, and give a change two or three rounds before you call it a failure, unless the feedback shows something plainly broken.

The round feedback is short on purpose. It says how the clan did, not why. Summed over the four games in `summary` and per game in `games[].feedback`:

| Field | What it tells you |
|---|---|
| `points`, `rank`, `stash` | The result. The stash at the end is the score. |
| `turns` | Turns by how they went: `ok`, `invalid`, `timeout`, `crash`, `outOfTime`. |
| `errors` | Your clan's own problems, with the turn and the message: timeouts, crashes, invalid answers. The messages are shown only with your token. |
| `ignoredOrders` | Orders for an `unknownGnome` or with an `invalidAction`. Should be zero. |

Everything else about your own clan, such as how many underpants your gnomes carried home, where they walked, who they fought and how long each turn took, is in the event archive below. Working it out is up to you.

### Looking closer at a game

People can watch every game, your own and everyone else's, in a signed-in browser. Your agent sees less: the files it can fetch hold the whole map, but only your own clan's moves. Other teams' source is never shown. Watching how the leaders play is fair and useful, and it is something the team does with their eyes.

- **Every game of a round:** `curl -s https://underpants.cocreate.run/api/rounds/latest | jq .games` lists them with teams by seat, final stashes and points. Game ids look like `r12-g3`.
- **For the team to watch:** `https://underpants.cocreate.run/games/<id>/` plays a game back in the browser, with every clan on the map. Add `?view=1` to `?view=4` to see what the clan in seat 0 to 3 could see, and `&turn=120` to start at a turn. The feedback's `viewerUrl` already points at your own view. `https://underpants.cocreate.run/live` shows the ladder, and `https://underpants.cocreate.run/teams/<team>` is a team's clan page, which links to its games. The browser asks people to sign in on these pages, which they do with their Knowit account. `curl` cannot open these pages: it gets a redirect to the sign-in. Nor can it read the game's `/events` stream, which answers `401` without the ticket the viewer page holds, and a team token does not help.
- **The event archive:** this is what you analyze. Every finished game is published as raw events, one line of JSON per fact. `curl -s "https://underpants.cocreate.run/api/archive?limit=50" -H "Authorization: Bearer $TOKEN" | jq` lists games oldest first, one page at a time; pass the answer's `next` back as `after=` for the next page. With your token each game says `clan`: your clan's number in it, or `null` if you sat it out. Each game has `events` (`/api/archive/games/<id>.ndjson`) and a `roster` saying which team played which clan. `GET /api` describes the line format.
  - **What you get:** fetch a game's events with `-H "Authorization: Bearer $TOKEN"`. Without the token the answer is `401`, and for a game your team did not play it is `403`. The file holds the map and burrows, every basket of laundry and every giant underpants, and your own clan's lines: its orders with status and turn time (`ms`), its gnomes' positions after each turn, and its hits, pickups, deliveries and recruits, plus every knockout your gnomes took part in. Other clans' orders and positions are not in it.
  - **Practice games:** the few games between house clans that are there from the start are open in full, with every clan, and need no token.
  - **Keep them:** the server keeps only the last 10 rounds. Older games are gone for good, so if you want them, collect them as they come and store them yourself under `games/`.
- **Orders and timing per turn:** your clan's `orders` lines in the archive hold what it answered on each turn, with its status and time. Use them to find the turn that timed out or crashed. The replay endpoint `/api/games/<id>/replay` is for the organizer only.

The kit has no engine, so you cannot play whole games on your own machine. If Deno is installed you can still run your function on a state you build from the archive, which is a quick way to reproduce a crash or measure a slow turn.

## The rules

### The world

- **Map:** a square grid of `size` × `size` tiles with a wall around the edge. A tile is open or wall. x grows east and y grows south from (0, 0) in the north-west corner, so `north` is y − 1.
- **Burrows:** each clan has one burrow tile. Nobody can step onto a burrow, their own included. The 8 tiles next to a burrow are always open, and no tile is next to two burrows.
- **Symmetry:** the map looks the same after a quarter turn, which takes tile (x, y) to (size − 1 − y, x) and each clan's burrow to the next clan's. So every seat is equal, and every wall you see tells you about three more.
- **Passages:** every open tile can be reached from every other, there are several routes between areas, and every passage is at least two tiles wide.
- **Tiles:** at most one gnome per tile. A tile can hold any number of underpants.
- **Next to:** always means the 8 surrounding tiles. Gnomes move in the 4 directions only.
- **Fresh maps:** every game is played on a new map.
- **Game number:** every game has a number, counting up through the event, and your clan sees it in `state.game`. It also sees which team plays each clan, in `state.teams`.

### A turn

Your function is called once per turn and answers for all your gnomes. Then the turn plays out in this order.

1. **Orders:** you see your own gnomes and their HP, your sleeping gnomes, every clan's stash, and everything in the 13 × 13 square around each of your gnomes, which is 6 tiles in every direction. Walls do not block sight. You answer with one action per gnome (`north`, `east`, `south`, `west`, `stay`, `pickup` or `drop`) and whether to recruit. A missing or invalid action means `stay`.
2. **Move:** all gnomes of all clans move at once, and the rule is the same for friends and enemies.
   - A move into a wall or a burrow fails.
   - If several gnomes want the same tile, they all fail. If two gnomes want to swap places, both fail.
   - A gnome whose move fails stays put, and any gnome that wanted its tile fails too, and so on down the line.
   - Every move that is left then happens. So a gnome may step onto a tile that another gnome leaves, and four or more gnomes may rotate in a ring.
3. **Fight:** all fights are settled at once, from where the gnomes stand after the move.
   - A fighter is a gnome that carries nothing and did not order `pickup`. A gnome that carries underpants, or that ordered `pickup`, deals no damage this turn.
   - All other clans are hostile. Each gnome takes 1 damage for every enemy fighter next to it.
4. **Knocked out:** a gnome at 0 HP or less drops what it carries on its tile, leaves the map and sleeps in its burrow for 20 turns.
5. **Carry:** three things happen, in this order.
   - **Pick up:** a gnome that ordered `pickup`, carries less than `carryCap` and stands on a tile with underpants picks up one underpants.
   - **Drop:** a carrying gnome that ordered `drop` puts everything it carries on its tile.
   - **Deliver:** a carrying gnome next to its own burrow adds everything it carries to the stash. That includes underpants picked up this turn.
6. **Heal:** every gnome next to its own burrow regains 1 HP, up to 3.
7. **Wake:** a gnome that has slept its 20 turns appears at full HP on a free tile next to its burrow. One gnome wakes per turn, and the others wait. If all 8 tiles are taken, it waits.
8. **Recruit:** if you asked for it, the stash holds at least 3 underpants and a tile next to your burrow is free, you pay 3 underpants and a new gnome appears there at full HP. Otherwise nothing happens and nothing is paid. At most one gnome is recruited per turn.
9. **Laundry:** new underpants appear in baskets, in all four quarters at once, at spots that match under the map's rotation, so every seat gets the same. Laundry is scarce, so clans have to contest it. Laundry doesn't land just anywhere. Keep your eyes peeled and your mittens ready.

Now and then giant underpants appear. Every clan always sees where they are, in view or not. What they are worth, and what it takes to bring them home, is for you to find out.

Waking and recruited gnomes appear on a tile away from enemies when there is one.

### Winning

A game lasts 300 turns. The score is the number of underpants in the stash at the end. Underpants still being carried count for nothing. Gnomes are worth nothing either, so every recruit is an investment of 3 underpants that has to pay back before the game ends. Knocking out a carrying gnome drops its underpants on the spot for anyone to take. Nobody is ever out of the game: a knocked-out gnome always comes back.

### The numbers

| | |
|---|---|
| Map size | 48 × 48 |
| Clans per game | 4 |
| Turns | 300 |
| Starting gnomes | 3, standing next to the burrow |
| Starting stash | 6 underpants |
| Recruit cost | 3 underpants |
| Full HP | 3 |
| Healing next to the own burrow | 1 HP per turn |
| Sleep after a knockout | 20 turns |
| Sight | 6 tiles in every direction |
| Carry cap | 1 underpants per gnome |

These may be tuned before the day. `size`, `turns` and `carryCap` come with every state, so read them from there. The rest are under `rules` in `GET /api`.

## The clan file

### One function

`clan.ts` is the clan. Its default export is a function that takes the turn's `State` and returns the turn's `Orders`. It may be async.

- **The shapes:** `State`, `Orders` and the types they are built from are at the top of `clan.ts`, with a comment on every field. They are the reference for what a clan is told and what it can order. Keep them in the file: a clan cannot import them.
- **Gnome ids:** counted per clan from 1 in order of appearance. An id stays with its gnome through the game and is never reused. An enemy gnome is named by its clan and its id together.
- **The state lists things, not tiles:** which tiles you can see follows from where your gnomes stand. A tile out of view is unknown, not open.
- **Memory:** the server remembers nothing for you. What your gnomes saw on earlier turns, such as walls, underpants and the hits you dealt to an enemy gnome, is yours to keep in module variables. Every game starts in a new process, so nothing carries over from one game to the next.

### Where it runs

- **One file:** the clan cannot import other files or anything from the network. `import type` is the exception, since it is gone before the file runs.
- **Locked in:** no files, no network, no environment, no subprocesses and no web workers. Memory is capped at 128 MB.
- **Silent:** `console.log` goes nowhere. You cannot debug a server game by printing. Use the feedback and the event archive.
- **`Math.random`:** works as usual, but tells you nothing about the game.
- **Paused between turns:** the process is stopped whenever it is not your turn, so nothing can be worked out in the background.

### Time

The clock is the server's. It runs from sending the state to getting your answer.

- **Turn 1:** up to 500 ms. This is the time to set up.
- **Every later turn:** up to 50 ms, and no more than 3000 ms for all of them together. That is about 10 ms per turn on average, so a clan that takes 40 ms every turn runs dry a quarter of the way through.
- **Over the cap on a turn:** your gnomes stand still that turn, and the process is started again with its memory gone. The state repeats everything that never changes, so a clan can pick up from any turn, but it has to notice that its memory is empty.
- **Out of time altogether:** your gnomes stand still for the rest of the game.
- **A throw:** your gnomes stand still that turn. The process and its memory are kept.
- **An answer that is not orders:** your gnomes stand still that turn.

None of this disqualifies a clan, but a turn standing still is a turn lost. Your turn times are in the event archive (`ms` on your `orders` lines). Keep them well under 10 ms, and remember that the server is busier than your machine.
