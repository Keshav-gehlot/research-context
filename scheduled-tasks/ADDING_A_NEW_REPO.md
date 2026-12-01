# Adding a new repo so the scheduled tasks can reach it

Current setup (from 1 Dec 2026): all three scheduled tasks run inside the "GitHub scheduled tasks repair" chat. They reach exactly the repos attached to that chat. A scheduled run can't attach repos itself.

1. Create the repo on GitHub.
2. Make sure the Claude GitHub App covers it: https://github.com/apps/claude/installations/select_target (only needed if you chose "Only select repositories").
3. Open the "GitHub scheduled tasks repair" chat and type: "Attach Keshav-gehlot/<new-repo> with push access and add it to the right task prompts." Do this in that chat, not a new one.
4. Check: ask it to run the daily brief once. The new repo must show OK, not "couldn't check".

Don't archive or delete that chat: the three tasks live in it.
Renaming a repo on GitHub counts as a new repo: repeat steps 3 and 4.
Saved prompts: /home/user/task-backup/NEW_*_prompt.md
