Once daytrace is connected to Claude, Cursor, or Claude Code ([setup](Connecting-AI-assistants)), you can ask your
assistant about your own working time in plain language. Answers come from what daytrace has already collected
on your Mac: app and window activity, calendar and Granola meetings, mail, Slack, commits, PRs, and Confluence
edits. The assistant decides which tools to call. You don't need to name them.

## What it's good at

**Reconstructing a moment.** "What was I doing at 2:30 yesterday?" returns the activity blocks around that time
(app, category, project) and anything that happened then: a mail you sent, a commit, a Slack burst, or a meeting
with its Granola notes.

**Summing up a stretch of time.** For a day, a week (Sunday to Saturday), a month, or any date range, it reports:

- active time, meeting time, and your longest focus stretch
- time per project, with commits and PRs
- what shipped: PRs, releases, issues, and wiki (Confluence) pages
- the meetings you had, each with its topics and action items
- action items assigned to you that are still open
- for a week or month you've already written up in the app, its narrative, themes, and next steps

**Finding things.** A keyword search over Granola meeting notes, the subjects of mail, commits, and meetings,
and saved week and month write-ups. You can narrow it by project and date. It returns up to 8 hits, and the
assistant can open any note in full.

**Combining all three.** Because the assistant can call the tools more than once and reason over the results,
it can answer questions no single view shows: comparisons, timelines, drafts built from your actual week.

## Example questions

### Daily recall

- What did I do today?
- What was I working on around 10:45 this morning?
- I lost an hour after lunch yesterday. Where did it go?
- When did I start and stop working on Tuesday?
- Was I in a meeting at 3pm on October 22? What was it about?

### Weekly and monthly reviews

- Summarize my week.
- How much of this month went to meetings versus focused work?
- Which projects took most of my time in October?
- Which day this week did I get the most focus time?
- Compare this week with last week. What changed?
- What did I ship this month?

### Meetings and follow-ups

- What action items do I still have open from this week's meetings?
- What did we decide in Thursday's planning meeting?
- What am I waiting on other people for?
- Give me the notes from my last meeting about the export pipeline.
- Which meetings this month were about the data portal, and what came out of them?

### Finding past work

- When did we last talk about the migration timeline?
- Find my notes that mention "rate limit".
- What did I commit to the atlas project between November 1 and 7?
- When did I send the mail about the budget renewal?
- Did I write anything in Confluence about onboarding last month?

### Writing from your data

- Draft my weekly status update from what I actually did this week.
- Write standup notes for this morning: yesterday, today, and blockers.
- Make a timesheet for last week, broken down by project.
- Write a one-paragraph summary of my October for my manager.
- List everything I shipped this quarter, grouped by project, for my performance review.

### Patterns

- How many hours a day am I actually active, on average, this month?
- Which days this month were heaviest on meetings?
- How much time this week went to email and chat?
- Am I getting less focus time than last month?

## Tips for better answers

- **Give a time frame.** "This week", "since Monday", and "October 1 to 15" all work. Without one, the assistant
  usually assumes today.
- **Use project names as they appear in daytrace.** Projects come from your `[project_titles]` rules, so search
  and per-project totals use those names.
- **Ask for the note.** Search and summaries return short excerpts. Ask to "open the full note" for the whole
  Granola write-up.
- **Write up weeks in the app first.** If you've summarized a week or month in the desktop app, `summary` and
  `search` include that narrative, which gives the assistant much better context.
- **Sync first for very recent activity.** Data is as fresh as the last `daytrace sync` (every 10 minutes with
  the background agent).

## What it can't do

- **It can't see private time.** Anything your rules mark private comes back only as a start and an end, with no
  app, title, or project.
- **It can't search window titles.** They show up in time-based answers ("what was I doing at…") but not in
  keyword search.
- **It can't read message or mail bodies.** daytrace stores when you sent mail or posted in Slack, and the mail
  subject, but not the text. Slack links are never returned.
- **It can't see anything daytrace didn't collect.** Time before you ran `daytrace init`, or from sources you
  haven't connected, isn't there.
- **It can't change anything.** All four tools only read. The assistant can't edit, delete, or sync your data.

## Privacy reminder

What a tool returns is sent to the assistant's model provider (Anthropic, or whichever model Cursor uses). That
includes window titles, mail subjects, and meeting note text. That's why the tools stay off until you run
`daytrace kb enable`. A copy of every result is kept in `~/.daytrace/audit/mcp/`, so you can check exactly what
was shared.

## Tools reference

| Tool | Inputs | Returns |
|---|---|---|
| `at` | `time` (ISO-8601, default now), `window` (minutes either side, default 15) | Activity blocks and events around that time, with meeting note ids and digests |
| `summary` | `kind` (`day`/`week`/`month`) and `date`, or `start` and `end` | Totals, focus, projects, per-day rows, what shipped, meetings, open items, saved write-up. A single day also includes its blocks |
| `search` | `query`, plus optional `project`, `start`, `end` | Up to 8 hits: notes, subjects, and write-ups, with excerpts |
| `note` | `id` (from `search` or `at`) | The note's title, meeting time, and full Markdown |
