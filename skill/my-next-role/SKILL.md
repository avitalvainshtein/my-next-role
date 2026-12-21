---
name: my-next-role
description: Sets up "My Next Role", a personal job-search dashboard that runs on the user's own Claude account, plus a daily job-scanning scheduled task. Use this whenever the user wants to set up, install or create a job-search dashboard, a job tracker, or an automatic daily job scan, or says things like "הקם לי לוח חיפוש עבודה", "אני רוצה לוח למשרות", "set up My Next Role", even if they do not name the skill.
---

# My Next Role: setup

The user wants their own job-search dashboard. Setup has two parts: publish the dashboard as an Artifact, then create one daily scheduled task that scans public job boards and writes matching jobs into that dashboard. Everything lives in the user's own Claude account, so nothing is shared with the skill's author and the runs use the user's own quota.

Reply to the user in Hebrew unless they write in another language. Keep it short and free of jargon, and use gender-neutral wording (plural forms such as "פותחים" or "נא ל..."), since you do not know who the user is.

Some tools below (`declare_capabilities`, `create_scheduled_task`, `list_scheduled_tasks`) may be deferred: load their schemas with ToolSearch before calling them.

## Files in this skill
- `assets/dashboard.html`: the dashboard page (it asks the user for a short profile on first open).
- `assets/capabilities.json`: the permissions the page needs.
- `references/job-scan-prompt.md`: the full prompt of the daily scan task. It contains the placeholder `<ARTIFACT_URL>`.

## Steps

1. **Publish the dashboard.** Call the artifacts `guide` (intent "other", then topic "pages") if you have not yet this session. Publish `assets/dashboard.html` as a new artifact titled "My Next Role" with `publish_files` (as `index.html`, using the file's absolute path). Then declare the capabilities with `declare_capabilities` using the exact contents of `assets/capabilities.json`. `declare_capabilities` needs a `base_version`, so call `read_declaration` first and pass the version it returns. The publish may warn that capabilities are not declared yet; the warning goes away after this step.
   Keep the artifact's claude.ai URL.

2. **Create the daily scan task.** Read `references/job-scan-prompt.md` and replace every `<ARTIFACT_URL>` with the URL from step 1. Leave all other angle-bracket tokens as they are (`<YYYY-MM-DD>`, `<score>`, `<board>` and so on): they are filled in by the scan at run time. Create the task with `create_scheduled_task`: taskId `my-next-role-daily-scan`, a short description, a Hebrew title such as "סריקת משרות יומית", cron `0 11 * * 0-4` (Sunday to Thursday, 11:00 local time), and the edited text as the prompt. The tool takes the prompt inline, so paste the file text verbatim (substituting only the URL) and do not shorten or rephrase it. First call `list_scheduled_tasks`: if that taskId already exists, tell the user and ask before creating another one. Do not run the task now: the profile is still empty, so the first run would only report that.

3. **Tell the user what to do next**, in three short points:
   - Open the link and answer the short questionnaire (field of work, experience, regions, what to hide, job titles). This is what the scan searches for.
   - Upload a CV in the "קורות חיים והתאמה" tab.
   - The scan runs only while the Claude app is open and the computer is awake; if it is closed at 11:00 the scan runs the next time the app opens.
   - The first scan runs on its own at around 11:00 on the next weekday (the system may delay it by up to 15 minutes). New jobs appear in the "משרות" tab under "מעניין". The scan may ask once to approve database tools; approving makes later runs smoother. Do not use "Run now" before the questionnaire is filled, because the profile is empty and the run would only report that.
   Give the link last, on its own line.

## Boundaries
- The dashboard and scan never send emails and never apply to jobs. Do not send anything or contact anyone as part of setup.
- Each scan uses the user's quota. Mention once that one run a day is recommended and that the task can be paused at any time.
- Do not fill in the profile or upload a CV on the user's behalf.
- If the user only wants to change their profile later, send them to the "פרופיל והעדפות" button at the bottom of the dashboard instead of re-running setup.
