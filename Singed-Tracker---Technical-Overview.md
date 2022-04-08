# Singed Tracker

## Useful Links
- [Riot Games API](https://developer.riotgames.com/docs/lol#_overview)
- [Discord Python Wrapper](https://discordpy.readthedocs.io/en/stable/)
- [Python MongoDB Reference](https://www.w3schools.com/python/python_mongodb_getstarted.asp)

## Workflow

The workflow of Singed Tracker will have to follow a sequence of events, because of the nature of the bot having many integrations. 

Effectively, the bot will follow this sequence of events:
1. Bot will detect if specific users are in the DB, are active in the voice channels, and are in League of Legends game.
2. If game ends, we record the game data from the users.
3. Users can now use commands from the README.md
```
!list - list all users in the server
!add - add user to the tracking stats
!leaders - list top 10 users in the discord
!stat [user] - find stats for specific user
!leaders [stat] - find top users in a specific stat
```

## How?

### 1 - Detection of User in Voice Channel and in League of Legends, and in DB.

To save memory, speed and efficiency three requirements must be satisfied to start the tracking of League of Legends game data. This list is also in order of what we should detect first, i.e priority.

1. User must be in a Voice Channel (If not in a voice channel, probably playing solo, doesn't fit use case of tracking amongst friends)
2. User must be in DB. (If not in DB, no point checking other stuff)
3. User must be a in a League game (After past two checks, now we check if in a league game)
4. Check if multiple members pass all of these checks, if they do start tracking.

Once these four detections are satisfied we can now, have the bot on standby to capture game data once the game is over.

#### Detection if in the Voice Channel

We will utilize the `discord.py` event: `on_voice_state_update`. This event detects when a member joins, leaves, muted, deafened in a voice channel.
- When a member joins -> start tracking
- When a member leaves -> stop tracking

#### Detection if in the Database

When we know know that the member is in a voice channel, we need to know if they are in the DB.
- Create `mongoDB` CRUD, read the member with `discordId`, and check if they are in the the DB.

Easy.

#### User is in a League of Legends game

User is in Voice channel, is in DB, now we detect if user is in a League of Legends game.

We will utilize the `discord.py` event: `on_member_update`, which detects activity, which we can now use to check if user is in a League of Legends game.

After all these checks are passed, we start tracking.

Done.

### 2 - If game ends, we record the game data from the users.

#### How to detect when game is over?

1. Use `discord.py` event: `on_member_update`
2. Use a Riot Games API implementation, that will be called every 5-10, minutes to see if the current game is over, if over stop checking.

I'm not sure (1) will work because I'm not sure how League of Legends interacts when in client vs. when in game, I guess we will find out...

I think periodically checking is the easier way. I'll do that, unless the other way is equally as easy (better performance).

## Data

What type of data would we be grabbing, we'll first pass we would want performance data.

### Performance Data

- Total Deaths
- Total Kills
- Total Assists
- Total CS
- Total DPS
- Total Damage Taken
- Total Damage to Turrets
- Total Gold Earned
- Total Tower Destroyed

### API Endpoints we need

*Base URI: https://na1.api.riotgames.com/*

**Summoner Endpoint: https://na1.api.riotgames.com/lol/summoner/v4/summoners/by-name/{summoner_name}**

- Used for getting the *puuid*, *id*, *encryptedSummonerId (which is id)* from a summoner. Essential to the API.

**Spectator Endpoint: https://na1.api.riotgames.com/lol/spectator/v4/active-games/by-summoner/{encryptedSummonerId}**

- Used for checking if a summoner is currently in a game, and the *gameid*.

**Matches endpoint: https://na1.api.riotgames.com/lol/match/v5/matches/by-puuid/{puuid}/ids**

- Used for finding the match ids. The most recent one is at the top.

**Match endpoint: https://na1.api.riotgames.com/lol/match/v5/matches/{matchId}**

- Used for finding specific game data.

### Data Grabbing Workflow





