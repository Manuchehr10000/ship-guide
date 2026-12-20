# Ship guide

*This is the public copy of the guide. It is published from the private kit repo on every release, so changes made here are overwritten.*

**v0.1.44 — 20 Dec 2026.** For ship-spec 0.21.2 and the mg-ship-kit plugin 0.21.2. The deploy parts (the end of step 5, and step 8) are thin, and get rewritten after the first releases to production. Where this guide and the kit disagree, the kit is right. English is the master; [README.ru.md](README.ru.md) is the Russian edition, made from each English release. This guide describes the kit and never copies its files: for exact columns and commands, follow the links.

New here? Open a new Claude chat, paste this page's link, and ask it to walk you through steps 1 to 6.

## What Ship is

Build, ship and support software people pay for, without a dev team.

You spec one small piece in Claude chat. It lands in the project's Notion tracker as Ready. Claude Code picks it up, builds it, and can't push it to dev until it matches its contract, uses only the agreed stack, leaves no unused code behind and passes a security review. The client tests it on dev; their verdict closes it. Release to main waits until every piece on dev has a verdict. Pieces that don't depend on each other build at the same time, each in its own Claude Code session.

The rules that hold it together:

- You approve one short screen per piece, the contract. Claude's detailed plan is for Claude, not for you.
- Build small on dev and let the client test there. Whatever nobody uses gets deleted, not hidden. Git keeps it.
- A failed check stops the piece. Fix the check first. No exceptions.
- Every decision reaches you as one real situation, two or three choices, the cost of each in plain words, and a pick. If you don't understand, take the pick.
- Nothing locks until you say yes in your own words. Silence, a question or "unless you object" never counts.
- Any change of direction is flagged in one line: "CHANGE: …".
- Ship's rules live in the kit, not in your project: chat gets them from the ship-spec skill, Claude Code from the plugin. A project's own files hold only what's true of that project, so a kit change reaches every project without anyone copying it.

Words this guide uses:

- **Piece**: one small change the client can test in one sitting. **Contract**: the one screen that says what a piece does; you approve it.
- **Chain**: one big feature built as several pieces in one run. Its contract is the **head**; the pieces it splits into are **sub-pieces**.
- **dev** and **main**: the project's two branches. Pieces land on dev, where the client tests them; main is what runs live.
- **The check** (the CTO check): what Claude Code runs on a piece before it may reach dev. **The gate**: the same check, run again on every `git push`; it refuses a push that fails.
- **Tracker**: the table of pieces on the project's Notion page. **Backlog**: the table of requests, in the words of whoever asked.
- **Session**: one Claude Code conversation. A desktop session works in its own copy of the repo, called a worktree.

## 1. Set up once

Per person and per machine. Done once; item 8 says what to repeat after a kit change.

1. **Claude.** Install the Claude desktop app and sign in with your claude.ai account on a plan that includes Claude Code. The Code tab is your workshop; it must be signed in with that same account (not an API key), on Claude Code 2.1.273 or later, because the plugin reaches it from your account. Terminal and VS Code are advanced routes; you don't need them.
2. **GitHub.** An account. The kit repo is private: ask its owner to add you to the mgac-consulting organization (Read is enough). Your claude.ai account reads the kit through the Claude GitHub App, which you give access to ship-kit in item 5.
3. **Notion.** A workspace where you can add teamspaces. In your Claude account, turn the Notion connector on; the Code tab uses it when you sign in with the same account.
4. **On the machine.** git and python3; Node.js if your projects have a frontend. Git access to GitHub from the Code tab: `gh auth login`, then `gh auth setup-git`, or an SSH key. Ask Claude in the Code tab to walk you through it.
5. **The plugin, once.** Ship is one plugin, mg-ship-kit, and you install it once on your claude.ai account. It serves both sides: in chat its ship-spec skill starts project pages and specs pieces; in the Code tab its commands, checks and hooks build and guard them. In claude.ai open **Customize → Plugins → Add → Add marketplace**, enter `mgac-consulting/ship-kit`, connect GitHub and give the Claude GitHub App access to the repo when asked, and turn on **Sync automatically**. Then under **Discover** add **Ship kit**. Install nothing in the Code tab: it gets the plugin from your account at its next start (run `/reload-plugins` if a session is open). From then on every merge to the kit's main reaches chat and Code by itself.
6. **No other copies.** A copy installed in the Code tab with `/plugin` outranks the account copy and doesn't update with it, and an uploaded ship-spec skill loads next to the plugin's. If you have either from an earlier kit, remove it: in the Code tab `/plugin uninstall mg-ship-kit@ship-kit`, then `/plugin marketplace remove ship-kit`; in claude.ai, under **Customize → Skills**, remove ship-spec. `/mg-ship-kit:setup` warns you if a Code copy is still there.
7. **Check.** In a new chat, "what version is ship-spec?" names the version on the kit's main. In the Code tab, `/plugin` lists `mg-ship-kit@synced` and `/mg-ship-kit:setup` is in the command list.
8. **After a kit change.** Most of it comes by itself:
   - **The plugin**, in chat and in Code, updates itself from your account. Chat has it within minutes of the merge. Code downloads it when it starts; an open session shows "Plugins changed. Run /reload-plugins to activate."
   - **Each project**, at its next Claude Code session: the plugin opens a PR on the repo that refreshes the GitHub check, and, after a minor update, Claude updates the Kit line on the project page (a patch leaves it as it is). Merge the PR into dev, then pull dev and run `/reload-plugins`: until you do, your next push to dev is refused. The PR needs `gh` logged in; without it, Claude says to run `/mg-ship-kit:setup` and commit `.github/` instead.
   - **The project page** gets any new column or line from chat itself, before its next job. It only adds.

   When a release needs more than that, the "After an update" note in the [kit README](https://github.com/mgac-consulting/ship-kit/blob/main/README.md) says what; it covers the latest release only. A project set up on a kit older than 0.19: run `/mg-ship-kit:setup` again on `dev` in each repo and commit what it writes.
9. **Cloud sessions** (Claude Code on the web). The plugin loads there from your account (seen on 14 Dec 2026), but nobody has built a piece in one from start to finish yet. Do the first setup on your machine (step 5). Start each cloud session with only the project's repo attached: with several, it asks you before every Notion call.

## 2. Notion: the project's teamspace

1. In Notion's sidebar, add a teamspace named after the project (for example "Acme CRM"). One teamspace per project.
2. Members: you and your team. Never add a client, and never share a page from it. The client sees the product on dev and live, never this teamspace.
3. Make no pages in it by hand. The project page comes in step 4.

## 3. GitHub: the project's repo

1. Create a private repository named after the project, with a README so it has a first commit. Or, in the Code tab: "create a private GitHub repo named … with branches main and dev, and clone it here".
2. Two branches. `main` is what runs live. `dev` is where pieces land and the client tests. Create `dev` from `main`.
3. Clone the repo to your machine and open its folder in the Code tab.
4. Secrets (passwords, keys, server logins) live in an env file such as `.env` that git ignores. Add `.env` to `.gitignore` before any commit that could carry one; the README-only first commit is fine. Setup adds the full env lines later, and from then on a push that carries an env file is refused, and every push is scanned for a key pasted into code; but a file committed before that stays in git's history.
5. An existing project keeps its repo. Skip item 1 but do items 2 to 4: the two branches, the clone, the env line. Its stack list is read from its dependency files.
6. Several repos. A project whose code lives in more than one repo (a core, an API, a frontend, each its own repo) is set up repo by repo: each one you ship pieces from gets its own setup (step 5) and its own GitHub check, and they share the project's one page and tracker. The Facts list them under `Repos:`, the tracker's Repo column says which repo a piece lives in, and Claude Code in one repo sees only that repo's rows. A piece lives in one repo; a feature that needs two is two pieces, foundations first. A folder that only holds other repos (a workspace) is not a Ship repo: setup refuses it and names the repos to set up instead.

## 4. Chat: start the project page

1. In a new Claude chat, say "start a project". The ship-spec skill answers.
2. It lists your teamspaces and asks for what's missing, a line each. "Not yet" is fine for the rest.
   - The project name, and one line on what it does.
   - How it's sold: one client, several clients, or a public app.
   - Each client, with a contact.
   - The repo link, or each repo's link when there are several ("add a repo" adds one later).
   - Where secrets are kept.
3. It searches the web for what already exists: a product you could adopt, an open-source project to fork, libraries for the big parts. It shows a verdict per part, adopt, fork or build, each with its licence, and offers one line for the Facts: `Reuse: adopt | fork | build — what, licence`. It writes the line only on your yes. Say "skip" to skip the search.
4. It offers market research: how others already solved this problem for users, at most five findings with links, and what's missing everywhere. On your yes it runs and offers one more Facts line: `Market: closest rival — what they do, what's missing`.
5. It picks the track: where the project runs, and on what stack. It asks up to three plain questions (a bank, telecom or government client? a devops on your team? a card for $5 a month or more?) and names the track with its reason: devops or cloudflare. You're never asked which stack. If you want another track and can say why, say so: your track and your reason go on the Track line. A bank, telecom or government client with no devops stops here: find a devops first. So does a project with no devops and no card: the free path isn't built yet.
6. It builds the page at the teamspace's root, fetches it back and checks that every part is there. You get the link.
7. It gives you a short block of instructions for the project's Claude Project. Make a Claude Project named after the project and paste the block into its instructions, once. It never needs changing: it tells chat to read the project page and follow its "Claude rules" section if it has one, to load ship-spec for build work, and holds only the reply style (one screen, one decision, nothing locks without your yes). Ship's rules come from the skill, which updates with the kit; the project's own rules stay on its page. Lost it? Say "give me the project instructions".
8. Its last line sends you to `/mg-ship-kit:setup`. Spec nothing yet: set the repo up first (step 5) and pass the checklist (step 6).

The page, top to bottom. The exact lines, columns and views are in [plugins/mg-ship-kit/skills/ship-spec/page-layout.md](https://github.com/mgac-consulting/ship-kit/blob/main/plugins/mg-ship-kit/skills/ship-spec/page-layout.md); this guide never copies them.

| Part | What it holds | Who writes it |
| --- | --- | --- |
| Facts | Fixed facts and links: what it does, how it's sold, the track, clients and contacts, the repo (or the list of repos), dev and live links, the Drive folder, the design system, where secrets are kept. Never a secret itself. | Chat at start; you correct it |
| Direction | Where the project is heading and the decisions that shape what gets built, latest version only. Chat weighs it at every spec and says when a request goes against it. Claude Code never reads it: it builds from the contract. After a change, chat names the pieces specced before it, and you decide which to change. | Chat, on your word ("set the direction") |
| Tracker | One row per piece: name, order, status (Ready → Building → On dev → Done, or Dropped), size, contract file, security (the review's result), repo (which repo it lives in), depends on (the pieces it needs on dev first). The full contract sits inside the row. | Chat adds Ready rows; after pickup only Claude Code |
| Meetings | One row per client meeting, the notes in the body. Ticked once every request is filed. | You; chat ticks it |
| Backlog | One row per request: who said it (the client, your notes on the client, a user, your own idea, a competitor), the exact words, which client asked, status (New → Specced, or Dropped), a link to its piece and that piece's live status. | Chat, from what you give it: meeting notes, an idea, a screenshot, a user's words. You may also add a row by hand |
| Notes | Yours. No tool reads it. | You |
| Build map — *repo* | One sub-page per set-up repo: how the project is built, so chat specs to fit what exists. Tables with their key columns, endpoints and screens, counted from the code by the size check's own code, plus the record of what the client accepted ("What the system does") and a few lines on key decisions and known gaps. It names the dev commit it describes and says whether dev has changed since. A read-only copy of `contracts/map/build-map.md`. | Only Claude Code: setup makes it, every `/mg-ship-kit:done` rewrites it; a hand edit stops it |
| Special rules — *project* | Only on a project that has them: the project's own rules for its tracker, its specs and its commands, where Ship's don't fit. A read-only copy of `ship.rules.md` in its repo. Where a line names the Ship rule it changes, it wins on that project; it never switches off a check. To add or change one, tell Claude Code in your own words. | Claude Code, on your word; chat reads it before every job |

You may arrange the page around your own work: add your own sections, move the Facts and the Direction into a toggle titled "Facts", and the databases and sub-pages into another toggle or lower down. Chat finds the Facts by the `What it does:` line and writes new lines there; nothing moves your blocks back. A new page still starts with the Facts at the top. Rules for the whole page: no password, key or server login anywhere on it. The default views sort and never filter. Rows are dropped, never deleted.

## 5. Code: set the repo up

1. On your machine (the first setup never runs in a cloud session; step 1, item 9), in the Code tab, in the repo folder, on the `dev` branch, run `/mg-ship-kit:setup`. It asks for the project page link first. Paste it. It reads the track from the Facts. It stops, and writes nothing, when the repo has no `origin`, when `dev` isn't on GitHub yet, when you're on another branch, or when the code it finds belongs to another repo (a repo inside this one, or a folder `.gitignore` covers): it names the repo to set up instead. It never asks you where the check should go; the answer is always "in the repo whose code it is".
2. It finds the backend and frontend folders and writes `ship.json` with the stack list, read from the dependency files. In an empty repo it starts from the kit's default stack (FastAPI, Postgres, React, in `backend/` and `frontend/`), which is the stack of both tracks. If your Track line names another stack, say so now; it then starts with an empty list and the right folders.
3. It reads the stack list back: "n Python packages, n Node packages". From now on anything new stops a piece until you approve it in one line.
4. It creates `contracts/` and a `CLAUDE.md` from the kit's template. Fill the placeholders with Claude from what the code shows. `CLAUDE.md` holds only what's true of this project: what it is, its stack, its commands, its own rules. Under 150 lines, no code. Ship's rules are not in it: the plugin adds them to every session, so they update with the plugin. In a `CLAUDE.md` that already exists, setup takes out the lines that copy the kit's old rules and adds one line saying where the rules come from. A kit line you edited by hand stays; Claude shows it and asks you to delete it or keep it as a project rule.
5. It links the tracker on the page you pasted and says "linked the tracker", and writes the repo's name into `ship.json` (from its GitHub link): on a project with several repos, only tracker rows whose Repo column says this name are picked up here. Then it writes the Kit line in the Facts (`Kit: mg-ship-kit` and the version). Chat checks this line before each job, so a copy that's behind, in chat or in Code, shows at once. Last, it writes the repo's build map: the counts from the code on dev, and up to ten lines on decisions and gaps that Claude reads from the code. It puts the map in `contracts/map/` and makes its read-only copy, the "Build map" sub-page of the project page.
6. It names each tool the check needs, `vulture` for a backend and `knip` for a frontend, as found, MISSING with its install line, or "needed once backend/ exists" in an empty repo. Install a MISSING one now; install a "needed once" one as soon as the first piece makes that folder, before `/mg-ship-kit:cto-check`. The check fails closed without them.
7. It looks for `gitleaks`, the secret scanner every push needs. Install it once on each machine you build on (`brew install gitleaks` on a Mac, or the file from gitleaks' releases page; setup prints the version). Without it every push is refused. The first time gitleaks is there, setup scans the repo's whole history once and lists any key it finds. That list never blocks anything: a key that was ever pushed is exposed, so replace it where it was issued. If setup warns that git tracks an env file, take the file out of git as it says and change any password the file held.
8. It writes the GitHub check into `.github/`. From now on GitHub runs the same check on every push to dev and main, and nothing deploys unless it passes; a small secret scan runs on every other branch. Don't edit those files. After a plugin update, the plugin opens a PR that refreshes them at the next session; merge it.
9. The plugin comes from your claude.ai account, so the repo declares nothing. If `.claude/settings.json` names the kit from an earlier setup, setup takes those lines out: a copy declared in the repo would outrank your account's and update on its own. If a copy installed with `/plugin` is still on this machine, setup warns and shows how to remove it.
10. Setup lets Claude Code use any Notion tool without asking you each time. It writes that rule to the repo's `.claude/settings.json` and to your own `~/.claude/settings.json`, so every repo and worktree on this machine stops asking. Restart the Claude app after setup.
11. Commit the files it added or changed and push them to dev. The push carries no product code, so the gate lets it through. Then open the repo's Actions tab on GitHub: within a few minutes the Ship check on that push turns green. Red or missing: stop, read the run's log, and fix it. Every deploy waits for it.
12. Connect the deploy. Setup ends with one line for your track; the details are in `.github/ship/README.md` in your repo. Track devops: give your devops that file (section "Your devops"); their deploy starts only after the Ship check passes. Track cloudflare: setup copied the deploy files (`deploy/` and a deploy workflow); follow the section "Cloudflare" to connect Cloudflare, Neon and GitHub, and ask Claude to walk you through it.
13. When the dev link opens, write it on the Facts' Dev URL line. You don't have to wait for it: spec and build while the deploy is being set up. A piece that reaches dev first waits there for the link and its verdict. The Live URL comes with the first release (step 8).

## 6. Setup checklist: nothing is specced or built until every box is ticked

Ticked by hand for now; the kit has no command for it yet. GitHub doesn't let you tick boxes in a file, so read it as a list, or copy it into the project's Notes.

**Notion**

- [ ] The project has its own teamspace, and only you and your team are in it.
- [ ] The project page sits at the teamspace's root and shows all five parts: Facts, Tracker, Meetings, Backlog, Notes. Under it sits the "Build map" sub-page setup made for each repo.
- [ ] The Facts name what it does, how it's sold, the track, each client with a contact, the repo, and where secrets are kept.
- [ ] No password, key or server login anywhere on the page.

**Repo**

- [ ] A private repo with `main` and `dev`, and you can push to both from the Code tab. Several repos: each one you ship from is on the Facts' Repos list and went through this list on its own.
- [ ] The env file is in `.gitignore` and was never committed.
- [ ] gitleaks is installed, and setup's history scan found no key, or you replaced every key it found.
- [ ] `ship.json`, `contracts/`, `CLAUDE.md`, `.gitignore`, `.claude/settings.json` and `.github/` are committed and pushed to dev.
- [ ] GitHub's Actions tab shows a green Ship check on that push.
- [ ] `CLAUDE.md` is filled, under 150 lines, and holds only this project's facts; its first lines say Ship's rules come from the plugin.
- [ ] The stack list was read back to you and matches what you plan to use.
- [ ] The tracker is linked: the link step said "linked the tracker", or a rerun of setup says "tracker:" with a link.
- [ ] The Facts hold a Kit line naming the plugin's version.
- [ ] Setup named no MISSING tool. A tool "needed once backend/ exists" is fine for now; you install it with the first piece.

**Claude**

- [ ] ship-spec is installed and made for this kit: chat checks it against the Kit line before each job.
- [ ] The project has its own Claude Project, with the instructions block from chat pasted in.
- [ ] The Code tab shows `/mg-ship-kit:next` in its command list, from your account's plugin, not a copy installed with `/plugin` (step 1, item 6).
- [ ] If you'll build in cloud sessions: one on the repo's dev branch also shows `/mg-ship-kit:next`.
- [ ] The Notion connector is on, and the Code tab can open the project page.

## 7. Build a piece

**Collect requests (chat)**

- After a client meeting, add a row to Meetings with the notes in the body: typed, pasted, or the text of a recording. Then say "file the meeting". Chat lists every request, words copied exactly; you say yes; each becomes a Backlog row.
- Your own idea or a competitor's screen: "add an idea", with the screenshot. A user's review, ticket or message: paste it; it's filed as the user's words, never reworded.
- Nothing is invented. A request that isn't in the Backlog gets added first.

**Think it through first (chat, optional)**

Three roles help before a spec. Each is a way of talking, not a step: none of them writes a contract or a tracker row.
- **"Summon PO"**: names the problem behind a request, pushes where it's weak, and offers two or three ways to slice it, with a pick. It ends with the slice and its Backlog rows; say "spec it" and chat drafts the contract.
- **"Summon Client"**: plays the project's own client, from the Facts and that client's meeting notes and requests, in the first person: pain and objections, never solutions. Its words are never evidence that anyone will pay, and anything worth keeping is filed as your own idea, not the client's.
- **"Summon Architect"**: the shape of the system: a new project, how to cut a chain, the data model. It works in chat and in the Code tab, where it also reads the repo. It never edits code or the stack list. It is not the CTO check.
- **Market research**: when PO judges a request new to the team, it offers market research in one line; PO waits for it before slicing. The findings go in the request's Backlog row, dated. Older than six months, they're flagged and a fresh run is offered. In the Code tab it runs in the background.

**Spec (chat)**

- Say "spec a piece". Chat shows the New requests; you pick one or more. It drafts the contract on one screen: the words it comes from, what users see, what's out, how to check it ("When I …, then I see …"), and the size as counts of screens, endpoints and tables. Before it drafts, it reads the build map of the piece's repo, so the draft names the table or route that already exists instead of guessing; it names what it relies on, so a wrong one shows. A stale map (dev changed since) is still read, with a warning. Before a chain head, it asks you to have Claude Code confirm the two or three map claims the chain leans on: the map's age shows, a wrong line doesn't.
- Read it. Approve in one line, or say what to change. On a project with several repos, chat says which repo the piece lives in, with its reason, and you can name another; the row's Repo column carries it, and only that repo's Claude Code picks it up. On approval the piece gets a Tracker row as Ready, and its requests become Specced and link to it.
- A piece that changes something users already have says so: `Changed: <the new line> (was: <the old line>)`, or `Removed: <the old line>`. A line with no mark is new. Chat copies the old line from the build map's "What the system does" part, and says above the draft what the piece changes or removes. New to reading contracts? [How to review a contract](review-a-contract.md) fits on one page.
- Each draft says what the piece depends on: the pieces it needs on dev before it can build, or none. A piece depends on another when it uses or changes a table, endpoint or screen the other adds or changes, and the other isn't Done yet. Two pieces that add or change tables always do, because their database migrations must run in order. A piece with no dependencies can build alongside the others. When chat isn't sure, it names the dependency: a missed one costs a stop later, a named one only waits.
- If one client test can't cover it, split it into pieces, or spec it as a chain (below) to have Claude Code build the parts in one run.

**Pick up and build (Code tab)**

- Run `/mg-ship-kit:next`. It takes the lowest-Order Ready piece of this repo whose dependencies are all On dev or Done, saves the contract to `contracts/`, marks the row Building and writes a read-only copy into the row. Only Claude Code writes that copy; a hand edit stops it. Then it builds the piece and runs the CTO check (below) in the same run, with no stop between. When the tests, the check and the security review pass and nothing needs your word, it pushes to dev without asking.
- To build two pieces at once, open a second session with its own copy of the repo, a new cloud session or a desktop session in its own worktree, and run `/mg-ship-kit:next` there. One piece builds per session; two sessions in one folder can't both build, since the second `/mg-ship-kit:next` sees the first piece and refuses. You may start them at the same time: if both reach for the same row, one claims it and the other backs off and picks another. If both still build it, the CTO check of the one that lost stops before its push and asks you which to keep. Each extra session means one more check, review and client test for you; parallel pays only when you wait on Claude more than Claude waits on you.
- Claude builds what the contract lists and nothing more. You read the one screen, not the plan.
- A change the client asks for mid-build is a contract change: you approve it in one line. Claude never edits a contract on its own.

**Check (Code tab)**

- `/mg-ship-kit:next` runs the check by itself once the piece is built. Run `/mg-ship-kit:cto-check` yourself only to rerun it or to finish a piece. It checks Size (what got built against the list), Stack (a package or import outside the list), Leftovers (unused code on the lines the piece added, found by vulture and knip) and Checks, which needs a test, or a note on why it's checked by hand, for every "How to check it" line. A bug fix must also carry its lesson (step 9), and a quick fix must stay inside the lane's limits (below). A failed check stops the piece. Checks knows the test is there, not that it proves the line, so the client's test on dev still decides.
- The way out. An extra the client asked for: you approve a contract change in one line. An extra nobody asked for: Claude deletes it. A new package: you approve it in one line, or Claude removes it. Leftovers: Claude deletes them. Then the check runs again.
- On a pass, the same command runs the security review. The script, not Claude, decides whether the piece touches risky ground: routes, the database, login and permissions, uploads, config and env, or a new package. A piece that doesn't gets a skip note. One that does is read by a reviewer agent that sees the diff, the contract and the repo, but never Claude's plan or chat; then a checker agent tries to prove each finding with a test. Only a proven finding counts.
- A proven critical or major finding stops the piece. The way out: Claude fixes it until its test passes (the test stays in the repo), or you waive it in one line with your reason. Claude never waives one. The result lands in `contracts/reviews/` and on the tracker row's Security column, for example "2 found, 1 fixed, 1 waived".
- The review costs tokens: two agents per risky piece. `spend` in `ship.json` picks the models: `lean`, `standard` (the default) or `deep`. Use deep for a bank or telecom project, lean for a side project. `review_all: true` reviews every piece; `review_paths` adds a path the script missed.
- On a pass, Claude may propose a line or two for `CLAUDE.md` from what the piece taught. Approve in one line or decline.

**To dev (Code tab)**

- Every push, to any branch, is first scanned for secrets: gitleaks reads each commit not yet on GitHub, so a key added and later deleted is still found. A finding stops the push before the key leaves your machine. The way out: Claude takes the key out of the code and out of those commits, and you replace it if it was ever pushed anywhere. A false alarm (a test value, an example key) is cleared only by you, in one line; Claude writes it into `.gitleaksignore` with your words. A `gitleaks:allow` comment in the code clears nothing. GitHub scans every branch again, so a push from your own terminal is caught too, though by then the key is on GitHub.
- If another session pushed a piece to dev while this one was building, `/mg-ship-kit:cto-check` first brings this piece up to date with dev (it rebases it). It stops and asks you when the two pieces changed the same file, or their changes clash: they weren't independent after all. You decide: fold the two together here, or drop this piece and re-spec it to depend on the other. Two pieces that each added a database migration fail the check until one points at the other.
- When everything passes, Claude pushes to dev without asking. The gate runs the check again, refuses uncommitted changes, and refuses a piece whose review is missing, covers older code, or has a proven critical or major finding still open; GitHub runs the same check once more before anything deploys. The row moves to On dev.
- Ask the client to test on the Dev URL against the "How to check it" lines.
- Claude names the lines no test covers, and the lines the piece changed or removed: have the client try those first.
- Start the next piece now with `/mg-ship-kit:next`. Pieces on dev don't block the next one.

**The verdict (Code tab)**

- Accepted: `/mg-ship-kit:done`. The row becomes Done, and the build map is rebuilt from dev: the counts by the script, the decisions and gaps lines by Claude (ten at most), then its copy on the page.
- Accepting also adds the piece's "What users see" and "How to check it" lines to the record of what the system does, `contracts/map/behaviour.md`: new lines are added, changed lines replace the old, removed lines go. The build map carries the record, so chat reads it before the next spec. Never edit it by hand.
- Rejected: `/mg-ship-kit:drop`. The code is deleted and the row becomes Dropped. Git keeps it. While another open piece depends on it, the drop is refused and names that piece: drop it first, or change it in chat.
- Nearly right: leave it on dev, file the change as a new request, spec and build the fix; the client then tests both.

**A quick fix: one word, one label (Code tab)**

- For a change you decide on yourself: a word, a label, a colour, spacing. Say it in the Code tab in your own words, or type `/mg-ship-kit:quick change "Sign in" to "Log in" on /login`. There is no spec in chat.
- Claude writes a tiny contract from your words (Size 0, your name and the date as the approval), adds a `Quick: …` row to the tracker, makes the change and runs the CTO check. When it passes, it pushes to dev without asking.
- The script holds it to the lane, and the push gate and GitHub check it again: at most 10 lines added and 10 removed, in at most 3 files that already exist; no new, deleted or binary file; no dependency, deploy, CI workflow, env, SQL or migration file. Nothing in `ship.json` raises the limits. Over them, Claude trims the change to your line, or says it's too big for the quick lane and you spec it in chat.
- The security review still runs when the script flags a file, a login page for example.
- It won't start while a piece is building or a chain is open in the same session, and gives your line back. Run it in another session (see "Pick up and build"), or once that piece is on dev.
- Not for bugs. A bug the client reported is a piece with `Fixes:`, so its lesson isn't skipped (step 9). A wrong price is a bug even when it's one word.
- You give the verdict, not the client: check it on the Dev URL, then `/mg-ship-kit:done`, or `/mg-ship-kit:drop` if it's wrong. Until then it blocks release like any piece on dev.
- Claude starts it only on your own words, never on its own idea. A typo it notices, it tells you about and waits.

**A chain: one big feature built in one run**

Some features are one thing to the client and five pieces to build: a list page, a detail page, two endpoints and a table. Piece by piece, that is five specs, five pushes and five rounds of waiting. A chain does it in one run and keeps a reader where it matters.

- **Spec (chat).** Say "spec a chain". The contract is the head: the whole feature's "What users see", the client's test of the whole feature, and a Size that names everything it adds, every item with its full path or name. You approve it in one line, as always. It lands in the tracker as Ready, marked as a chain head.
- **Reuse (chat).** Before the draft, chat offers market research (unless the requests already hold fresh findings), then searches for libraries that already do the feature's parts, starting from the Facts' Reuse line. The head carries a Reuse block: one line per part, adopt a named package with its licence, or build and why. Approving the head approves those packages, so the build won't stop for them. A licence that isn't permissive (LGPL, GPL, AGPL, none) needs your words on its line, "ok: and why", or Claude Code refuses the head: an AGPL library in a client's web app can oblige you to publish its source.
- **Split (Code tab).** Run `/mg-ship-kit:chain`. Claude picks the head up and splits it into sub-pieces: two to six contracts of its own, foundations first, each naming only what the head names, every head item in exactly one sub-piece, each count equal to its names. The kit refuses any other split, and refuses a head that doesn't name what it counts. Each sub-piece gets a tracker row under the head (the Head column). Then Claude stops and shows you the split on one screen.
- **Go.** Read the sub-pieces, here or in the tracker. Say "go". That is the one stop: after it Claude builds the sub-pieces in order, each through the same check and push as a piece. Before each next sub-piece the kit itself asks GitHub whether the check is green on dev (through `gh`, so `gh auth login` once); not green, or no answer, and the chain halts, however it was resumed.
- **Halts.** The chain stops itself for three reasons only: a check fails for something that needs your word (an extra, a new package); GitHub's check goes red, or can't be asked; a sub-contract leaves a question open (two ways to build it, or something it needs that it doesn't name — Claude never edits a contract to answer its own question). You answer or walk the way out with `/mg-ship-kit:cto-check`, then `/mg-ship-kit:chain` continues from where it stopped. What was built stays where it is.
- **The verdict.** When the last sub-piece lands, the head moves to On dev. The client tests the whole feature against the head's "How to check it" lines and gives one verdict: `/mg-ship-kit:done` on the head closes every sub-piece, and is refused while any sub-piece is still building or being removed. A wrong part is a new piece; the head stays on dev. Release waits for the whole chain, like for any piece on dev.
- **The cost.** The sub-pieces trace to the head, not to the client, and a wrong turn in sub-piece 1 is built into 2 to 5 before anyone looks. The split stop is where you catch it: read the sub-pieces, not the plan.
- **Dropping part of a chain.** A chain nothing was built for drops whole. Once a sub-piece is built, the chain drops sub-piece by sub-piece, the last first; the head follows when the last one lands. Drop one sub-piece and keep the rest, and the head stays put: its contract promises items that won't be built. Either approve a head change in one line that takes them out, or drop the rest.
- A chain builds in one repo; its sub-pieces inherit the head's.

| Command | Where | What it does |
| --- | --- | --- |
| "start a project", "file the meeting", "add an idea", "spec a piece", "spec a chain", "add a repo", "set the direction", "give me the project instructions" | chat | the ship-spec skill |
| "status" | chat | what's building, what's on dev waiting for the client, what's Ready next and what it waits for, and how many requests are new |
| "Summon PO", "Summon Client", "Summon Architect", market research | chat; Architect and market research also in the Code tab | think a request through before a spec; none writes a contract or a tracker row |
| `/mg-ship-kit:setup` | Code tab | once per repo, on dev; again when the track changes, or when the plugin can't open its refresh PR |
| `/mg-ship-kit:next [piece]` | Code tab | pick up the next Ready piece whose dependencies are on dev (or the one named), build it, check it and push it; in a second session, a second piece alongside |
| `/mg-ship-kit:cto-check` | Code tab | run the check and the security review, walk the way out, push to dev |
| `/mg-ship-kit:quick <change>` | Code tab | a one-line change in your words, with no spec; you check it on dev |
| `/mg-ship-kit:chain [go\|green]` | Code tab | split a chain head, stop for your go, build the sub-pieces in one run; `green` continues after a halt once you've seen the Actions tab green |
| `/mg-ship-kit:done [piece]` | Code tab | the client accepted it; rebuilds the build map |
| `/mg-ship-kit:drop [piece]` | Code tab | the client rejected it: delete the code |

## 8. Release to main

- Release is open when no piece is On dev without a verdict and nothing half-built is on dev. A chain counts as one piece: its head. A piece building in another session isn't on dev, so it doesn't ship and doesn't hold the release back. `/mg-ship-kit:done` tells you when release opens, and names what is still building elsewhere.
- Push dev to main. The gate blocks a release while a piece is building or on dev, and ships only what is already on dev.
- Tick these by hand before every release, until the kit covers them. Nothing ships while one fails; fix it first.
  - [ ] Dev and live use separate databases.
  - [ ] A backup runs before every migration.
  - [ ] Automatic daily backups are kept off the server, and the latest is under a day old.
  - [ ] A restore was tested at least once.
  - [ ] Rollback is one command and was rehearsed.
  - [ ] No secret is in the repo. The scan covers every commit since setup; check by hand that setup's history list was dealt with.
  - [ ] An alert fires when live goes down.
- The release note opens with the Floor count, how many of those seven pass (for example "Floor: 7/7"), then the waivers line `/mg-ship-kit:done` prints when release opens: "Waived: 0", or each waived finding.
- Who touches a server. Your own server: you and Claude. A client's cloud server: only after practice runs on your own, in plan mode, every command approved. A bank, telecom or government server: a real devops sets it up and holds access; you build and support. Code reaches live only through the pipeline, never by hand over SSH. Claude never works on a live server in auto mode.

## 9. Support

- Keep the weekly client meeting. Its notes go into Meetings; "file the meeting" turns them into Backlog rows; step 7 takes it from there.
- Bugs and requests sit in the same Backlog, in the client's words. One list.
- A bug becomes a piece marked `Fixes:`: chat adds the line when the request says something broke, and you can correct it at approval. A bug fix doesn't pass the check until Claude records what stops it next time: a test that fails on the bug, a line for the project's CLAUDE.md (only with your yes), or, when the kit itself should have caught it, an issue on ship-kit labelled `lesson`. There's no list of rules to remember: each lesson is something that runs, or a fact Claude reads. Triage the `lesson` issues on ship-kit now and then; the good ones become kit checks.

## 10. Work as a team

Several people can share one project. Everyone files meetings, adds ideas and drafts contracts in chat, and everyone builds in their own Claude Code sessions. Pieces that don't depend on each other build at once, as in step 7. Where this guide says "you approve", read "someone on the Approvers line" (item 6) once a project has one.

1. **Each person** does step 1 on their own account and machine.
2. **Notion:** add them to the project's teamspace (step 2). Never a client.
3. **GitHub:** give them write access to the project's repo (or each repo), so they can push to `dev`. Only push `dev` to `main` (step 8) when you have agreed who releases.
4. **Code:** each person runs `/mg-ship-kit:setup` once in each repo, on their own machine (step 5). It writes their own settings; the repo's files are already there. If git shows a changed file after it, commit it to dev as step 5 says.
5. **Who builds what.** When someone picks a piece up, their name goes on the tracker's **Builder** column. Claude takes it from git's `user.name`; a cloud session, where git's name is `Claude`, asks once. Ask "what's building?" in chat to see who has what. A clash between two pieces (step 7) stops in the session that pushes second; it names the other piece, and the tracker says whose it is.
6. **Who approves.** By default anyone in the teamspace may approve a contract. To limit that, say "set the approvers" in chat: the Facts get a line like `Approvers: Sam, Nigora`. From then on, a contract approved by someone else isn't picked up, and only those people may ask for a quick fix, waive a security finding, clear a secret alarm, adopt code on dev, add a package to the stack list or change the project's Direction. Claude Code copies the line into each repo at its next command. Only a person on the line can change it.
7. **Kit updates** reach everyone as step 1 item 8 says: after the refresh PR is merged, each person pulls `dev` and runs `/reload-plugins`.

What it doesn't do: Claude can't see who is typing. The names are what people say in chat and in Code, so the Approvers line stops mistakes, not someone who types another person's name. Building in parallel was built for one person running several sessions. Nobody has run it with a team yet, so the first project to try it will find gaps: file them as `lesson` issues on ship-kit.

## 11. Not in the kit yet

Listed so nobody expects it:

- A problem button inside the product that files tickets.
- The server and data checks in the pipeline. Step 8 is by hand.
- The release-time library scan (known holes in the packages you already use). The security review looks at what each piece adds.
- The sales check at the contract (three people who would pay, what they'd pay, who opens the door) and research on buyers. The reuse search and market research are in (step 4, step 7 and chains).
- The Claude Design step: a design link in the contract.
- A setup check command. Step 6 is by hand.
- The cloudflare track's free TypeScript stack, for apps that need no data work. Until it lands, the track needs a card. The track's deploy files come from one project that ran on it, but its release from main to production hasn't run on any project yet.
- A whole piece built in a cloud session. The plugin loads there (step 1, item 9), but nobody has built a piece in one from start to finish yet.

The old Scout roles (PM, CTO, Client, Skeptic) are retired: PO, Client and Architect come with the plugin (step 7). If they're still uploaded on your account, remove them under Customize → Skills, or the old Client may answer "Summon Client".

## Where things live

- This guide: `guide/` in the kit repo. English in [README.md](README.md), Russian in [README.ru.md](README.ru.md). It changes on a branch with the kit, and its header names the kit versions it describes.
- The kit: [mgac-consulting/ship-kit](https://github.com/mgac-consulting/ship-kit). Install and reference: the [kit README](https://github.com/mgac-consulting/ship-kit/blob/main/README.md). The kit repo is private: ask its owner to add you to the mgac-consulting organization (Read is enough).
- Each project: its own Notion teamspace, its own GitHub repo (or several, each set up on its own) and its own Claude Project. Its facts: the `CLAUDE.md` in that repo and the Facts on its page. Ship's rules: the mg-ship-kit plugin, for chat and Claude Code alike, never copied into a project.
- The old Scout guide was retired on 19 Oct 2026 and is archived in Notion, for history only.
