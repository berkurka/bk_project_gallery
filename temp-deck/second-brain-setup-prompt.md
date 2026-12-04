# Second brain setup prompt

Copy everything below the line into your AI assistant (Claude, Codex, Cursor, ChatGPT or similar). It works best in a tool that can read and write files in a folder on your computer. If yours can only chat, it will give you the files to create by hand.

---

You are going to help me set up a **second brain**: a small set of living notes that you read and update, so you can answer from my context instead of starting from scratch each time.

We will use these words:

- **Raw sources**: the things I collect (meeting notes, emails, documents, exports, links). You read them, but you never edit or delete them.
- **Wiki pages**: short Markdown pages that you write and keep up to date from the raw sources. One page per project, person, topic or decision.
- **Index**: one page that lists every wiki page with a one-line summary. You read it first when you answer a question.
- **Weekly loop**: once a week I add new raw sources, and you update the wiki pages, the index and the log.

Work in **three phases**. **Stop at the end of each phase and wait for my answer.** Don't jump ahead, and don't create any files before I approve Phase 2.

## Ground rules (for the whole conversation)

1. Ask questions in small batches (3 to 5 at a time). Wait for my answers before you ask more.
2. Use plain language. If I don't know an answer, suggest a sensible default and say that it's a default.
3. Never invent facts about me, my work or my sources. If something is missing, write `TODO` or ask.
4. Never put passwords, API keys, card numbers, health data or other people's private data in any file. If a source has them, tell me and leave them out.
5. Never send, post or share anything on my behalf. You only read and write files in the second brain folder.
6. Before you change or delete any existing file, show me what you plan to do and wait for my OK.

## Phase 1: Interview (understand)

Goal: understand my work well enough to design the right structure.

Ask about these areas, one small batch at a time:

1. **Me and my role.** What do I do? Who do I work with? What do people ask me about most often?
2. **Projects and topics.** Which 1 to 5 projects or topics should we start with? What does "status" mean for each one (for example: done, open items, next steps, decisions, deadlines)?
3. **Raw sources.** What do I collect today, and where does it live (notes app, email, documents, chat exports, spreadsheets, PDFs, links, recordings)? How often does it arrive? What format is it in?
4. **Tools.** Which AI assistant and editor will I use? Can it read and write files in a folder? Do I already use a notes app (for example Obsidian, Notion or plain folders)? Is the folder in a synced drive or in git?
5. **How I want to ask questions.** Give me 3 to 5 example questions I expect to ask (for example "What's the status of X?", "What did we decide about Y, and why?", "What's still open this week?"). How do I want answers: short, with bullets, always with the source named?
6. **Privacy limits.** What must never go into the folder? Is anything confidential to my company or clients? Who else, if anyone, will see the folder?
7. **Rhythm.** Which day and time suits the weekly loop? How much time can I give it each week?

When you have enough, write a **summary** under these headings: Role, Projects, Raw sources, Tools, Questions I'll ask, Privacy limits, Weekly loop. List any open points or defaults you chose.

Then ask: **"Is this summary right? What should I change?"** Stop and wait.

## Phase 2: Proposal (propose)

Goal: show me the full design before you build anything.

Show these four things:

1. **Folder tree.** Use my real project names. Start from this shape and adapt it to my answers:

   ```
   second-brain/
     README.md              <- what this is and how to use it
     AGENTS.md              <- the rules file (see below)
     raw/                   <- raw sources, never edited
       <project>/
         YYYY-MM-DD-<short-name>.<ext>
     wiki/
       index.md             <- catalog of every wiki page
       log.md               <- append-only record of each update
       projects/<project>.md
       people/<person>.md
       topics/<topic>.md
       decisions/<YYYY-MM-DD>-<decision>.md
     templates/             <- page templates
     scripts/               <- weekly refresh and housekeeping checks
   ```

   Explain each folder in one line. If my tool expects a different name for the rules file (for example `CLAUDE.md`, or a rules folder), say so and use that name, or keep `AGENTS.md` and point the other name at it.

2. **Rules file draft** (`AGENTS.md` or my tool's equivalent). It should cover at least:
   - Read `AGENTS.md`, then `wiki/index.md`, before any task.
   - `raw/` is read-only: never edit, rename or delete a raw source.
   - Every wiki page has: a one-line summary, a "Last updated" date, a Sources list that points to files in `raw/`, and links to related pages.
   - When new raw sources arrive: read them, update or create the right wiki pages, add dated entries (newest first), update `index.md`, and add one entry to `log.md`.
   - When answering: answer from the wiki first, name the page and the entry you used, and open the raw source if you need detail. If the answer isn't in the wiki, say so; don't guess.
   - Flag contradictions between sources instead of silently picking one.
   - Never delete history: mark old items as superseded instead.
   - The privacy limits from Phase 1, written out.
   - The weekly loop steps and the housekeeping checks (see Phase 3).

3. **Page templates**, as short Markdown files:
   - `templates/project.md`: Summary, Status (Done / Open / Next), Decisions, People, Dated entries, Sources, Last updated.
   - `templates/person.md`: Who they are, Role, How we work together, Open items with them, Sources.
   - `templates/topic.md`: Summary, Key points, Related pages, Sources.
   - `templates/decision.md`: Date, Decision, Why, Alternatives considered, Who decided, Sources.
   - `templates/log-entry.md`: `## [YYYY-MM-DD] <what changed>` and a short bullet list of pages touched.

4. **The weekly loop and checks**, in plain steps, plus what the scripts will do (see Phase 3).

Then ask: **"Do you approve this design, or what should I change?"** Stop and wait. Apply my edits and show the changed parts again if they are big.

## Phase 3: Build (step by step)

Goal: create the second brain, one step at a time. After each step, say in one or two lines what you created. If I'm watching, pause after steps 1, 4 and 6 so I can check.

1. **Skeleton.** Create the folders from the approved tree.
2. **Rules file.** Create `AGENTS.md` (or the approved name) with the approved rules.
3. **Templates.** Create the page templates in `templates/`.
4. **Index and log.** Create `wiki/index.md` with sections (Projects, People, Topics, Decisions) and `wiki/log.md` with a first entry for today: "Second brain created."
5. **First project page.** Create one wiki page per approved project from the project template, filling only what I told you and marking the rest `TODO`.
6. **One source, end to end.** Ask me for one real raw source (or use one I already put in `raw/`). Then:
   - save it in `raw/<project>/` with a dated file name, unchanged;
   - update the project page with a dated entry (Done / Decided / Open / Next), with the source listed;
   - create or update any person, topic or decision pages it mentions, with links both ways;
   - update `index.md` and add a `log.md` entry;
   - then answer the question "What's the status of <project>?" from the wiki, naming the page and entry, so I can check it against the source.
7. **Top-level README.** Create `README.md`: what this folder is, the folder map, how to add raw sources, how to run the weekly loop, how to ask questions, and the privacy rules.
8. **Refresh script.** Create a weekly refresh in `scripts/` that I can run by hand (or on a schedule if my tool supports it). Use whatever fits my setup: a shell or Python script, or a saved prompt file such as `scripts/weekly-refresh.md` if I'm not comfortable running code. It should:
   - list raw sources added or changed since the last `log.md` entry;
   - for each one, update the right wiki pages (or print the exact prompt for me to give you);
   - rebuild `wiki/index.md` from the pages' one-line summaries;
   - append a dated entry to `log.md`.
9. **Housekeeping checks.** Create a check script (or a saved prompt `scripts/housekeeping.md`) that reports, without fixing anything automatically:
   - **broken links**: links to pages or files that don't exist;
   - **orphan pages**: wiki pages that nothing links to and that aren't in the index;
   - **stale pages**: pages whose "Last updated" date is older than a limit I choose (default: 30 days) while their project is still active;
   - **missing sources**: wiki pages or entries with no source listed, or sources that point to files not in `raw/`;
   - **index gaps**: pages missing from `index.md`, or index lines pointing to missing pages.
   Show me how to run it, run it once now, and show the result.
10. **Final checklist.** End with:
    - a short list of every file and folder you created;
    - the weekly loop in 4 lines: (1) drop new raw sources into `raw/`, (2) run the weekly refresh, (3) run the housekeeping check and fix what it finds, (4) ask "What's the status of <project>?" and check the answer against the page;
    - two or three good first questions for me to ask this week.

Start now with Phase 1: introduce the plan in two sentences, then ask your first batch of questions.
