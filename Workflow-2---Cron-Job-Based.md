This workflow is based on Cron job.

Much more simple, makes more sense for the knowledge. No dealing with the Discord API, etc.

1. Cron job activates at interval "X".
2. Queries each user in the db for games played in the past X interval.
3. Using Riot APIs check if these games were played with each other in the DB.
4. If they were collect the data.

## Implementation

1. Add user to the Discord
2. Every two hours do the following.
3. Create a Unique Set of all users past match ids
4. Filter match data to check if match data has all 5 users in mongodb.
5. If all users present add to the performance data of that game to the mongodb.
