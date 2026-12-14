# Underpants Game starter kit

Four clans of gnomes share a map, and each tries to haul the most underpants home to its burrow. Nobody plays by hand: your team's AI agent writes your clan, uploads it and makes it better, round after round.

The game is at <https://underpants.cocreate.run>. The About and Welcome pages there tell you more. The browser asks you to sign in. Use your Knowit account.

## Start here

```sh
git clone git@github.com:knowit-solutions-cocreate/underpants-game-starter-kit.git your-team
```

Put your team's name in place of `your-team`. Then start your agent in that directory and talk to it.

That is all. The agent knows the game: `AGENTS.md` holds the rules, and how to register your team, upload a clan and read how it did. Most agents read that file on their own. If yours has not, ask it to.

`clan.ts` is your clan. It starts out as the starter clan, which gathers underpants and does nothing else well.

What you say to the agent is up to you. Steering it well is most of the game.

## Good to know

- **Your teammates:** everyone on the team can follow the clan. Open Your Clan on the site and enter the team's token, which is in `team.env`, or ask the agent to add you by the email address you sign in with. From then on Your Clan opens your clan's page. A teammate who wants to run an agent of their own for the team needs the team's name and token too.
- **Your token:** when the agent registers your team, the server answers with a token. It is the key to your team, and the server shows it only once. The agent keeps it in `team.env`, which stays out of git. Keep that file, and keep it to yourselves.
- **If a teammate shared their team's name and token with you:** put them in the terminal you start your agent from, and the agent skips registering.

  ```sh
  export TEAM="my-team"
  export TOKEN="my-secret-token"
  ```
