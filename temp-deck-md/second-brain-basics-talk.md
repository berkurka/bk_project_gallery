# Your Second Brain with AI

## Slide 1: Your Second Brain with AI

SECOND BRAIN  /  BASICS

Bernardo Almeida

Notes your assistant reads, updates
and builds on, week after week.

A beginner talk  ·  works with any AI assistant

**THE QUESTION** · EXAMPLE

> “What’s the status of the churn model?”

TODAY THE ANSWER IS SPREAD ACROSS

- A Slack thread from Tuesday
- Experiment notes in a notebook
- A chat you can’t find anymore

By the end, your assistant answers it from one file.

BK

**Notes:**

Open with the question on the right: "What's the status of the churn model?" The churn model is a fictional data-science project we'll follow all talk (EXAMPLE, not a real company or real numbers).

Ask the room: if your manager or PM asked you that right now, where would you look? Usually the answer is spread across a Slack thread, experiment notes in a notebook, and a chat with an AI assistant you can't find anymore. You end up re-reading everything and re-explaining it to the assistant.

Tonight's promise: by the end of 25 minutes you'll know how to set up a small "second brain": a few plain notes your AI assistant reads and keeps up to date, so a question like this gets answered from one file, with a source you can open.

This works with whatever assistant you already use: ChatGPT or Codex, Claude, Cursor, or another one. Intuition first, then a concrete example, then a live demo, then how to start in 10 minutes.

(~2 min) Sources: none needed; the churn model project is fictional EXAMPLE data.

## Slide 2: Without it, every chat starts from zero

SECOND BRAIN  /  BASICS · 02

**WHAT YOU HAVE NOW**

- Slack: “is the model done?”
- Notebook: churn_v7.ipynb
- Chat from last week
- Metrics_FINAL.csv
- Email from the PM
- Whiteboard photo
- Another new chat
- Data dictionary.xlsx

**ONE QUESTION**

> “What’s the status of the churn model?”

**01 Chat forgets**

A new chat knows nothing about last week.

**02 Files are scattered**

Slack, notebooks, CSVs, email: all in different places.

**03 You re-explain**

Every time, you paste the same background again.

BK

**Notes:**

The problem in one picture. On the left is what most of us have for any project: a Slack thread asking "is the model done?", a notebook called churn_v7, a CSV called Metrics_FINAL, an email from the PM, a whiteboard photo, a data dictionary, and several chats with an AI assistant.

On the right is the one question we actually want answered.

Three things go wrong:
1. Chat forgets. Most AI chats start each new conversation without last week's details, unless you set up memory or paste them in again.
2. Files are scattered. The facts live in five places, so neither you nor the assistant sees the whole picture.
3. You re-explain. Every time, you paste the background again, and probably a slightly different version each time.

The fix isn't a smarter model. The fix is giving the assistant one small, up-to-date place to read from. That's the second brain.

(~2 min) Sources: none; general description. All file names are fictional EXAMPLE data.

## Slide 3: DEFINITION

SECOND BRAIN  /  BASICS · 03

A second brain is a small set of living notes your AI assistant reads and updates, so it answers from your context instead of starting from scratch.

**SMALL**

A handful of plain text files, not your whole drive.

**LIVING**

Updated every week with what changed.

**READ FIRST**

The assistant opens these notes before it answers.

**YOURS**

Plain files you can open, check and fix yourself.

BK

**Notes:**

Here's the definition I want you to remember: a second brain is a small set of living notes your AI assistant reads and updates, so it answers from your context instead of starting from scratch.

Unpack the four words at the bottom:
- Small: a handful of plain text files. Not your whole drive, not every email you've ever received.
- Living: they change every week. Something got decided, a date moved, a new open item came up: it goes in the file.
- Read first: you tell the assistant to open these notes before it answers. That's the whole trick.
- Yours: they're plain files (often Markdown, .md). You can open them, read them, and fix them. Nothing is hidden inside an app.

The phrase "second brain" was popularized by Tiago Forte's "Building a Second Brain" method for personal notes. What's new with AI is that you don't have to do all the filing yourself: the assistant does the writing and bookkeeping, and you check it.

(~2 min) Sources: Forte Labs, Building a Second Brain overview: https://fortelabs.com/blog/basboverview/ ; idea of an AI-maintained notes wiki: Andrej Karpathy, "LLM Wiki" gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## Slide 4: Library vs. second brain

SECOND BRAIN  /  BASICS · 04

**Library**

*A library reading room with wooden bookshelves, study tables, and a view through to more stacks.*

**Library: you go look it up**

Search, grab a passage, answer, forget.

**VS**

**Second brain**

**Churn model — notes vault** · MOCK · EXAMPLE

type   decision
date   2026-12-02

Decision — use a 90-day churn window

30 days was too noisy; 90 days matches billing cycles.

**LINKS**

- Feature decisions
- Experiment log
- Week of Dec 4

**GRAPH VIEW**

- Data sources
- Experiment log
- Churn model
- Week Dec 4
- Feature decisions

**Second brain: notes that link and grow**

Every note connects to the next, and stays.

Photo: Asturio Cantabrio, CC BY-SA 4.0, Wikimedia Commons

BK

**Notes:**

The core intuition, in one picture.

Left: a library. All the knowledge is there, but you have to go look it up every time. You search, grab a passage, answer your question, and walk away. Next time you start over. Nothing in the library changes because you visited.

Right: a second brain. It's a set of notes that link to each other: the Churn model note links to data sources, feature decisions, the experiment log and this week's notes. When something new happens, a note gets updated, and the links stay. Over time it gets richer instead of resetting.

The dark notes window on the right is a MOCK in the style of an Obsidian vault, made for this slide (EXAMPLE data, not a screenshot of a real app). The "graph" is the idea that notes point to each other; apps like Obsidian can show it, but you don't need any special app. Plain folders work fine.

(~2 min) Photo: "Hamamatsu Municipal Sakuma Library reading room" by Asturio Cantabrio, CC BY-SA 4.0, via Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Hamamatsu_Municipal_Sakuma_Library_reading_room_ac_(1).jpg (license: https://creativecommons.org/licenses/by-sa/4.0). Photo downscaled and cropped. Vault view on the right is a mock with fictional data.

## Slide 5: Look it up, search it, or build on it

SECOND BRAIN  /  BASICS · 05

|  | LIBRARY | RAG | SECOND BRAIN |
| --- | --- | --- | --- |
|  | You go look it up | AI searches your docs | AI keeps notes for you |
| What it stores | Books and papers | Your files, cut into chunks | Short linked notes about your work |
| How you get answers | You find the page and read | Pulls chunks for each question | Reads the notes it already wrote |
| Does it compound? | No: you start over | No: starts fresh each time | Yes: each update builds on the last |
| Who organizes it | A librarian, or you | Nobody: search does the work | Your assistant; you check it |
| EXAMPLE · Churn model | Read the survival-analysis textbook | Search every notebook for “90-day” | Open the project file: window, features, last run |

RAG = retrieval-augmented generation: the AI retrieves pieces of your documents, then writes an answer.

BK

**Notes:**

Three ways to get answers from your stuff.

Library: you go look it up. You find the right page and read it yourself.

RAG, short for retrieval-augmented generation: this is what happens when you upload files to most AI tools. The AI cuts your documents into chunks, and for each question it searches for the most relevant chunks and writes an answer from them. It works, but it starts fresh each time. Ask a question that needs five documents, and it has to find and stitch the pieces together again, every time.

Second brain: the assistant reads new material once and writes it into a small set of linked notes, then keeps those notes current. Next time, it reads the notes it already wrote. That's why it compounds: each update builds on the last.

Andrej Karpathy describes exactly this contrast in his "LLM Wiki" idea file: with RAG "the LLM is rediscovering knowledge from scratch on every question", while a wiki the LLM maintains is "a persistent, compounding artifact."

The bottom row makes it concrete with our EXAMPLE churn model: in a library you'd read the survival-analysis textbook; with RAG you'd search every notebook for "90-day" each time; with a second brain you open the project file and see the churn window, the features and the last run.

When to use which: library for deep reading and original sources; RAG for big piles of documents you rarely touch; second brain for ongoing projects you ask about every week.

(~2 min) Sources: Karpathy, "LLM Wiki" (gist, checked Dec 3 2026): https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f ; RAG original paper: Lewis et al. 2020, https://arxiv.org/abs/2005.11401 ; Claude Help Center notes that large project knowledge switches to RAG: https://support.claude.com/en/articles/9517075-what-are-projects

## Slide 6: What it looks like: just folders and text files

SECOND BRAIN  /  BASICS · 06

One folder per project. Plain .md files you can open in any app.

**MY SECOND BRAIN** · EXAMPLE

- ■  My Second Brain/
  - READ-THIS-FIRST.md — How to work with me: read this, then the project file.
  - ■  Projects/
    - ■  Churn model/
      - README.md — The project file: status, open items, next steps.
      - decisions.md — Dated decisions, e.g. the churn window.
      - experiment-log.md — Each run: date, what changed, result.
      - data-sources.md — Tables, owners, refresh dates.
      - ■  weekly/ — Raw notes you drop in each week.
    - ■  Pricing forecast/ — Same pattern, one folder per project.

**TIP**

Some tools look for a set name: AGENTS.md (Codex, Cursor) or CLAUDE.md (Claude Code).

BK

**Notes:**

Here's what a second brain actually looks like. No special software: a folder with a few text files. This is an EXAMPLE layout for the fictional churn model project.

- READ-THIS-FIRST.md at the top is the instructions file. It tells the assistant how you work: read this first, then the project's file before answering; add dated entries; never delete old notes; say "not in the notes" when something is missing. Some tools look for a specific name: Codex and Cursor read AGENTS.md, Claude Code reads CLAUDE.md (and can read AGENTS.md). Use the name your tool expects, or just tell the assistant to read your file.
- Projects/ has one folder per project: Churn model, Pricing forecast.
- README.md is the project file: one page with status, open items and next steps. This is the file that answers "what's the status?"
- decisions.md: dated decisions, for example which churn window you chose and why.
- experiment-log.md: one line per run: date, what changed, what happened.
- data-sources.md: which tables you use, who owns them, when they refresh.
- weekly/: raw notes you drop in: meeting notes, pasted Slack threads, notebook summaries.

Plain Markdown files open in any editor, in Obsidian, in VS Code or Cursor, in Google Drive. You can always read and fix them yourself.

(~2 min) Sources: Codex reads AGENTS.md before doing any work: https://developers.openai.com/codex/guides/agents-md ; Claude Code reads CLAUDE.md at the start of every session and can use AGENTS.md: https://code.claude.com/docs/en/memory ; Cursor supports AGENTS.md and project rules: https://cursor.com/docs/context/rules . All project names and files are fictional EXAMPLE data.

## Slide 7: The weekly loop: capture, update, ask

SECOND BRAIN  /  BASICS · 07

**01 Capture**

You drop this week’s notes, Slack threads and run summaries into weekly/.

**02 Update**

Your assistant adds a dated entry to the project file.

**03 Ask**

Questions get answered from the file, with the source named.

every week

**Projects / Churn model / README.md** · EXAMPLE

```text
## Dec 4, 2026

Done: retrained with the 90-day churn window.
Decided: drop the support-ticket feature (it leaks the future).
Open: PM sign-off on the alert threshold, by Dec 10.
Next: shadow run in production, Dec 8.

## Nov 27, 2026

Data refresh fixed. Churn window still open: 30 or 90 days.
```

BK

**Notes:**

This is the habit that makes it work. Three steps, once a week.

01 Capture. During the week you drop things in weekly/: meeting notes, a pasted Slack thread, a two-line summary of a notebook run. No formatting needed.

02 Update. Once a week you ask your assistant: "Read READ-THIS-FIRST.md, then this week's notes, and add a dated entry to the Churn model README. Keep the Open items list current." It writes an entry like the one at the bottom: what got done, what was decided and why, what's still open, what's next. Older entries stay below, so you keep the history.

03 Ask. When anyone asks "what's the status?", your assistant reads one file instead of searching everything, and tells you which entry it used.

The arrow goes back from Ask to Capture: next week you start again, and the file gets one entry richer. That's the compounding from earlier slides.

If your assistant supports scheduled tasks you can automate step 2 later. Start by doing it by hand.

(~2 min) Sources: none; recommended practice. README content is fictional EXAMPLE data (no real metrics).

## Slide 8: AI tools for your second brain

SECOND BRAIN  /  BASICS · 08

Examples, not a ranking. Use the assistant you already have.

**Codex**
by OpenAI

*The OpenAI logo: a black interlocking knot.*

**BEST AT**

Working inside a folder of notes

**PROS**

+  Reads and edits files in the folder you choose
+  Reads AGENTS.md before it starts any work

**CONS**

–  Aimed at software work; needs the app, CLI or IDE plug-in

**Claude**
by Anthropic

*The Claude logo: a black twelve-point starburst.*

**BEST AT**

A project with your files and instructions

**PROS**

+  Projects hold your files plus custom instructions
+  Claude Code reads CLAUDE.md every session

**CONS**

–  Large project files are searched (RAG), not kept as a wiki

**Cursor**

AI code editor

*The Cursor logo: a dark cube with a white cursor triangle beside the word CURSOR.*

**BEST AT**

Editing many notes at once

**PROS**

+  Agent searches across the files in your folder
+  Rules or AGENTS.md give lasting instructions

**CONS**

–  Built for code: expect a learning curve

Logos are trademarks of their owners. ChatGPT, Gemini and others work too.

BK

**Notes:**

Three examples of tools that work well for this. Not a ranking, and not a recommendation to buy anything: use the assistant you already have. What matters is that it can read your notes file and, ideally, edit it.

Codex by OpenAI. Best at working inside a folder of notes. In the ChatGPT desktop app you can open a folder and it can read and modify the files in it; Codex also reads an AGENTS.md file before it starts any work, which is your "read this first". Downside: it's aimed at software development, and you install the app, CLI or IDE extension.

Claude by Anthropic. Best at a project with your files and instructions. Claude Projects hold uploaded files plus custom project instructions. Claude Code (the file-based version) reads CLAUDE.md at the start of every session and can keep its own auto memory. Downside for second-brain work: when project knowledge gets large on paid plans, Claude switches to RAG, so the uploads are searched, not maintained as a linked wiki. You still want the assistant to keep your project file up to date.

Cursor. An AI code editor, best at editing many notes at once. Its agent searches across the files in your folder, and project rules or an AGENTS.md give it lasting instructions. Downside: it's built for code, so expect a learning curve.

Same pattern in all three: a folder, an instructions file, and a project file.

(~2 min) Sources (checked Dec 3 2026):
Codex AGENTS.md guide: https://developers.openai.com/codex/guides/agents-md
Codex / ChatGPT desktop quickstart (open a folder; it can read and modify files): https://developers.openai.com/codex/quickstart
Claude Projects (files + instructions; RAG for large knowledge on paid plans): https://support.claude.com/en/articles/9517075-what-are-projects
Claude Code memory (CLAUDE.md every session, AGENTS.md, auto memory): https://code.claude.com/docs/en/memory
Cursor rules and AGENTS.md: https://cursor.com/docs/context/rules
Cursor agent search: https://cursor.com/docs/context/semantic-search
Logos via Wikimedia Commons: OpenAI symbol https://commons.wikimedia.org/wiki/File:OpenAI_logo_2025_(symbol).svg ; Claude symbol https://commons.wikimedia.org/wiki/File:Claude_AI_symbol.svg ; Cursor https://commons.wikimedia.org/wiki/File:Cursor_logo.svg . Trademarks of their owners.

## Slide 9: Live demo

SECOND BRAIN  /  BASICS · 09

Two prompts. Watch where the answer comes from.

**IN**

**1  UPDATE**

Read READ-THIS-FIRST.md. Then add a dated entry to Projects/Churn model/README.md from the notes in weekly/.

**2  ASK**

What’s the status of the churn model? Name the file and the entry you used.

**OUT** · EXAMPLE

Churn model, as of Dec 4

Done: retrained with the 90-day window.
Open: PM sign-off on the threshold, by Dec 10.
Next: shadow run in production, Dec 8.

**SOURCE**

Projects/Churn model/README.md
Entry “Dec 4, 2026”

BK

**Notes:**

Live demo. Two prompts, typed into whatever assistant you have open with the example folder.

Prompt 1 (Update): "Read READ-THIS-FIRST.md. Then add a dated entry to Projects/Churn model/README.md from the notes in weekly/."
Show the README before and after: a new "Dec 4, 2026" entry appears at the top with done, decided, open and next.

Prompt 2 (Ask): "What's the status of the churn model? Name the file and the entry you used."
The answer comes back short: retrained with the 90-day window; open item is the PM's sign-off on the threshold; next step is a shadow run. Plus a source line pointing at the README and the Dec 4 entry. Open the file and show the answer matches. That's the habit: the answer cites the file, and you can check it in seconds.

Everything here is EXAMPLE data for a fictional project.

Backup if the network or the tool misbehaves: show this slide. The right side is exactly what a good answer looks like.

(~2-3 min) Sources: none; fictional EXAMPLE demo.

## Slide 10: Start in 10 minutes

SECOND BRAIN  /  BASICS · 10

**01 One folder**

Make a folder called My Second Brain.

**02 One project file**

e.g. Projects/Churn model/README.md

**03 One instruction**

READ-THIS-FIRST.md: “read this, then the project file”

**04 One question**

“What’s the status of the churn model?”

**STARTER PROMPT  ·  COPY AND PASTE**

```text
You help me keep a second brain in this folder.
1. Read READ-THIS-FIRST.md before every task.
2. Help me write Projects/[project]/README.md with: goal, people, decisions (dated), open items, next steps. Ask me about anything missing.
3. When I share notes, add a dated entry at the top and keep Open items current. Never delete old entries.
4. When I ask about the project, answer from this file and name the entry you used. If it isn’t there, say so.
```

**THEN ASK**

“What’s the status of the churn model?”

BK

**Notes:**

You can start tonight, in about 10 minutes. Four "ones":

01 One folder. Make a folder called My Second Brain.
02 One project file. Pick ONE project you get asked about, for example Projects/Churn model/README.md. A page is plenty.
03 One instruction. Create READ-THIS-FIRST.md with one line: "Read this, then the project file, before you answer." (If your tool looks for AGENTS.md or CLAUDE.md, use that name.)
04 One question. Ask "What's the status of the churn model?" (or your own project) and check the answer against the file.

On the right is a starter prompt you can paste as-is into any assistant that can see the folder. It asks the assistant to read your instructions first, interview you to fill in the project file, add dated entries when you share notes, never delete old entries, and always say which entry it used, or say so when the answer isn't there.

That last line is the most important: it keeps the assistant honest and makes checking easy.

(~2 min) Sources: none; recommended practice. AGENTS.md / CLAUDE.md conventions cited on slides 6 and 8.

## Slide 11: Mistakes to avoid, and what stays private

SECOND BRAIN  /  BASICS · 11

| Label | Issue | Instead |
| --- | --- | --- |
| MISTAKE | Dumping your whole drive into chat | Start with one project and one page. |
| MISTAKE | Never updating the file | Run the weekly loop, or it goes stale. |
| MISTAKE | Trusting answers without checking | Open the note it cites before you act. |
| MISTAKE | Treating chat history as the brain | The files are the brain. Chats come and go. |
| PRIVACY | Putting secrets in your notes | Keep passwords, API keys, cards and customer data out. |
| PRIVACY | Letting it send things for you | You read and approve anything that goes out. |

BK

**Notes:**

Six things that go wrong, and the fix for each.

1. Dumping your whole drive into chat. More isn't better: the assistant gets confused and you can't check anything. Start with one project and one page.
2. Never updating the file. A stale project file gives confident, outdated answers. The weekly loop is the whole point.
3. Trusting answers without checking. The assistant can misread or mix things up. That's why we ask it to name the entry it used: open the note before you act on it.
4. Treating chat history as the brain. This is the big one, highlighted in blue. Chats get long, get lost, get cut off. The files are the brain; chats are just how you talk to it.

Two privacy rules:
5. Keep passwords, API keys, card numbers and customer data out of your notes. Anything in the folder may be sent to the AI service when the assistant reads it.
6. You approve anything that goes out. Let the assistant draft the email to the client; you read it and press send.

(~2 min) Sources: none; recommended practice. On files being sent to the model when an agent opens them, see Cursor's search docs ("that file content can still be included in the model request"): https://cursor.com/docs/context/semantic-search

## Slide 12: Try it on one project

SECOND BRAIN  /  BASICS · 12

THIS WEEK

**01 Pick one project**

Like your churn model: the one people ask about.

**02 Write a one-page file**

Status, open items, next steps.

**03 Ask the status question**

Then check the answer against the file.

**Questions?**

Ask about setup, tools, privacy,
or your own project.

BK

**Notes:**

Close with one small assignment for this week:

1. Pick one project, the one people ask you about most. For a data scientist that might be your churn model.
2. Write a one-page file for it: status, open items, next steps. Or paste the starter prompt and let your assistant interview you.
3. Ask your assistant the status question, and check the answer against the file.

If that works, add the weekly loop. If it still works in a month, add a second project, like the pricing forecast. That's how a second brain grows: one useful page at a time.

Then open it up for questions. Prompts if the room is quiet: "Which assistant are you using today?", "What project would you start with?", "What would you never put in the folder?"

(~1 min + Q&A) Sources: none. Example projects are fictional.

## Slide 13: Resources

SECOND BRAIN  /  BASICS · 13

Appendix. Links are also in the speaker notes.

| Topic | Resource | Link |
| --- | --- | --- |
| THE IDEA | Andrej Karpathy, “LLM Wiki” | gist.github.com/karpathy/442a6bf555914893e9891c11519de94f |
| SECOND BRAIN METHOD | Forte Labs, Building a Second Brain | fortelabs.com/blog/basboverview |
| CODEX | Custom instructions with AGENTS.md | developers.openai.com/codex/guides/agents-md |
| CLAUDE | Projects, and Claude Code memory (CLAUDE.md) | support.claude.com  ·  code.claude.com/docs/en/memory |
| CURSOR | Rules and AGENTS.md | cursor.com/docs/context/rules |

BK

**Notes:**

Appendix, for people who want to go deeper. Full links:
- Karpathy, "LLM Wiki": https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Forte Labs, Building a Second Brain overview: https://fortelabs.com/blog/basboverview/
- Codex AGENTS.md guide: https://developers.openai.com/codex/guides/agents-md
- Claude Projects: https://support.claude.com/en/articles/9517075-what-are-projects
- Claude Code memory: https://code.claude.com/docs/en/memory
- Cursor rules: https://cursor.com/docs/context/rules
- Library photo (slide 4): Asturio Cantabrio, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Hamamatsu_Municipal_Sakuma_Library_reading_room_ac_(1).jpg
