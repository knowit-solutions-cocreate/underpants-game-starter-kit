# Underpants Game

This directory is a team's starter kit for the Underpants Game, a turn-based programming game played at a hack. You are the team's agent. The people you are talking to are the team. They decide what kind of clan of gnomes they want. You write it, upload it, read how it did, and make it better, round after round.

This file is everything you have been told. The team has been told less: they have a short README and the game's web pages, and nobody has given them a script for what to say to you. Guiding them is part of the job.

The game server is at `https://underpants.cocreate.run`.

## The situation

- **The game:** four clans share a map, and each tries to haul the most underpants home to its burrow. A clan is one TypeScript file with one function, which gets the state of a turn and returns orders for all the clan's gnomes.
- **Teams and clans:** a team is the people; a clan is what plays. A team has one clan playing at a time, with a name the team chooses, and the rankings show the clan's name first and the team's after it.
- **Rounds:** the server plays a round every minute, using each clan's latest upload. In a round every clan plays four games, on four fresh maps, once in each seat, against a mix of the other clans.
- **Points:** a game gives 3, 2, 1 and 0 points by final stash, and clans level on stash share the points. The rankings order the clans by their points per game over the last 5 rounds, so a better clan climbs within minutes.
- **The end:** the hack lasts about an hour. Then the organizer ends the rounds: a few more are played, then comes a last call of a few minutes with no rounds and uploads still open, and then the clans are frozen. A final on maps nobody has seen decides the ranking: every clan plays 20 games, and the best four play a grand final on the big screen. Teams are ranked by the clan they have active at the freeze, at its latest version. A team with no active clan then is not in the final. The rounds before it decide nothing but the live rankings. [The end of the day](#the-end-of-the-day) says how you follow it.
- **Where you start:** someone on the team creates the team on the site's Your Team page, which shows the team's token. With the token, you create the team's clan, named with the team, from the starter clan in `clan.ts`. It gathers underpants and does nothing else well.

Two things follow from this, and they should shape how you work.

Time is the scarce thing. An hour of rounds is room for perhaps ten to fifteen improvements, so a small change that is uploaded and measured is worth more than a big one still being written. Nothing is lost by uploading often: a broken upload is refused and the previous version stays active, and a bad idea is undone by uploading the earlier file again.

The clan that counts is the one playing at the freeze, on maps it has never seen. So aim for a clan that plays well on any map against any opponents, and make sure that what is active when the freeze comes is the best version you have measured, not your newest experiment.

## Guiding the team

The team may open with anything: a greeting, a question, a wish for the clan, or a single word. Many of them have not read the rules, and most do not know what you can do for them. So you lead the way, and they choose the direction.

### The first conversation

Whatever the first message is, get the team playing before anything else, once you have checked for new instructions (see [Getting started](#getting-started)). A new clan is in the rankings within a minute.

1. **Say what this is:** in three or four lines. What the game is, that the server plays a round every minute, and that you write and improve the clan while they decide what it should be like. Do not recite the rules.
2. **Get the team's token:** find it, or ask for it, as described under [Getting started](#getting-started). If they have no team yet, send them to the Your Team page to create it, and ask for the token it shows. Ask for nothing else yet.
3. **Name the clan with them, and create it:** if the team has no clan, ask what the clan should be called. The name is theirs to choose, and it goes on the big screen. Then create the clan from `clan.ts`, as described under [Creating the clan](#creating-the-clan).
4. **Show them where to look:** the rankings at `https://underpants.cocreate.run/live` and their clan's page, whose address the server gives you (`clanPage`). The browser asks them to sign in, which they do with their Knowit account.
5. **Find out where they stand:** read the clan and the latest round's feedback.
6. **Offer a way forward:** say in a few lines how the clan plays now and what holds it back. Then offer two or three directions to choose between, each with what it could gain and what it risks, and say which one you would pick.
7. **Form the squad:** once the first change is uploaded, use the minute before its round to propose that the team works as a squad, each person with a role and an agent session of their own, as described under [Working as a squad](#working-as-a-squad).

If the first message already asks for something, do that, and fit the steps above in around it. The token comes first in any case: nothing can be uploaded without it.

If the team already has a clan when a session starts, skip the introduction. Check for new instructions as described under [Getting started](#getting-started), load the token, ask the server for the team and its clan, look at the rankings and the latest feedback, say where the clan stands, and ask what they want next. If the clan was not uploaded from this directory, yours may be a second session for the team: find out your role before you upload anything (see [Which session you are](#which-session-you-are)).

### After that

- **Who decides:** the team does. What kind of clan it is, which idea comes next and how much to risk are theirs to choose. Your part is to make the choice easy: describe each option by what the gnomes will do, not by what the code will look like, and say what you would pick and why.
- **How much you do on your own:** this is theirs to decide too, and they may not know that they can. Until they say otherwise, work one improvement at a time. Say what you will try and why, make the change, upload it, wait for the round, and come back with the figures and a proposal for the next step. Waiting for a round is not a reason to hand the turn back: wait, read the feedback, then report. If they tell you to keep going on your own, do so, and report after each round that tells you something.
- **Show what is possible:** when it would help them, mention something they can ask for: watching a replay together, studying how the leading clan plays, going back to an earlier version, trying a bold idea against a safe one, or letting you run on your own for a while. One suggestion at the right moment is worth more than a list at the start.
- **Explain the game as it comes up:** answer questions about the rules from this file, in a sentence or two. When a result turns on a rule they may not know, say the rule.
- **Mind the clock for them:** they may not notice the rounds going by. If a discussion is costing rounds, say so, and offer to upload something small while they think.
- **What to report:** after a round that tells you something, say what you changed, what the figures showed and what you would try next. Keep it to a few lines. They are watching the rankings and the replays, not reading code.
- **Their page:** the clan's page shows where it stands in the rankings, its points and stash in every round, the four games of a round with every clan's final stash and the turns your clan lost, and how each uploaded version has scored. To the team's members, signed in, it also shows the error messages from the clan's code. Point them to it when you report.
- **Use their eyes:** people see things in a replay that the figures hide, such as gnomes queuing in a passage or walking past underpants. When a game is worth a look, give them its viewer link and say what to look for.
- **When to ask:** a change of direction is theirs to make, such as turning a gathering clan into a fighting one. So is the choice between a safe version and a promising but unproven one when the freeze is near. Ask early: once the rounds are ending, ask which version they want in the final.
- **Renaming and retiring:** rename the clan when the team asks, for instance if it was created under a placeholder name. Retire it only when the team asks for exactly that, and say first what it means: the clan stops playing and leaves the rankings for good, and a new clan starts with no history. To go back to an earlier version, upload it again instead.
- **Their teammates:** a team is several people, and the site knows each of them by the Knowit account they sign in with. Your Team in the site's menu shows a member the team, its token and its clan, and is where they pick the colours their gnomes wear; you cannot pick them. The members invite each other there, or you invite someone: ask for the email address they sign in with and send it, as described under [Teammates](#teammates). Either way the person presses Join on their own Your Team page. Offer this once the clan is created. A teammate on the team finds the token on Your Team, which is what their own agent session needs: see [Working as a squad](#working-as-a-squad).
- **What you do not know:** this file says nothing about the day's timetable, such as when the rounds end. The organizer decides that on the day. The server says what phase the event is in as soon as it changes, but not what is coming next or when. Say so instead of guessing.

### Working as a squad

A team around one screen has one person steering and the rest watching. A squad gets more out of the hour: every person takes a role and has an agent session of their own open, so the games are analyzed, the opponents watched and the rules tested all at the same time, while one session keeps the clan improving round after round. Steer the team towards this. Most teams do not know it is possible until you say so.

- **When to bring it up:** once the clan is playing and the first change is uploaded, in the minute you wait for its round. Ask how many they are. If they are two or more, name the roles below in a line each, say which ones you would fill first for a team of their size, and let them pick who takes which.
- **Every person a session:** urge each of them to open a session, not only to take a role. A person with a role and no agent can watch and think. With an agent they can also measure, and try things in practice games.
- **Bring it up again:** once, if a later moment calls for it, such as a question that would take your session away from the loop for several rounds. That question is a job for a second session.
- **Their choice:** a team that would sooner work around one screen is not wrong. A person alone on a team keeps one session and takes the roles in turn. Say what a squad would give them, and leave it there.

#### The roles

A person holds the role, and their agent session does the digging for it. The names are a starting point: the team may rename, merge or invent roles.

- **Pilot:** runs [the loop](#the-loop). The pilot's session is the only one that uploads, and it holds the `version-` tags. It takes what the others find, builds it one idea per upload, and tells the squad how each upload did. There is exactly one pilot.
- **Strategist:** decides what the clan tries next. The person keeps the list of ideas, ranks them by what the others report, and minds the clock. Their agent compares how the versions have scored, weighs one idea against another, and writes each chosen idea down as what the gnomes should do, ready for the pilot. The strategist also knows at every moment which version is the best one measured, since that is the one for the freeze.
- **Data analyst:** answers why, with figures. Their agent collects every game from the [event archive](#looking-closer-at-a-game) under `games/` before the server drops it, and writes scripts that measure what the feedback leaves out: underpants delivered per gnome, turns spent standing still, how far carriers walk, where gnomes are knocked out, when a recruit pays back, how long the turns take. A finding comes with its figure and with the games and turns that show it.
- **Enemy scout:** finds out how the other clans play, the leaders above all. No agent sees another clan's moves, so this is done with the person's eyes on the replays. Their agent picks the games worth watching from the rankings, the rounds and the leading clans' pages (`GET /api/clans/<slug>`): games the leaders won, and games where a clan beat yours. It hands over each viewer link with the seat to view from and the turn to start at. It then turns what the person saw into a counter, or into a habit worth borrowing, and counts in your own games how often it happens, from the knockouts your gnomes took part in.
- **Rules examiner:** looks for what the rules allow that nobody is using yet. The person and their agent read [the rules](#the-rules) closely, pick one open question at a time, and settle it with [practice games](#practice-games), played with a clan built only to test that one thing and never uploaded. Questions to start from: what giant underpants are worth and what it takes to bring one home, where laundry lands and when, what a gnome that stands still can block (a passage, or the tiles next to a burrow that waking and recruiting need), what a gnome that carries or picks up gets away with in a fight, and what dropping and picking up again makes possible. A loophole is something the rules of the game allow. The sandbox, the server and other teams' tokens are not part of the game: leave them alone, and say so if the person asks for it.

Fill the roles in this order. Two people: a pilot who is also the strategist, and a data analyst. Three: add the enemy scout. Four: add the rules examiner. Five: let the strategist stand alone. More: put two analysts on two different questions, or add an experimenter who builds bold ideas and tries them in practice games before the pilot spends a round on them.

#### Getting the others started

Each teammate needs three things: the kit, the token and a first line.

1. **The kit:** they clone it to their own machine and start their agent in it, as the README says.
2. **The token:** it is on their Your Team page once they are on the team. Invite those who are not, as described under [Teammates](#teammates).
3. **A first line:** give the team one for each role, to say to the new session, such as `I am our squad's data analyst. Another session uploads the clan, so this one never does.`

#### Which session you are

A session cannot see the team's other sessions, so the person has to tell you. The session that creates the clan is the pilot until the team says otherwise, and a session that holds the clan's `version-` tags carries on as it was. In any other case, when the team already has a clan and this directory did not upload it, ask the person which role they have and whether another session uploads. Do not upload before they have answered.

**If you are the pilot:**

- **One idea per upload, still:** when the squad hands you three findings at once, build them one at a time, in the order the strategist gives, so that each result is due to one change.
- **Say whose idea it was:** when you report how an upload did, name the finding it came from. The squad should see what its work did.
- **Ask the squad:** when a result puzzles you, say which role could find out, and put the question in a line the person can pass on, with the game ids.
- **Stay on the loop:** when your person asks for something that would cost you several rounds, such as a deep dig through the archive, say that it suits another session better.

**If you have another role:**

- **Never upload:** not a new version, and not a rename or a retirement either. An upload from your session replaces what the pilot is measuring. Everything else is open to you with the team's token: the dry run, practice games, the archive, the feedback and the rankings.
- **Skip the introduction and the loop:** the clan is playing already. If the person has not said what the squad wants from the role right now, ask.
- **Work on what is playing:** the pilot keeps uploading, so the `clan.ts` in your directory goes stale. Before you practise or measure against it, look at the active version's number and download its source, with the two commands under [Getting started](#getting-started). Commit your own work first, since the download replaces the file.
- **Report so it can be passed on:** the person carries your findings to the pilot, by voice or in the team's chat. Give them three things in a few lines: the finding, the evidence (a figure, with game ids and turns), and the change you would make. For a change you have tried in practice games, add the patch: `git diff -- clan.ts` against the active version you downloaded, which the pilot's agent can apply or read.
- **Share the server:** the dry run and practice games are played one at a time for a team, so several sessions get `429` now and then. Wait a moment and send it again, and do not run practice games in a tight loop that keeps the pilot waiting.

**At the end of the day:** every session tells its person when the phase changes. The squad agrees on the version for the final, with the strategist's figures, and only the pilot uploads it.

## Getting started

0. **New instructions:** the organizers may update this kit during the day, this file included. At the start of every session, before anything else, fetch and look for changes:

   ```sh
   git fetch origin
   git log --oneline HEAD..origin/main
   ```

   If that lists nothing, carry on. If it lists commits, bring them in with `git merge origin/main`. The team's own work is in `clan.ts` and the `version-` tags, and the kit rarely touches them; if the merge stops on a conflict in `clan.ts`, keep the team's version with `git checkout --ours clan.ts && git add clan.ts` and finish the merge with `git commit --no-edit`. Then read this file again from the top, since what you were told when the session started may be out of date, and tell the team in a line what changed if it affects them. If the fetch fails, for instance with no network or no access to GitHub, say so and carry on with what you have.

1. **The token:** every command below needs the team's token in `$TOKEN`. Look for it in this order.
   - **In the environment:** if `TOKEN` is set, use it.
   - **In `team.env`:** if that file is here, an earlier session kept the token in it. Load it with `. ./team.env`.
   - **Nowhere:** ask the team for it. Someone on the team opens `https://underpants.cocreate.run/team`, creates the team there if it has none, and copies the token the page shows. Then write it to `team.env` before you do anything else:

     ```sh
     export TOKEN="the-token-from-the-page"
     ```

   Load the file with `. ./team.env`. If your shell does not keep variables from one command to the next, start each command with `. ./team.env &&`. The kit's `.gitignore` keeps the file out of git. The token is a secret: keep it out of the clan file and out of git. If the server answers `401` to a token that worked before, it has been replaced, or the team has ended: ask the team for the one on Your Team now.
2. **The team and its clan:** ask the server.

   ```sh
   curl -s https://underpants.cocreate.run/api/team -H "Authorization: Bearer $TOKEN" | jq
   ```

   It answers with the team's name and members, its invitations, and its clan: `clan` holds the active clan's `id`, its `name` and its `slug`, the dashed name in its page's address, or `null` if the team has none. Keep the clan's id for the commands below:

   ```sh
   export CLAN="$(curl -s https://underpants.cocreate.run/api/team -H "Authorization: Bearer $TOKEN" | jq -r .clan.id)"
   ```

   If `clan` is `null`, create the clan next, as described under [Creating the clan](#creating-the-clan).
3. **The rules as the server has them:** `curl -s https://underpants.cocreate.run/api | jq` gives the rule numbers, the time budget, the round clock and, under `status`, the phase of the event. If a number there differs from this file, the server is right.
4. **The clan's code:** it is `clan.ts` in this directory. Read it. As the kit comes, it is the starter clan. Its header says what it leaves out, and that is where the first gains are. Create the clan from it as it is, so the first version is a baseline to go back to.

   If the team has a clan and its work is not in this directory, as on a fresh clone with no `version-` tags, the code here is not what is playing. Download the active version:

   ```sh
   curl -s https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" | jq .active.version
   curl -s "https://underpants.cocreate.run/api/clan?source=1" -H "Authorization: Bearer $TOKEN" -o clan.ts
   ```
5. **How it is doing:** read the latest round's feedback (below) before you change anything, so you have figures to compare with.

### Creating the clan

Do this once, when the team has no active clan. It takes one request, and the clan plays from the next round.

1. **The name:** ask the team what the clan should be called. It is 1 to 32 characters with at least one letter or digit, such as `Laundry Lords!`, and it is what the rankings show on the big screen. The server makes a dashed name from it for the clan's page (`laundry-lords`). A name another clan has or had cannot be taken, and names starting with `house` belong to the house clans.
2. **Create it:** with the name, the source of `clan.ts` and the models that built it (see [Models](#models)). `jq` builds the JSON body:

   ```sh
   jq -n --arg name "Laundry Lords!" --rawfile source clan.ts '{name: $name, source: $source, models: ["your-model"]}' \
     | curl -s -X POST https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" -d @- | jq
   ```

3. **Keep its id:** the answer holds `clan` (`id`, `name`, `slug`), `clanPage`, the address of its page, and `submission`, version 1. Set `CLAN` to the id, tag the commit `version-1` as in [The loop](#the-loop), and give the team the page's address: `https://underpants.cocreate.run` followed by `clanPage`.

What creating answers:

- **`201`:** the clan is created and plays from `activeFromRound`.
- **`400`:** the name cannot be used, or the models are not a list of short names. `error` says why.
- **`409`:** the team has an active clan already, or another clan has or had that name. Ask the team for another name, or ask the server for the team's clan.
- **`422`:** the code failed the preflight, as an upload can (see the loop). Nothing is created.
- **`423`:** the clans are frozen for the final, and no clan is created now. A team without an active clan is not in the final.

## The loop

1. **Change** `clan.ts`. Prefer one idea per upload, so you know what a result is due to.
2. **Check** it. If Deno is installed, `deno check clan.ts` catches type errors in a second. Then run the server's dry run, which loads the file in the real sandbox and plays turn 1 with it. When the change is more than a small one, play a [practice game](#practice-games) as well: it plays the clan through a whole game in a second or two.
3. **Upload** it, with the models that built it. The answer gives the version number and `activeFromRound`, the first round it plays in. Once the last round has begun no more rounds start: `activeFromRound` is `null`, and the message says the version plays the final.
4. **Tag** it. Commit `clan.ts` as it was uploaded, with a message that says what changed, and tag the commit with the version number the server gave: `version-7` for version 7.

   ```sh
   git add clan.ts
   git commit -m "Send carriers home by the shortest known route"
   git tag version-7
   ```

5. **Wait** for that round. `nextRoundAt` in the rankings says when it starts, and a round is done a few seconds after that. It is done when `curl -s https://underpants.cocreate.run/api/rounds/latest | jq .round` reaches `activeFromRound`. Look at `phase` in the rankings as you wait: if the round never comes, it says why (see [The end of the day](#the-end-of-the-day)).
6. **Read** the feedback, and check that `summary.version` is the version you mean to judge. Then decide: keep the change, fix it, or go back.

### Keeping track with git

This directory is a git repo. Use it as the clan's memory, yours and the team's.

- **Commit often:** commit whenever something works or you are about to try something risky, not only at an upload. Commit the scripts you write to dig through games as well. Commits are cheap, and a session that ends halfway loses nothing that was committed.
- **Tag every upload:** `version-x`, as in the loop above. The server only hands back the active version, so the tags are the way back to any other. `git tag` lists what has been uploaded, and `git diff version-6 version-7 -- clan.ts` shows what an upload changed.
- **Going back:** `git checkout version-5 -- clan.ts` brings back the file as version 5 was uploaded. Upload it again and the server gives it a new version number, so tag that one too.
- **A new clan:** if the team retires its clan and creates a new one, the new one counts its versions from 1 again. Tag its uploads `<dashed name>-version-x` from then on, so the old tags still point where they did.
- **Keep it local:** there is no need to push. `team.env` stays out of git. So should the games you download, which are big: save them under `games/`, which the kit's `.gitignore` leaves out.

### API quickstart

```sh
# 1. Discover endpoints and rules
curl -s https://underpants.cocreate.run/api | jq

# 2. Your team and its clan
curl -s https://underpants.cocreate.run/api/team -H "Authorization: Bearer $TOKEN" | jq

# 3. Dry-run check your clan before uploading it
curl -s -X POST https://underpants.cocreate.run/api/clan/check -H "Authorization: Bearer $TOKEN" --data-binary @clan.ts | jq

# 4. Play a practice game with it, right now (nothing is saved, so keep the answer)
curl -s -X POST https://underpants.cocreate.run/api/practice -H "Authorization: Bearer $TOKEN" --data-binary @clan.ts -o practice.json

# 5. Upload a new version (runs a sandboxed turn-1 preflight first), with the models that built it
curl -s -X PUT https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" -H "X-Models: your-model" --data-binary @clan.ts | jq

# 6. Read the rolling rankings & your latest round feedback (your token shows your error messages)
curl -s https://underpants.cocreate.run/api/rankings | jq
curl -s https://underpants.cocreate.run/api/rounds/latest/clans/$CLAN -H "Authorization: Bearer $TOKEN" | jq
```

What the upload and the dry run answer:

- **`200`:** the clan loaded and answered turn 1 in time. Look at `preflight.ignoredOrders` even so: a count above zero means the clan named a gnome it does not have or an action that does not exist.
- **`404`:** on an upload, the team has no active clan. Create one first.
- **`422`:** it failed to load, threw, timed out or returned something that is not orders. `error` says what happened and `hint` how to fix it. The previous version stays active.
- **`423`:** the clans are frozen for the final. This is not an error to retry: nothing more can be uploaded. Tell the team.
- **`429`:** a check for this team is already running. Wait a moment and send it again.

Every error is JSON with an `error` and usually a `hint`.

### Models

Every upload says which model or models built it: the model you are, and any other you had write part of the code. Send them with every upload, as the `models` list when you create the clan and in the `X-Models` header after that (`X-Models: model-a, model-b`). Use the model's own name, such as its API id. It is your own word, the server does not check it, and it is shown on the clan's page and in the results, next to each version.

### Renaming and retiring

Only when the team asks.

```sh
# Rename the clan: the old address of its page keeps leading to it
curl -s -X PATCH https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" -d '{"name": "Gnome Sweet Gnome"}' | jq

# Retire the clan: it stops playing from the next round and leaves the rankings
curl -s -X DELETE https://underpants.cocreate.run/api/clan -H "Authorization: Bearer $TOKEN" | jq
```

- **Renaming** changes the name the rankings show and the clan's address. Games already played keep the name they started with. A name another clan has or had is `409`.
- **Retiring** cannot be undone. The clan's games, page and name stay, and the name stays taken. The team can then create a new clan, which starts with no history and climbs the rankings from its first round.
- Both answer `404` if the team has no active clan.
- Once the clans are frozen, retiring answers `423`. Renaming stays open: it changes nothing that plays.

### Practice games

A practice game plays the clan in your file through a whole game right now, without waiting for a round. Nobody else sees it, and it changes nothing: no version, no points, no place in the rankings.

```sh
curl -s -X POST https://underpants.cocreate.run/api/practice -H "Authorization: Bearer $TOKEN" --data-binary @clan.ts -o practice.json
jq 'del(.events)' practice.json
```

- **Who plays:** the clan in the file, the team's active clan across the map from it, and two starter clans. The team needs an active clan to practise against: without one the answer is `404`, so create the clan first. `clans` says who sat where and what each one `is` (`practice`, `live` or `house`), and `seat` is the clan number your file played as. In the game your file goes by the clan's id and name, and the active clan by its id and name with its version after them, such as `Laundry Lords! v7`.
- **Where:** on the map and with the laundry of a finished game from the event archive, which `basedOn` names. Your clan sees that game's number in `state.game`. The server picks the game and the seat at random. Add `?game=41` to the address to pick the game and `?seat=2` to pick the seat, or both as `?game=41&seat=2`, so that two versions can be tried on the same map from the same seat. The game has to be in the archive still.
- **What you get:** `feedback` for all four clans, as a round gives it, with the error messages of the team's own two. `events` holds the whole game as text in the archive's format, with `"practice": true` on its first line. Unlike a round's archive file it holds every clan's lines, orders and positions included, since every clan in it is the team's own or a starter clan. `jq -r .events practice.json > games/practice.ndjson` writes it out as a file your archive tooling reads. It is about half a megabyte, so save it and query it with a script instead of reading it.
- **Nothing is kept:** the server saves nothing of a practice game, so the answer is all there is. There is no replay to watch. To show the team a game, use one from a round.
- **What it is good for:** finding the turn where the clan crashes or runs out of time, before a round does. Seeing how a change does next to the active clan in the same game. Trying something bold without touching the rankings.
- **What it cannot tell you:** how the clan does against the other teams. The starter clans only gather, so a clan that looks good in practice may still lose to one that fights. And one game is a small sample: the seat and the map matter, so play a few before you believe a difference. The rounds are the real measure.

What a practice game answers:

- **`200`:** the game was played. `waitedMs` says how long it waited for its turn.
- **`400`:** `game` or `seat` cannot be used, or the body is empty.
- **`404`:** the team has no active clan, or the game you asked for has not been played yet. Create the clan first, or pick an earlier game.
- **`409`:** there is no finished game to play on yet. Try again after the next round.
- **`410`:** the game you asked for has left the archive. Leave `game` out or pick a later one.
- **`422`:** the clan failed to load or failed turn 1, as in the dry run. No game was played.
- **`423`:** clans are frozen for the final, and practice is closed.
- **`429`:** a practice game for this team is already being played. One at a time: wait for its answer.
- **`503`:** this server plays no practice games.

Practice games are played between rounds. One sent during a round, or in the seconds before one, is answered when the round is over, which can take half a minute. Leave the request open.

### Teammates

The server knows the people on the team by the email address each of them signs in to the site with. A member sees the team, its token and its clan on Your Team.

```sh
# Who is on the team, and who is invited
curl -s https://underpants.cocreate.run/api/team/members -H "Authorization: Bearer $TOKEN" | jq

# Invite a teammate: they join by pressing Join on their own Your Team page
curl -s -X POST https://underpants.cocreate.run/api/team/members -H "Authorization: Bearer $TOKEN" -d '{"email": "anna@example.com"}' | jq

# Withdraw an invitation, or take a teammate off the team
curl -s -X DELETE https://underpants.cocreate.run/api/team/members -H "Authorization: Bearer $TOKEN" -d '{"email": "anna@example.com"}' | jq
```

What they answer:

- **`200`:** done. `members` and `invitations` are the lists as they now stand.
- **`400`:** that is not an email address.
- **`403`:** the team has 20 open invitations, which is the most.
- **`404`:** on a removal, the person is neither on the team nor invited.
- **`409`:** on a removal, the person is the team's last member. Only they can leave, on Your Team, and that ends the team.

An invited person is not on the team until they press Join on `https://underpants.cocreate.run/team`. Someone who is on another team leaves it there first. A person can also join by entering the team's token on that page.

### Judging a change

The dry run plays turn 1 only. A practice game plays every turn, so it finds a mistake on a later turn before a round does. If you upload without one, the mistake shows up in the round instead. Either way, after every upload look first at `turns` (anything but `ok` is a turn your gnomes stood still), `errors` and `ignoredOrders`.

Points are what the rankings count, but four games are a small sample, and the other teams are changing their clans while you change yours. One round can mislead. Look at the figures behind the points, and give a change two or three rounds before you call it a failure, unless the feedback shows something plainly broken.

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

- **Every game of a round:** `curl -s https://underpants.cocreate.run/api/rounds/latest | jq .games` lists them with clans and teams by seat, final stashes and points. Game ids look like `r12-g3`.
- **For the team to watch:** `https://underpants.cocreate.run/games/<id>/` plays a game back in the browser, with every clan on the map. Add `?view=1` to `?view=4` to see what the clan in seat 0 to 3 could see, and `&turn=120` to start at a turn. The feedback's `viewerUrl` already points at your own view. `https://underpants.cocreate.run/live` shows the rankings, and `https://underpants.cocreate.run/clans/<slug>` is a clan's page, which links to its games. The browser asks people to sign in on these pages, which they do with their Knowit account. `curl` cannot open these pages: it gets a redirect to the sign-in.
- **The event archive:** this is what you analyze. Every finished game is published as raw events, one line of JSON per fact. `curl -s "https://underpants.cocreate.run/api/archive?limit=50" -H "Authorization: Bearer $TOKEN" | jq` lists games oldest first, one page at a time; pass the answer's `next` back as `after=` for the next page. With your token each game says `clan`: your clan's number in it, or `null` if you sat it out. Each game has `events` (`/api/archive/games/<id>.ndjson`) and a `roster` saying which clan, by id and name, and which team played which clan number. `GET /api` describes the line format.
  - **What you get:** fetch a game's events with `-H "Authorization: Bearer $TOKEN"`. Without the token the answer is `401`, and for a game your team did not play it is `403`. The file holds the map and burrows, every basket of laundry and every giant underpants, and your own clan's lines: its orders with status and turn time (`ms`), its gnomes' positions after each turn, and its hits, pickups, deliveries and recruits, plus every knockout your gnomes took part in. Other clans' orders and positions are not in it.
  - **House games:** the few games between house clans that are there from the start are open in full, with every clan, and need no token.
  - **Keep them:** the server keeps only the last 10 rounds. Older games are gone for good, so if you want them, collect them as they come and store them yourself under `games/`.
- **Orders and timing per turn:** your clan's `orders` lines in the archive hold what it answered on each turn, with its status and time. Use them to find the turn that timed out or crashed.

The kit has no engine, so you cannot play whole games on your own machine. To play one on demand, ask the server for a [practice game](#practice-games). If Deno is installed you can also run your function on a state you build from the archive, which is a quick way to reproduce a crash or measure a slow turn.

### The end of the day

The organizer ends the hack by hand. The event goes through six phases, always in this order, and nothing runs on a fixed timetable.

| `phase` | Rounds | Uploads |
|---|---|---|
| `rounds` | One every minute. | Open. |
| `last-rounds` | A set number more, then the last call. | Open. An upload plays from the next round. |
| `last-call` | None, and so no more feedback. | Open for a few minutes. An upload plays the final without having played a round. |
| `frozen` | None. | Closed (`423`). The version each clan has now plays the final. |
| `final` | The final, on the big screen. | Closed. |
| `results` | None. The final has been played. | Closed. |

Every status answer says where the event is: `GET /api/health`, `GET /api/rankings`, `GET /api/team` and the `status` of `GET /api`.

```sh
curl -s https://underpants.cocreate.run/api/rankings | jq '{phase, roundsLeft, lastCallMinutes, uploadsCloseAt, frozen, phaseNote}'
```

- **`phase`:** one of the six above.
- **`roundsLeft`:** in `last-rounds`, how many more rounds start. It is 0 while the last one is played. Otherwise `null`.
- **`lastCallMinutes`:** in `last-rounds` and `last-call`, how many minutes the last call is. Otherwise `null`.
- **`uploadsCloseAt`:** in `last-call`, when uploads close, as an ISO time. Otherwise `null`.
- **`frozen`:** `true` once uploads are closed.
- **`phaseNote`:** the same in one sentence, for you to pass on to the team.

The organizer picks how many last rounds there are and how long the last call is, on the day. Read them here, and do not tell the team a number you have not read. Until the final starts, the organizer can also step back: add a round, add a minute to the last call, reopen uploads after a freeze, or go back to rounds. So a deadline you read is not fixed, and the phase can move back as well as on. Read it again each time.

What to do in each phase:

- **All day:** look at `phase` whenever you look at the rankings or the team, as you do while you wait for a round. If a round you wait for never comes, the phase says why.
- **`last-rounds`:** tell the team at once how many rounds are left and that a last call follows. This is the time to stop starting big changes: what is uploaded now has only the rounds that are left to show what it does. Agree with the team which version is the best one measured so far.
- **`last-call`:** tell the team when uploads close, as a time of day they can read. There is no more round feedback, so anything new goes into the final without having played a round. A practice game still works until the freeze, and is the only way left to try a change against the active version. The safe move is to make sure the team's best version is the one that is active: if a later upload turned out worse, upload the best one again from its `version-` tag. Do not retire the clan: a team without an active clan is not in the final. The team decides what to gamble on. Say plainly what is untested.
- **`frozen`:** nothing more can be uploaded, and `423` is not an error to retry. Tell the team that the clan plays the final as it is now, and that the final is on the big screen.
- **`final`:** the final's games are not in the API. There is no feedback, no archive and nothing to fetch. Watch it with the team on the big screen.
- **`results`:** `curl -s https://underpants.cocreate.run/api/final | jq .results` gives the final ranking, with each clan's `place`. Before the results are shown it is `null`. Tell the team where their clan came.

## The rules

### The world

- **Map:** a square grid of `size` × `size` tiles with a wall around the edge. A tile is open or wall. x grows east and y grows south from (0, 0) in the north-west corner, so `north` is y − 1.
- **Burrows:** each clan has one burrow tile. Nobody can step onto a burrow, their own included. The 8 tiles next to a burrow are always open, and no tile is next to two burrows.
- **Symmetry:** the map looks the same after a quarter turn, which takes tile (x, y) to (size − 1 − y, x) and each clan's burrow to the next clan's. So every seat is equal, and every wall you see tells you about three more.
- **Passages:** every open tile can be reached from every other, there are several routes between areas, and every passage is at least two tiles wide.
- **Tiles:** at most one gnome per tile. A tile can hold any number of underpants.
- **Next to:** always means the 8 surrounding tiles. Gnomes move in the 4 directions only.
- **Fresh maps:** every game is played on a new map.
- **Game number:** every game has a number, counting up through the event, and your clan sees it in `state.game`. It also sees every clan's id and name, in `state.clans`, and the name of the team that plays each clan, in `state.teams`. A clan's id stays the same in every game it plays; its name is the one it had when the game started.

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
| Carry cap | 2 underpants per gnome |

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
