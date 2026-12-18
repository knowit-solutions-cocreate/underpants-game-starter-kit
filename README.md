# Underpants Game starter kit

Four clans of gnomes share a map, and each tries to haul the most underpants home to its burrow. Nobody plays by hand: your team's AI agent writes your clan, uploads it and makes it better, round after round.

The game is at <https://underpants.cocreate.run>. The About and Welcome pages there tell you more. The browser asks you to sign in. Use your Knowit account.

## Start here

1. **Create your team:** one of you opens [Your Team](https://underpants.cocreate.run/team) on the site and creates the team with one button, then invites the others there by name or email. An invited teammate presses Join on their own Your Team page. The team is named after its members.
2. **Get the kit:**

   ```sh
   git clone https://github.com/knowit-solutions-cocreate/underpants-game-starter-kit.git our-team
   cd our-team
   mise install
   ```

   [mise](https://mise.jdx.dev) installs the tools your agent uses here: Deno, to check your clan before it is uploaded, and `jq`, to read what the server answers. You can install them some other way if you prefer.

3. **Start your agent in that directory and say hello.** It asks for the team's token, which is on [Your Team](https://underpants.cocreate.run/team), and for a name for your clan, which is what the rankings show on the big screen. Then it creates the clan, and within a minute your clan is playing. Follow the rounds and the rankings on [Live](https://underpants.cocreate.run/live). The agent tells you how the clan plays now and offers a few directions to take it in: pick one, or tell it what you have in mind.
4. **Make it better, round by round.** Every game has a replay, so you can see how your gnomes really played. Your agent can also go through the games' data and sum up what worked and what did not. Use both to find what to change, and how to counter the other clans, then tell your agent.

   Work as a team and keep the loop short: change one thing, upload it, see how it does over the next few rounds, then decide what to try next. Split the work: one of you watches replays, another reads your clan's page for its results and errors, a third works out the next idea. Everyone can run an agent with the team's token, but each upload replaces your clan's code: if two agents upload, the second overwrites the first. Agree on who uploads.

The agent knows the game: `AGENTS.md` holds the rules, and how to create your clan, upload it and read how it did. Most agents read that file on their own. If yours has not, ask it to.

`clan.ts` is your clan's code. It starts out as the starter clan, which gathers underpants and does nothing else well.

What you say to the agent is up to you. Steering it well is most of the game.

## Good to know

- **A team and its clan:** a team is you, the people; a clan is what plays. A team has one clan playing at a time. Your agent creates it, uploads new versions of it, and renames it if you ask. It can also retire it, if you ask for that, so you can start over with a new clan: the old one stops playing for good.
- **Your token:** Your Team shows it to everyone on the team. It is the key to your team: whoever has it can upload to your clan. Your agent keeps it in `team.env`, which stays out of git. Keep it to yourselves. If it leaks, ask the organizers for a new one and give it to your agent.
- **Your colours:** your gnomes wear your team's colours in every game, a hat and a tunic, so you can spot them on the big screen. Pick your own on Your Team, from sixteen colours each: no two teams wear the same.
- **Your clan's page:** Your Team links to it. It shows how the clan is doing round by round, and to the team's members the error messages from the clan's code.
- **A second agent:** a teammate who wants to run an agent of their own for the team gives it the same token. Two agents that upload for one team replace each other's versions, so agree on who uploads.
- **The end of the day:** the organizer ends the rounds. A few more are played, then comes a last call of a few minutes with no rounds and uploads still open, and then the clans are frozen. The version your clan has then plays the final, on the big screen. Your agent tells you as each step comes. Make sure your best version is the active one when uploads close, not your newest experiment.
- **Leaving:** you leave a team on Your Team. You are on one team at a time. When the last member leaves, the team ends and its clan stops playing.
