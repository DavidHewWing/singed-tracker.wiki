# Singed Tracker

## Useful Links
- [Riot Games API](https://developer.riotgames.com/docs/lol#_overview)
- [Discord Python Wrapper](https://discordpy.readthedocs.io/en/stable/)
- [Python MongoDB Reference](https://www.w3schools.com/python/python_mongodb_getstarted.asp)

## Workflow
- [Workflow 1 - Real Time Data](https://github.com/DavidHewWing/singed-tracker/wiki/Workflow-1-(Real-Time-Tracking))
- [Workflow 2 - CronJob](https://github.com/DavidHewWing/singed-tracker/wiki/Workflow-2---Cron-Job-Based)

Due to complexity and short term nature of project, we will do a Cron Job.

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

1. Get the User - puuid, id, etc.
2. Get matches Id - in the last hour
3. Check database if multiple users are in the DB.
4. If multiple users (5 man) grab all their data and record the performance data.

https://drive.google.com/file/d/1PDgwzUnO3P9q4IPgEpwCOjKd_vXVJrE4/view?usp=sharing

### Extra Features

1. Simple Web Application
2. Historical data, every week track best performer.

