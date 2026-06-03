I have saved my GitHub Personal Access Token in the environment variables as GITHUB_TOKEN. 

Your task is to set up a daily cron job automation to back up only my "skills" folder to my private GitHub repository. 

Here are the specifications for this setup:
1. GitHub Repository URL: [MASUKKAN_URL_REPO_GITHUB_LU_DI_SINI]
2. Git Identity Name: Hermes Backup Bot
3. Schedule: Every day at 6:00 AM (local server time)
4. Scope: Back up ONLY the contents of the skills folder (do not back up the entire Hermes directory to save space and avoid file limits).

Please perform the following actions:
- Verify that you can access the GITHUB_TOKEN from the environment.
- Initialize Git, set the remote origin to my repo, and test cloning/pushing by running the backup script once right now.
- Register the daily cron job at 6:00 AM and provide me with the scheduled Task ID once it's successfully created.
