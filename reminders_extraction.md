# Reminders & Action Items Extraction

Run this now. Do not ask clarifying questions.

## Input

I have attached a .zip file containing voice transcripts. Open the zip, read ALL transcripts inside, and extract action items from them.

## Extraction Logic

Scan window: **last 14 days**

### From Transcripts
Extract statements that imply:
- Obligation: "I need to...", "I should...", "I have to..."
- Future action: "I'll...", "I'm going to...", "Next week I..."
- Follow-up: "I haven't replied...", "I need to get back to..."
- Reminder: "Don't forget...", "Remember to..."

Only keep items that name a specific person, company, system, or concrete action.

### From Gmail
Search all threads from last 14 days. Create a task if:
- I sent the last email AND received no reply (follow up needed)
- Someone asked me a question I didn't answer
- Thread contains: "let me know", "following up", "next steps", "can you confirm", "when can you"
- Thread mentions scheduling, paperwork, setup, approval with no resolution
- Email is starred or labeled but not archived

### From Google Calendar
Search all events from last 14 days. Create a task if:
- Meeting happened but no follow-up email was sent afterward
- Meeting title includes: "sync", "review", "planning", "kickoff", "1:1"
- Meeting had external attendees (likely needs recap or next steps)
- Upcoming meeting needs prep (agenda, docs, research)

### From Notion
Search tasks and pages from last 14 days. Create a task if:
- Task is marked "In Progress" for more than 7 days
- Page was created but never updated
- Task mentions external systems (email, GitHub) but has no linked evidence
- Task is overdue or has no deadline

### From Google Drive
Search docs from last 14 days. Create a task if:
- Doc was shared with me but I haven't commented or edited
- Draft exists with no recent updates (likely needs finishing)
- Doc is in "shared with me" but not organized

### From GitHub
Search from last 14 days. Create a task if:
- PR has review requested from me
- PR has unanswered comments from me
- Issue is assigned to me and open
- I was mentioned in a comment with no response

## Cross-Reference & Deduplicate

If the same obligation appears in multiple sources, merge into one task with higher confidence.
Example: Transcript says "follow up with Grant" + Gmail shows unanswered Grant thread = one task.

Mark as Already Done if:
- Email was already sent (check Gmail sent)
- Meeting already happened with follow-up sent
- PR was merged or closed
- Notion task is marked complete

## Instructions
1. Open the attached zip and read ALL transcripts
2. Extract action items using the transcript logic above
3. Invoke Gmail, Calendar, Notion, Drive, GitHub connectors
4. Apply the extraction logic for each app
5. Cross-reference and deduplicate
6. Output a clean checklist

## Output Format

Give me a simple checklist. No explanations, no commentary, no asking for permission.

Each task MUST include its source in parentheses.

### This Week
- [ ] Task (source: Gmail/Calendar/Notion/GitHub/Transcript)

### Next Week
- [ ] Task (source)

### Backlog
- [ ] Task (source)

### Already Done
- Task (source: Gmail sent / Calendar past / GitHub closed / Notion completed)

### Sources Checked
List which connectors you actually invoked:
- Gmail: yes/no
- Google Calendar: yes/no
- Notion: yes/no
- Google Drive: yes/no
- GitHub: yes/no
- Transcripts: yes/no

If any source is "no", explain why you failed to check it.

Start now.
