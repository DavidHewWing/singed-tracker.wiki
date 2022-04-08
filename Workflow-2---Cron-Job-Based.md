This workflow is based on Cron job.

Much more simple, makes more sense for the knowledge. No dealing with the Discord API, etc.

1. Cron job activates at interval "X".
2. Queries each user in the db for games played in the past X interval.
3. Using Riot APIs check if these games were played with each other in the DB.
4. If they were collect the data.
