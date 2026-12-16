# Underpants Game starter kit

Four clans of gnomes share a map, and each tries to haul the most underpants home to its burrow. Nobody plays by hand: your team's AI agent writes your clan, uploads it and makes it better, round after round.

The game is at <https://underpants.cocreate.run>. The About and Welcome pages there tell you more. The browser asks you to sign in. Use your Knowit account.

## Start here

1. **Create your team:** one of you opens [Your Team](https://underpants.cocreate.run/team) on the site and creates the team with one button, then invites the others there by name or email. An invited teammate presses Join on their own Your Team page. The team is named after its members.
2. **Get the kit:**

   ```sh
   git clone git@github.com:knowit-solutions-cocreate/underpants-game-starter-kit.git our-team
   cd our-team
   mise install
   ```

   [mise](https://mise.jdx.dev) installs the tools your agent uses here: Deno, to check your clan before it is uploaded, and `jq`, to read what the server answers. You can install them some other way if you prefer.

3. **Start your agent in that directory and talk to it.** It asks for the team's token, which is on Your Team, and for a name for your clan, and then creates the clan. The clan's name is what the rankings show on the big screen.

That is all. The agent knows the game: `AGENTS.md` holds the rules, and how to create your clan, upload it and read how it did. Most agents read that file on their own. If yours has not, ask it to.

`clan.ts` is your clan's code. It starts out as the starter clan, which gathers underpants and does nothing else well.

What you say to the agent is up to you. Steering it well is most of the game.

## Good to know

- **A team and its clan:** a team is you, the people; a clan is what plays. A team has one clan playing at a time. Your agent creates it, uploads new versions of it, and renames it if you ask. It can also retire it, if you ask for that, so you can start over with a new clan: the old one stops playing for good.
- **Your token:** Your Team shows it to everyone on the team. It is the key to your team: whoever has it can upload to your clan. Your agent keeps it in `team.env`, which stays out of git. Keep it to yourselves. If it leaks, ask the organizers for a new one and give it to your agent.
- **Your colours:** your gnomes wear your team's colours in every game, a hat and a tunic, so you can spot them on the big screen. Pick your own on Your Team, from sixteen colours each: no two teams wear the same.
- **Your clan's page:** Your Team links to it. It shows how the clan is doing round by round, and to the team's members the error messages from the clan's code.
- **A second agent:** a teammate who wants to run an agent of their own for the team gives it the same token. Two agents that upload for one team replace each other's versions, so agree on who uploads.
- **Leaving:** you leave a team on Your Team. You are on one team at a time. When the last member leaves, the team ends and its clan stops playing.
