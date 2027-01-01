# ChatSweep: 0 → 1 Project

## About This Project

This is a solo product management project I'm working on to learn and actually experience what the 0-to-1 PM process looks like. It started from a simple problem I kept running into myself: when using ChatGPT regularly, conversations pile up fast, and there's no easy way to select multiple chats and handle them in bulk (like deleting old ones, moving them into an existing Project, or grouping them into a new Project).

I'm treating this as a hands-on learning exercise—from talking to users and checking what other AI apps do, all the way to writing a PRD, building a prototype, testing it, and looking at how you'd measure it after launch.

- [Project Overview](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Readme.md)
- [Progress Tracker](https://github.com/users/ShreyanshiJaiswal/projects/5)

> *Note: This is an independent learning project and is not affiliated with OpenAI. Any analytics or event datasets created later in the project will be simulated/synthetic data.*

---

## Table of Contents

- [Phase 1: Problem Discovery and User Research](#phase-1-problem-discovery-and-user-research)
- [Phase 2: Product Analysis and Competitor Benchmarking](#phase-2-product-analysis-and-competitor-benchmarking)
- [Phase 3: Product Definition and PRD](#phase-3-product-definition-and-prd)
- [Phase 4: User Flows and Information Architecture](#phase-4-user-flows-and-information-architecture)
- [Phase 5: UI/UX Design and Prototyping](#phase-5-uiux-design-and-prototyping)
- [Phase 6: Usability Testing](#phase-6-usability-testing)
- [Phase 7: Comparative Analysis](#phase-7-comparative-analysis)
- [Phase 8: Product Analytics and Event Tracking](#phase-8-product-analytics-and-event-tracking)
- [Phase 9: Final Product Case Study and Portfolio Presentation](#phase-9-final-product-case-study-and-portfolio-presentation)

---

## Phase 1: Problem Discovery and User Research

**Goal:** Understand how people actually manage their ChatGPT conversations right now, what gets frustrating, and whether this bulk-action problem is genuinely worth solving.

### 1.1 Research Objectives

Before jumping into any solution, I want to make sure the annoyance I felt isn't just a "me" problem. The main goals of this research are to:

- **Understand current habits:** See how people actually manage, find, organize, and clean up their ChatGPT conversation history right now.
- **Identify real pain points:** Find out what frustrates them the most—whether it's deleting old chats one by one, finding past threads, organizing things into Projects, or something else I haven't thought of yet.
- **Check cleanup behavior & workarounds:** Learn how often users clean up their sidebar (if at all) and what workarounds they currently use (like ignoring clutter, deleting everything at once, or using browser extensions).
- **Validate the actual need:** Figure out whether multi-select and bulk actions (bulk delete, move to existing Project, create a new Project) are genuinely worth solving—and stay open to adjusting the scope if research points to a bigger problem.

### 1.2 Target Users

I'm focusing on people who use ChatGPT regularly enough to have built up a noticeable chat history, since newer or very rare users usually don't run into sidebar clutter yet. I'll look at both **who they are** and **how they manage their chats**:

- **Students:** Use ChatGPT for assignments, exam prep, coding doubts, and quick questions—often ending up with a mix of one-off chats and important study threads.
- **Working professionals:** Use it for daily work tasks, writing, brainstorming, and research—usually juggling multiple topics where keeping useful threads separate actually matters.
- **Frequent / everyday users:** Use ChatGPT for almost everything and have accumulated a large number of conversations, making them the most likely to hit clutter issues or use features like Projects.

Within these groups, I also want to notice the difference between **three organization behaviors**:
- *Keepers / Ignorers* — People who rarely delete or organize old chats and just leave them piling up.
- *Cleaners / Organizers* — People who actively try to keep their sidebar tidy, delete unused threads, or group related chats into Projects.
- *Temporary-chat users (Preventers)* — People who use the Temporary Chat option for quick, one-off questions so their main sidebar doesn't get cluttered in the first place.

*Out of scope for research:* First-time or very occasional ChatGPT users with only a handful of conversations, since they haven't had enough history build up to experience conversation-management friction.

### 1.3 Research Questions, Survey & Data Strategy

#### Why 3 Data Sources (and Why These Sample Sizes Are Enough for a Solo Project)
Since I am doing this as a solo learning project without a research budget or company panel, no single small source can prove everything on its own. Combining **three complementary sources** solves that:
1. **Google Form Survey (`n = 27`)** — *Structured behavioral snapshot.* Captures everyday users (including people who *don't* care about clutter) so I avoid confirmation bias. **27 responses** is enough for directional segmentation in a solo project.
2. **Reddit Discussions (`n = 139`)** — *Unprompted real-world complaints & workarounds.* Unlike a survey where people might just click an option, Reddit users took the time to post or comment on their own across `r/ChatGPT`, `r/OpenAI`, and `r/ChatGPTPro`.
3. **OpenAI Developer Community (`n = 9` threads)** — *Direct product feature requests.* Confirms the exact bulk-action gaps directly on OpenAI's official forum, including threads where **OpenAI_Support** acknowledged the feature does not currently exist natively.

*(Qualitative 1-on-1 interviews were skipped for this solo phase to keep the timeline lean and rely on real behavioral data and public community evidence.)*

#### Structured Survey
To keep completion high, I kept the survey short (under 2 minutes) and 100% click-only, avoiding leading questions like *"Would you use a bulk-delete feature?"*. It covers:
- **Context:** Role, ChatGPT usage frequency, and rough number of conversations in the sidebar.
- **Current habits & workarounds:** How they handle old chats, Temporary Chat usage, and cleanup frequency.
- **Actual friction:** Biggest annoyance, overall frustration (1–5 scale), and whether they've noticed other AI tools handling this better.

- **Survey Form:** [Fill out / View the Google Form](https://forms.gle/uDsv9J9NTsULqaS29)
- **Survey Responses Dataset (`n = 27`):** [ChatSweep PM project (Responses) - Form Responses 1.csv](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/ChatSweep%20PM%20project%20(Responses)%20-%20Form%20Responses%201.csv)

---

### 1.4 Secondary Research

To validate whether bulk-management friction shows up unprompted outside my personal network, I analyzed public discussions from **Reddit** and the **OpenAI Developer Community**.

#### A. Reddit Data Collection & Cleaning Funnel (`671 → 139`)
- **Tool used:** Apify **Reddit Scraper Search Fast**, searching across `r/ChatGPT`, `r/OpenAI`, and `r/ChatGPTPro` for terms around bulk delete, archive, multi-select, folders, and Projects.
- **Final locked-in dataset:** [ChatSweep_Reddit_Cleaned_Final_139.csv](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/ChatSweep_Reddit_Cleaned_Final_139.csv) — **139 unique records** (**66 posts**, **73 comments**; `r/ChatGPT`: 110, `r/OpenAI`: 17, `r/ChatGPTPro`: 12).

| Cleaning Step | Records Remaining | What Was Removed & Why |
| :--- | :---: | :--- |
| 1. Raw Apify scrape | **671** | Initial pull across `r/ChatGPT`, `r/OpenAI`, and `r/ChatGPTPro` |
| 2. Keyword & relevance filter | **223** | Removed spam, deleted/empty rows, and off-topic posts unrelated to chat management |
| 3. Manual pruning | **210** | Removed 13 false positives (unrelated features, general AI chatter) |
| 4. Exact deduplication | **199** | Removed 11 exact duplicate IDs / repeated rows |
| 5. Strict core filter | **150** | Removed 49 tangential rows (e.g., Library image/file storage, unrelated UI complaints) |
| 6. Ultra-clean final pass | **139** | Removed 3 near-duplicate cross-posts, 5 bare promo plugs, and 3 low-signal 1-line replies |

#### B. What Columns We Kept (138 Raw → 20 Final) and Why
The raw Apify export had **138 columns**—most of it technical clutter like image preview widths, gallery metadata, HTML code, and Reddit awardings. I dropped those and kept only **20 columns** that actually help answer product questions:

- **Identity & Source (4 columns):**
  - `id` — Unique Reddit ID (used to remove duplicates).
  - `kind` — Whether the record is a `post` or a `comment`.
  - `subreddit` — Which community it came from (`r/ChatGPT`, `r/OpenAI`, `r/ChatGPTPro`).
  - `best_url` — Direct link back to the original discussion for spot-checking.
- **Timing & Signal (3 columns):**
  - `created_utc` — When it was posted (helps confirm this is an ongoing problem).
  - `score` & `num_comments` — Upvotes and reply count (helps gauge how strongly others agreed).
- **Content & Context (4 columns):**
  - `title` & `body` — The actual text of the complaint, question, or workaround.
  - `query` — Which search keyword pulled it in (for auditability).
  - `sentiment_label` — Auto-tagged tone (`positive`, `neutral`, `mixed`, `negative`, `uncertain`) from the scraper; used to sanity-check borderline rows.
- **Theme Tagging (1 summary + 8 boolean flags):**
  - `matched_themes` — A readable list of every theme mentioned in that row.
  - **8 Boolean (`True`/`False`) Theme Columns:** `theme_folders_projects_org`, `theme_all_or_nothing_archive_safety`, `theme_bulk_multiselect_delete`, `theme_extensions_workarounds`, `theme_memory_clutter_perf`, `theme_library_files_search`, `theme_cross_platform`, `theme_temp_chat_privacy`.

**Why Boolean (`True`/`False`) theme flags?**
A single Reddit post rarely talks about just one problem—for example, a user might complain about having no bulk delete *and* link a Chrome extension workaround *and* mention losing chats in Projects. Putting only one category label per row would hide those secondary issues, while duplicating the row would inflate the sample size. Using `True`/`False` flags lets each record stay **one row** while allowing accurate counts and percentages for every theme (`n = 139`, overlapping):

- **Folders / Projects / Organization:** 84 (**60.4%**) — 42 posts, 42 comments
- **All-or-Nothing / Archive / Safety:** 63 (**45.3%**) — 35 posts, 28 comments
- **Bulk / Multi-Select Delete Friction:** 59 (**42.4%**) — 30 posts, 29 comments
- **Extensions & 3rd-Party Workarounds:** 42 (**30.2%**) — 23 posts, 19 comments
- **Memory / Clutter / Performance:** 30 (**21.6%**) — 21 posts, 9 comments
- **Cross-Platform (Mobile / App):** 22 (**15.8%**) — 13 posts, 9 comments
- **Library / Files / Search:** 21 (**15.1%**) — 14 posts, 7 comments
- **Temporary Chat / Privacy:** 6 (**4.3%**) — 3 posts, 3 comments

#### C. OpenAI Developer Community Threads (`n = 9`)
Nine verified feature-request threads from `community.openai.com` directly confirm the same gaps—including two threads where **OpenAI_Support** explicitly acknowledged there is no native selective bulk-management workflow:

| Thread Title | Date | Core Ask / Key Signal |
| :--- | :--- | :--- |
| [Bulk Select / Delete ChatGPT Conversations](https://community.openai.com/t/bulk-select-delete-chatgpt-conversations/1401949) | Sep 2026 | Multi-select checkboxes, bulk delete/archive, *Select all search results*, date-range filter |
| [Bulk Conversation Deletion and AI-Assisted Chat History Management](https://community.openai.com/t/bulk-conversation-deletion-and-ai-assisted-chat-history-management/1426654) | Dec 2026 | Selective bulk delete + AI-assisted cleanup with user approval |
| [Feature Request: Select and Bulk Delete Multiple ChatGPT Conversations](https://community.openai.com/t/feature-request-select-and-bulk-delete-multiple-chatgpt-conversations/1405706) | Oct 2026 | Delete selected while keeping others, confirmation count, mobile + desktop parity |
| [Select multiple chats - should be possible on the side panel](https://community.openai.com/t/select-multiple-chats-should-be-possible-on-the-side-panel/752935) | May 2024 | Multi-year thread (~3,791 views, 14 replies): CTRL/SHIFT or checkbox multi-select |
| [Enable Multi-Select for Deleting or Archiving Chats in Sidebar](https://community.openai.com/t/enable-multi-select-for-deleting-or-archiving-chats-in-sidebar/1295825) | Jun 2025 | Checkbox selection mode; **OpenAI_Support** (Mar 2026) confirmed no native bulk select |
| [Bulk Select Conversations for Delete & Archive](https://community.openai.com/t/bulk-select-conversations-for-delete-archive/1397810) | Sep 2026 | Manual checkboxes, date filters (`Last 7 days`, `Older than 1 year`), search + select |
| [Bulk search, archive, delete and unarchive for ChatGPT Projects and history](https://community.openai.com/t/bulk-search-archive-delete-and-unarchive-for-chatgpt-projects-and-history/1380233) | May 2026 | Bulk actions across history & Projects; **OpenAI_Support** (May 2026) shared internally |
| [Feature Request: Folders for Organizing ChatGPT Conversations](https://community.openai.com/t/feature-request-folders-for-organizing-chatgpt-conversations/1404317) | Oct 2026 | Drag-and-drop folders, nested subfolders, hesitation paying $10/mo for 3rd-party tools |
| [Nested Projects and Folder Organization in ChatGPT](https://community.openai.com/t/nested-projects-and-folder-organization-in-chatgpt/1385708) | Jul 2026 | Nested subfolders, pinning, tags, collapsible folders; staff acknowledged & forwarded |

---

### 1.5 Key Findings & Analysis

Combining all three sources—Survey (`n = 27`), Reddit (`n = 139`), and OpenAI Developer Community (`n = 9`)—reveals four clear patterns:

1. **The pain is real, but concentrated among active cleaners—not passive users:**
   - Overall survey frustration looks moderate (**mean 2.44/5**, **median 2.0/5**) because **33.3% (9/27)** ignore old chats and average only **1.33/5**.
   - By contrast, users who actually try to delete old chats one by one (**33.3%, 9/27**) average **3.44/5** frustration (**2.6× higher**), and *"deleting old chats one by one takes too long"* is the **#1 complaint (40.7%, 11/27)**.
   - Even with passive users included, **48.1% (13/27)** rated frustration **3 or higher**, validating that this is a meaningful segmented opportunity worth solving.
2. **Organization & bulk deletion are two halves of the same problem:**
   - On Reddit, **Folders / Projects / Organization (60.4%)** leads **Bulk / Multi-Select Delete (42.4%)**, while in the survey **29.6% (8/27)** struggle to find old chats and **11.1% (3/27)** find moving chats into Projects tedious.
   - **Manual renaming as a workaround:** Heavy users also manually rename important chats in the sidebar so they are easier to spot and search later, since auto-generated titles often blend together over time.
   - Users don't just want bulk delete—they want **multi-select actions** (delete, archive, or move into a Project) in one pass.
3. **All-or-nothing options push users toward risky workarounds:**
   - **45.3%** of Reddit records highlight the missing middle ground between deleting one by one and wiping/archiving everything.
   - **30.2%** of Reddit records and **11.1% (3/27)** of survey respondents use third-party browser extensions or scripts—creating privacy concerns and *"Too many requests"* rate limits.
4. **Preventative features alone don't fix sidebar clutter:**
   - **70.4% (19/27)** of survey respondents either never used **Temporary Chat (59.3%)** or didn't know it existed **(11.1%)**, so clutter will continue building up unless native bulk cleanup exists.

---

### 1.6 User Personas & Existing Journey

Based on the survey segmentation (`n = 27`) and Reddit patterns (`n = 139`), three distinct user types emerged:

Persona | Who They Are | Current Behavior | Core Pain Point | Frustration (Survey) |
| :--- | :--- | :--- | :--- | :---: |
| **1. The Active Cleaner** *(Primary Target)* | Daily working professional or student with 50–150+ chats; wants a tidy workspace | Periodically deletes old one-off chats one by one; occasionally tries browser extensions | Tedious 3-click-per-chat deletion, fear of *"Delete all"*, and *"Too many requests"* rate limits | **3.44 / 5** |
| **2. The Project Organizer** *(Secondary Target)* | Power user juggling multiple clients, courses, or research topics | Groups key chats into Projects and **manually renames important chats** for quick access | Moving chats into Projects one at a time is slow; auto-generated titles blend together; Project chats still clutter Recents | **2.75 / 5** |
| **3. The Passive Ignorer** *(Out of Scope)* | Casual or busy user who never cleans up the sidebar | Leaves old chats untouched and relies on starting new threads | Low active irritation, though old chats occasionally get hard to find | **1.33 / 5** |

#### Existing Journey (Active Cleaner Trying to Tidy Up)
1. **Trigger:** Sidebar feels overloaded with old tests, quick questions, and finished work threads.
2. **Search for a shortcut:** Looks for checkboxes or a multi-select option—finds none natively.
3. **Confronts the "all-or-nothing" wall:** Sees only *Delete all chats* / *Archive all chats* in Settings—too risky because important chats would be lost.
4. **Manual grind:** Opens each chat's `•••` menu → clicks **Delete** → confirms—repeating dozens of times.
5. **Breakdown / Workaround:** Either gives up mid-way, risks privacy by installing a third-party Chrome extension, or hits ChatGPT's temporary rate limit (*"Too many requests"*).

---

### 1.7 Problem Statement & Opportunity

**Problem Statement:**
Daily ChatGPT users who want to keep their conversation history organized or clean face a stark all-or-nothing gap: they can delete or archive chats **one by one** (3 clicks each, slow, and prone to rate limits) or wipe **everything at once** (too risky when important threads live in the same list). As a result, active cleaners experience disproportionately high frustration (**3.44/5 vs. 1.33/5** for passive users), and power users turn to third-party browser extensions that introduce privacy and reliability risks.

**Product Opportunity (`ChatSweep`):**
Introduce a lightweight, native **multi-select & bulk-action mode** directly in the ChatGPT sidebar—allowing users to safely select multiple conversations (individually or via filter/search) and **delete, archive, or move them into an existing or new Project** in one pass, with clear confirmation counts and safe undo/guardrails.


## Phase 2: Product Analysis and Competitor Benchmarking

**Goal:** Look at how other major AI chatbot apps handle conversation history, organization, and bulk cleanup—so I can see what already works, what is still missing, and connect those findings back to my Phase 1 research before writing the PRD.

*Note: All feature details below reflect what was available when I checked each product in December 2026. Since AI apps update often, these can change over time.*

---

### 2.1 Identify Competitors

I picked five major AI chat apps that people use regularly for ongoing work, where conversation history piles up quickly:

- **ChatGPT:** The product this project is built around, used here as the starting point to see what users can and cannot do right now.
- **Claude:** The closest benchmark because it actually has native multi-select features for deleting and organizing chats into Projects.
- **Google Gemini:** Another widely used assistant that takes a different approach by handling bulk cleanup through Google's History/Activity page instead of sidebar checkboxes.
- **Perplexity:** Stores searches as sessions inside **Library / History**, where you can manually organize them into **Spaces / Projects**—and like Claude, it supports multi-select session management (including bulk archive).
- **Microsoft Copilot:** A mainstream assistant used across personal and work accounts, showing how another big platform manages chat history and cleanup.

*(I also kept track of third-party Chrome extensions for ChatGPT—like GPT Master and ConvoBay—since 30.2% of my Reddit dataset mentioned people installing extensions or scripts just to work around the lack of native bulk actions.)*

---

### 2.2 Study Existing History & Organization Features

Before looking at bulk actions, I checked how each app normally lets you store, find, rename, archive, and delete everyday conversations:

- **ChatGPT:** Lists past chats in a sidebar alongside flat **Projects** for grouping related threads. You can search, rename, archive, or delete chats one at a time, or use **Settings → Data controls** to wipe or archive everything at once.
- **Claude:** Shows recent chats in the sidebar and your full list under **Chats** (`claude.ai/recents`), with **Projects** for grouping related threads. You can rename or delete individual chats, and on **web** you can also select multiple chats at once to bulk delete them, move them into an existing Project, or create a new Project right from that move dialog.
- **Google Gemini:** Keeps recent chats in the left sidebar and supports deleting individual chats from the side panel. Any broader history control lives outside the sidebar on the **Gemini History** (formerly Gemini Apps Activity) page, where users can delete by time range or set auto-delete rules (3, 18, or 36 months, or off).
- **Perplexity:** Saves every search as a session inside **Library / History**, where you can manually organize sessions into **Spaces / Projects**. You can manage individual sessions via `•••`, or use multi-select to delete, archive, or add multiple sessions to an existing or new Project/Space.
- **Microsoft Copilot:** Shows conversation history in the left sidebar on web, desktop (Windows/macOS), and inside the mobile app menu. You can delete individual chats via `•••` (or right-click on desktop), and clearing everything at once requires going into account privacy/activity history (**Delete all activity history**).

---

### 2.3 Examine Multi-Select & Bulk Actions

Next, I looked specifically at whether each app lets you select multiple chats at once and take action on them together:

- **ChatGPT:** **No native multi-select** on web, desktop, or mobile. Users are stuck between doing everything one by one or wiping/archiving all chats at once.
- **Claude:** **Yes—strongest native implementation.**
  - On **web** (`claude.ai/recents` / Chats), users can select multiple chats to **bulk delete**, **move them into an existing Project**, or **create a new Project directly from that move dialog**.
  - On **Android**, users can touch and hold a chat to enter selection mode and **bulk delete** multiple chats.
  - On **iOS**, multi-select is **not available**—users can only delete or rename one chat at a time.
  - **Bulk archive** and **search-filter then select matching results** are still not supported natively.
- **Google Gemini:** **No sidebar multi-select.** You cannot tick hand-picked chats in the sidebar to delete or organize them together. The closest built-in bulk option is deleting by **date range** (last hour, last day, custom range, or all time) inside Gemini History.
- **Perplexity:** **Yes—matches Claude and adds bulk archive.**
  - On **web** (**Library / History**), users can multi-select sessions to **bulk delete**, **bulk archive**, **manually add them to an existing Project/Space**, or **create a new Project/Space** from the selected sessions.
- **Microsoft Copilot:** **No native bulk delete or bulk archive.** On Microsoft's own Q&A forum, users actively ask how to delete multiple chats without going one by one, and the confirmed options remain single-chat deletion or wiping all activity history.

---

### 2.4 Compare UX & Click Counts

To see how much effort the current experience takes before doing real timed testing later *(I'll measure actual user completion time with **Maze** in Phases 6 and 7)*, I walked through the steps for a simple everyday task: **deleting 5 old chats you no longer need**.

- **ChatGPT:** Hover over a chat → click `•••` → click **Delete** → click **Confirm**. Repeat 5 times (**15 clicks total**, plus extra scrolling/hovering). Heavy manual deletion can also trigger temporary *"Too many requests"* rate limits.
- **Claude (Web):** Open `Recents` → `⋮` → **Select** → tick 5 chats → click **Delete** → **Confirm** (**~10 clicks total**). More importantly, it scales well: deleting 50 chats just means ticking more boxes instead of repeating the menu and confirm popup 50 times.
- **Google Gemini:** Hover over a chat in the side panel → click **More (`⋮`)** → **Delete** → **Confirm**. Repeat 5 times (**15 clicks total**), unless you leave the sidebar to wipe an entire date range in Gemini History.
- **Perplexity:** Open **Library / History** → click **Select** → tick 5 sessions → click **Delete** → **Confirm** (**~9–10 clicks total**). Like Claude, it scales cleanly for large cleanups.
- **Microsoft Copilot:** Click `•••` (or right-click on desktop) → **Delete**, repeated 5 times (**10–15 clicks**), with no built-in way to tick a few chats at once.

*(Discoverability matters too: in ChatGPT, Gemini, and Copilot, users expect checkboxes or Shift+Click behavior like email apps—so hitting the wall of one-by-one menus is what pushes them to stop cleaning or install extensions.)*

---

### 2.5 Create Feature Comparison Matrix

A side-by-side look at only the capabilities that directly matter for **ChatSweep**:

| Feature | ChatGPT | Claude | Google Gemini | Perplexity | Microsoft Copilot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Multi-select checkboxes in sidebar / list** | No | Yes *(Web & Android; not on iOS)* | No | Yes *(Web Library / History)* | No |
| **Bulk delete selected chats** | No *(1-by-1 or Delete all)* | Yes | No *(1-by-1, or date-range in History)* | Yes | No *(1-by-1 or Delete all activity)* |
| **Bulk archive selected chats** | No *(1-by-1 or Archive all)* | No | No | Yes | No |
| **Move multiple chats into an existing Project / Space (manual)** | No *(1-by-1 only)* | Yes *(via `claude.ai/recents` → Select → Move to project)* | No | Yes | No |
| **Create a new Project / Space from selected chats** | No | Yes *(type a new name in the Move dialog)* | No | Yes | No |
| **Search or filter, then bulk select results** | No | No | No | No | No |
| **Manual grouping feature (Projects / Spaces / Notebooks)** | Yes *(flat Projects)* | Yes *(flat Projects)* | Yes *(Notebooks)* | Yes *(Spaces / Projects)* | Limited / account-dependent |
| **Delete all / full wipe option** | Yes *(Settings → Data controls)* | No *(use Select all instead)* | Yes *(via Gemini History)* | Yes *(Delete all sessions)* | Yes *(Delete all activity history)* |
| **Safety net (Undo / Trash after bulk delete)** | No | No *(confirmation prompt only)* | No *(auto-delete rules only)* | No | No |

---

### 2.6 Identify Usability Gaps

Putting all five apps side by side highlights five clear gaps:

1. **ChatGPT, Gemini, and Copilot still force an "all-or-nothing" choice:** While **Claude** and **Perplexity** both prove native multi-select works well for everyday cleanup and manually organizing chats into Projects/Spaces, ChatGPT still makes users choose between tedious one-by-one actions or wiping/archiving everything at once.
2. **Selective bulk archiving is still missing across almost every competitor:** Out of the five apps checked, **Perplexity** is the only one that lets you multi-select specific sessions and archive them. ChatGPT does offer **Archive all** (all-or-nothing in Settings), but still lacks selective bulk archive—while Claude, Gemini, and Copilot have no bulk archive option at all.
3. **No "search first, then act on matches" workflow:** None of the five native apps let you type a keyword (like `"resume"` or `"test"`) and select all matching chats in one pass to delete, archive, or manually move them together.
4. **Mobile parity gaps and risky workarounds:** Even where native multi-select exists (such as Claude on Web and Android), iOS users are still left out—and third-party browser extensions for ChatGPT only work on desktop browsers while asking for broad access to users' chats.
5. **No Undo / Trash safety net after bulk actions:** Permanent deletion without an Undo toast or Trash folder makes people nervous about wiping dozens of chats at once (and Google Gemini only offers auto-delete rules, not recovery after deletion).

---

### 2.7 Finalize Opportunity Assessment

Connecting Phase 1 research with Phase 2 benchmarking gives **ChatSweep** a clear, realistic direction:

- **The problem is validated:** In Phase 1, active cleaners in my survey averaged **3.44/5 frustration** (vs. **1.33/5** for passive users), 139 Reddit posts/comments and 9 OpenAI Developer Community threads asked for better bulk control, and direct competitors like **Claude** and **Perplexity** have already shipped native multi-select workflows.
- **What ChatSweep should solve:** Bring the proven multi-select workflow seen in **Claude** and **Perplexity** directly to **ChatGPT**—inside one simple **Select Mode** with built-in safety guardrails:
  1. **Bulk delete** selected chats (with a clear confirmation count and Undo/safety guardrail)
  2. **Bulk archive** selected chats *(matching Perplexity's advantage over Claude)*
  3. **Move multiple selected chats into an existing Project** *(manually, in one pass)*
  4. **Create a new Project directly from selected chats**

## Phase 3: Product Definition and PRD

**Goal:** Turn the research from Phase 1 and competitor findings from Phase 2 into a clear, realistic Product Requirements Document (PRD) and a focused MVP for **ChatSweep**.

---

### 3.1 Finalize the Problem Statement

Regular ChatGPT users accumulate dozens or hundreds of conversations quickly, yet the platform only offers two extremes for managing them: **handling chats one by one** or **wiping/archiving everything at once** from Settings.

- **Who it affects:** People who actively use ChatGPT for ongoing study, coding, writing, or work—and want to keep their sidebar clean and organized.
- **Why it matters:** In my Phase 1 research, active cleaners reported an average frustration score of **3.44/5** (compared to **1.33/5** for passive users). Across **139 Reddit posts/comments** and **9 OpenAI Developer Community threads**, users repeatedly asked for native bulk control—and **30.2%** of the Reddit dataset mentioned turning to third-party Chrome extensions or scripts to work around the gap.
- **Market context:** Direct competitors (**Claude** and **Perplexity**) already ship native multi-select workflows for bulk deletion and manually moving chats into Projects/Spaces (with Perplexity also offering selective bulk archive). ChatGPT remains behind on everyday sidebar hygiene.

**Problem Statement:**
> Active ChatGPT users have no native way to select multiple specific conversations and delete, archive, or manually organize them into Projects in one pass—forcing tedious one-by-one cleanup, all-or-nothing wipes, or reliance on risky third-party extensions.

---

### 3.2 Define Target Users

| Segment | Description | Core Need |
| :--- | :--- | :--- |
| **Primary: Active Cleaners & Power Users** | Frequent, heavy ChatGPT users who regularly declutter their sidebar and keep important threads easy to find (high frustration: **3.44/5** in survey). | Fast, safe multi-select to delete junk, archive old work, and clean up without repeating menus. |
| **Secondary: Project Organizers** | Users juggling ongoing topics who manually organize chats by renaming them or grouping them into Projects (**2.75/5** frustration in survey). | Selecting several related threads at once to move them into an existing Project or create a new Project directly from that selection. |
| **Secondary: Temporary-Chat / Low-Clutter Users** | Users who already rely on Temporary Chats to avoid cluttering their sidebar but still accumulate occasional regular threads worth cleaning up or saving. | Lightweight, zero-friction bulk cleanup whenever regular chats pile up. |

*(Passive Ignorers who rarely delete or organize history—**1.33/5** frustration in the survey—are out of scope, though the feature stays out of their way unless they enter Select Mode.)*

---

### 3.3 Define Product Goals

1. **Reduce repetitive effort:** Cut the clicks and hovering required to clean up or organize multiple conversations compared to the current one-by-one workflow.
2. **Prevent "all-or-nothing" anxiety:** Give users selective control (delete, archive, or move *only* the chats they pick) paired with clear confirmation prompts and safety guardrails.
3. **Match and exceed competitor parity:** Bring Claude- and Perplexity-style multi-select directly to ChatGPT, including selective **bulk archive** (which even Claude currently lacks).
4. **Stay lightweight and non-intrusive:** Keep the existing sidebar uncluttered—checkboxes and the bulk-action toolbar should only appear when a user explicitly enters **Select Mode**.

---

### 3.4 Define User Stories

**Core Multi-Select**
- *US-1:* As an active cleaner or power user, I want to enter a **Select Mode** in my chat list so that I can pick multiple conversations at once without opening each menu individually.
- *US-2:* As a user selecting chats, I want to clearly see how many conversations are selected and easily deselect individual items or clear the entire selection so that I don't accidentally act on the wrong chats.

**Bulk Delete**
- *US-3:* As an active cleaner, I want to delete multiple selected conversations in one action with a clear confirmation prompt showing the exact count so that I can remove clutter quickly and safely.

**Bulk Archive**
- *US-4:* As a user who doesn't want to lose past chats permanently, I want to archive multiple selected conversations together so that I can declutter my sidebar without deleting anything.

**Manual Project Organization**
- *US-5:* As a project organizer, I want to move multiple selected conversations into an **existing Project** in one pass so that I don't have to move them one by one.
- *US-6:* As a project organizer starting a new topic, I want to create a **new Project** directly from my selected conversations so that I can manually group related threads immediately without creating an empty Project first.

**Feedback & Error Handling**
- *US-7:* As a user performing a bulk action, I want clear success, Undo (where supported), and partial-failure feedback so that I know exactly which chats were updated and whether anything needs to be retried.

---

### 3.5 Define Functional Requirements

| ID | Requirement | Description |
| :--- | :--- | :--- |
| **FR-1** | **Enter / Exit Select Mode** | Users can toggle **Select Mode** from the chat sidebar header (or conversation menu) to display checkboxes next to conversations, and exit cleanly at any time via **Cancel** or `Esc`. |
| **FR-2** | **Multi-Select & Deselect** | Users can tick/untick individual conversations, use **Select all visible** / **Clear selection**, and see a live count of selected items (e.g., *"5 selected"*) in a contextual bulk-action toolbar. |
| **FR-3** | **Bulk Delete** | Users can delete all selected conversations in one action after confirming a modal that displays the exact count of chats to be removed. |
| **FR-4** | **Bulk Archive** | Users can archive all selected conversations in one action, moving them out of the main sidebar into **Archived Chats** without permanently deleting them. |
| **FR-5** | **Move to Existing Project** | Users can open a **Move to Project** picker from the bulk-action toolbar, choose an existing Project, and manually move all selected conversations into it in one pass. |
| **FR-6** | **Create New Project from Selection** | Inside the **Move to Project** dialog, users can type a new Project name to create it and immediately move all selected conversations into it. |
| **FR-7** | **Action Feedback & Error Handling** | After any bulk action, show a clear status message (e.g., *"5 chats archived"*), offer a temporary **Undo** toast for bulk archive (and soft-deleted chats if supported), and clearly report partial failures with a **Retry failed** option. |
| **FR-8** | **State Reset After Action** | Once a bulk action completes successfully, automatically clear the selection, exit **Select Mode**, and update the sidebar count immediately. |

---

### 3.6 Define Non-Functional Requirements

- **Performance & Scalability:** Toggling Select Mode and ticking checkboxes must feel instant (under ~100 ms UI response). There is **no hard user-facing cap** on how many loaded chats a user can select (**Select all visible** selects all currently loaded conversations). For large selections, the system processes requests in throttled background batches so actions complete reliably without triggering *"Too many requests"* rate-limit errors.
- **Usability & Discoverability:** Checkboxes and the bulk-action toolbar stay hidden by default to avoid cluttering the normal ChatGPT sidebar. When active, primary actions (**Delete**, **Archive**, **Move to Project**) should be clearly labeled with recognizable icons and distinct visual hierarchy (destructive **Delete** styled separately from **Archive** and **Move**).
- **Data Safety & Reliability:** No destructive bulk action executes without an explicit confirmation step showing the exact item count. Partial failures must leave unaffected chats untouched and never silently lose user data.
- **Accessibility:** Full keyboard navigation (`Tab`, `Space` to toggle, `Esc` to exit), visible focus states, screen-reader labels for checkboxes and selected counts, and sufficient color contrast.
- **Cross-Device Consistency (Target):** Designed web-first for the ChatSweep MVP, using interaction patterns that can translate cleanly to desktop and mobile (e.g., long-press to select on touch devices).

---

### 3.7 Define Acceptance Criteria

Each functional requirement is considered met when the following conditions pass:

- **FR-1 (Select Mode):** Clicking **Select** displays checkboxes next to listed conversations and opens the bulk-action toolbar; clicking **Cancel** or pressing `Esc` hides checkboxes and clears any selections.
- **FR-2 (Selection Controls):** Clicking a checkbox updates the selected count immediately with no arbitrary user-facing cap on loaded conversations; **Select all visible** selects all currently loaded items; action buttons (**Delete**, **Archive**, **Move to Project**) remain disabled when `0` chats are selected; **Clear selection** resets the count to `0` without exiting Select Mode.
- **FR-3 (Bulk Delete):** Clicking **Delete** opens a confirmation modal displaying the exact number of selected chats; confirming removes only those selected chats from the sidebar; canceling closes the modal and preserves the current selection.
- **FR-4 (Bulk Archive):** Clicking **Archive** moves all selected chats out of the main sidebar into **Archived Chats** without prompting for destructive deletion, and displays a confirmation toast with an **Undo** option.
- **FR-5 (Move to Existing Project):** Selecting an existing Project and clicking **Move** reassigns all selected chats to that Project in one pass, updates the sidebar/Project view, and displays a confirmation message (e.g., *"3 chats moved to [Project Name]"*).
- **FR-6 (Create New Project):** Entering a valid new Project name inside the Move dialog creates the Project, moves all selected chats into it, and prevents blank or duplicate-empty submissions with inline validation.
- **FR-7 (Error & Partial Failure):** Large selections process reliably without rate-limit errors. If some selected chats fail to update (e.g., network drop or server error), the UI keeps successful updates, displays the exact count that succeeded vs. failed (e.g., *"3 deleted, 2 failed"*), and provides a **Retry failed** action.
- **FR-8 (State Reset):** On full success, the UI clears the selection, exits Select Mode, and reflects the updated conversation list immediately without requiring a manual page refresh.

---

### 3.8 Identify Assumptions and Constraints

**Assumptions**
- Users already understand checkbox-based multi-select from email apps, file managers, Claude, and Perplexity.
- ChatGPT's backend supports (or can expose) queued/batched endpoints for deleting, archiving, and reassigning conversations to Projects without hitting single-request rate limits.
- Moving conversations into a Project via bulk action follows the same permissions and rules as moving a single conversation today.

**Constraints & Risks**
- **Portfolio / Prototype Scope:** This is an independent 0-to-1 PM project, not an actual OpenAI production build. Later usability testing uses a **Figma prototype** (evaluating interaction flow, not live backend speed).
- **Rate Limits on Large Selections:** Current manual rapid deletion on ChatGPT can trigger *"Too many requests"* errors; supporting uncapped user selections in a real rollout depends on throttled background batching so users aren't blocked mid-cleanup.
- **Accidental Mass Deletion:** Removing selection caps and lowering the effort to delete many chats raises the risk of accidental deletion—addressed through explicit count confirmations and nudging users toward **Archive** where appropriate.
- **No Native Trash Folder:** Because ChatGPT currently permanently deletes chats with no Trash bin, true post-delete recovery would depend on backend soft-delete support.

---

### 3.9 Define Out-of-Scope Items (MVP)

To keep the first version focused and realistic, the following are intentionally **out of scope** for the ChatSweep MVP:

- **Search-filter then bulk select matching results** (planned as a fast-follow / Could Have).
- **Auto-grouping or AI-suggested Project categorization** (organization stays manual and user-controlled).
- **Nested folders / sub-Projects** beyond ChatGPT's current flat Projects structure.
- **Bulk unarchive** or managing already-archived chats in bulk.
- **Cross-device / mobile app rollout** (iOS and Android parity noted for post-MVP; MVP focuses on **Web**).
- **Scheduled auto-delete / auto-archive rules** (e.g., deleting chats older than 30 days).

---

### 3.10 Define Success Metrics

If **ChatSweep** were shipped natively, success would be tracked across adoption, efficiency, safety, and retention:

| Category | Metric | What It Tells Us |
| :--- | :--- | :--- |
| **Adoption** | % of active users who enter **Select Mode** at least once per month | Whether users discover and choose to use multi-select. |
| **Task Completion** | **Bulk Action Completion Rate** (`completed / started`) | Whether users finish deleting, archiving, or moving after entering Select Mode (vs. abandoning). |
| **Efficiency** | Median **time & clicks** to delete 5 chats or move 3 chats *(tested via comparative usability study in Phases 6–7)* | Whether bulk actions meaningfully cut repetitive effort compared to one-by-one. |
| **Organization Impact** | Number of **Project moves** and **new Projects created** via bulk select | Whether lower friction drives more users to actually organize history into Projects. |
| **Safety & Reliability** | **Undo / cancel rate** and **bulk action failure / partial-failure rate** | Whether users make frequent accidental selections or run into backend/rate-limit errors. |
| **Sentiment / Guardrail** | Reduction in sidebar-cleanup complaints & reliance on 3rd-party extensions | Whether native parity closes the unmet demand and security risk flagged in Phase 1. |

---

### 3.11 Prioritize Requirements (MoSCoW)

Prioritizing every functional requirement and adjacent idea keeps the first version focused on solving the validated core pain without feature bloat:

| Priority | Requirement / Capability | Reason |
| :--- | :--- | :--- |
| **Must Have** | **FR-1:** Enter / Exit **Select Mode** (`Select`, `Cancel`, `Esc`) | Foundation for every bulk action without cluttering the default sidebar. |
| **Must Have** | **FR-2:** Multi-select, deselect, **Select all visible**, **Clear selection**, and live selected count *(no hard user-facing cap on loaded chats)* | Directly replaces repetitive one-by-one menu actions. |
| **Must Have** | **FR-3:** **Bulk Delete** with explicit count confirmation modal | Top pain point among active cleaners (**40.7%** in survey) and prevents accidental wipes. |
| **Must Have** | **FR-4:** **Bulk Archive** (selective) | Closes a gap even Claude misses (only Perplexity currently offers selective bulk archive) and gives cautious users a safe alternative to deleting. |
| **Must Have** | **FR-5:** **Move multiple chats into an existing Project** (manual) | Directly serves Project Organizers and speeds up organizing related threads. |
| **Must Have** | **FR-6:** **Create a new Project from selected chats** | Removes the extra step of creating an empty Project first (matches Claude & Perplexity parity). |
| **Must Have** | **FR-8:** Automatic state reset after full success | Keeps the UI clean and immediately reflects updated lists without refreshing. |
| **Should Have** | **FR-7:** Clear status toast, **Undo** toast (for archive / soft-delete where supported), and partial-failure reporting with **Retry failed** | Critical for user trust and handling real-world backend/network failures cleanly. |
| **Should Have** | Throttled background batching for large selections | Prevents *"Too many requests"* rate-limit errors without imposing an arbitrary UI cap. |
| **Could Have** | **Search / filter, then bulk select matching results** | High-value differentiator (none of the 5 competitors offer it natively yet), ideal for a fast-follow release. |
| **Could Have** | Keyboard range-selection (`Shift + Click`) | Nice efficiency boost for power users cleaning large histories. |
| **Could Have** | **Bulk unarchive** / managing archived chats in bulk | Helpful for users who already archived chats and want to restore or clear them later. |
| **Won't Have *(this release)*** | Auto-grouping / AI-suggested Project categorization | Organization stays manual and user-controlled for MVP. |
| **Won't Have *(this release)*** | Nested folders / sub-Projects | Beyond ChatGPT's current flat Projects architecture. |
| **Won't Have *(this release)*** | Scheduled auto-delete / auto-archive rules | Adds settings complexity outside the core Select Mode workflow. |
| **Won't Have *(this release)*** | Mobile apps (iOS / Android) rollout | MVP focuses on **Web** first to keep design and usability testing focused. |

---

### 3.12 Finalize the MVP

The **ChatSweep v1 MVP (Web)** ships all **Must Have** and **Should Have** items above inside one cohesive **Select Mode**:

- **Scope:** Desktop **Web** chat sidebar.
- **Core Capabilities:**
  1. Toggle **Select Mode** on/off cleanly without altering the default sidebar view.
  2. Pick any number of loaded conversations (no hard UI cap), see a live count, and use **Select all visible** or **Clear selection**.
  3. **Bulk Delete** selected chats behind a confirmation modal showing the exact count.
  4. **Bulk Archive** selected chats with a confirmation toast and **Undo** option.
  5. **Move to Project** picker to either move selected chats into an **existing Project** or **create a new Project** directly from the selection.
  6. Clear success feedback, throttled background batching for large selections, and **partial-failure reporting + Retry failed**.
- **Explicitly Deferred to Post-MVP:** Search-then-bulk-select, `Shift + Click` range selection, bulk unarchive, and iOS/Android mobile parity.

---

### 3.13 Finalize the PRD

**Document Summary — ChatSweep PRD (v1.0)**

| Field | Details |
| :--- | :--- |
| **Product / Feature** | **ChatSweep** — Native Multi-Select & Bulk Conversation Management for ChatGPT |
| **Platform (MVP)** | Desktop Web |
| **Primary Users** | Active Cleaners & Power Users (`3.44/5` frustration in Phase 1 survey) |
| **Secondary Users** | Project Organizers (`2.75/5` frustration) & Temporary-Chat / Low-Clutter Users |
| **Out of Scope** | Passive Ignorers (`1.33/5`), AI auto-grouping, nested folders, auto-delete rules, mobile parity |
| **Validated By** | Survey (`n = 27`), Reddit dataset (`n = 139`), OpenAI Developer Community (`n = 9`), and 5-app competitive benchmark (ChatGPT, Claude, Gemini, Perplexity, Copilot) |
| **Status** | Ready for **Phase 4: User Flows & Information Architecture** |

## Phase 4: User Flows and Information Architecture

**Goal:** Map the exact click paths, individual feature flows, edge-case branches, and UI placement for **ChatSweep** before designing wireframes in Figma (Phase 5).

---

### 4.1 Map the Existing Flow

Today, ChatGPT only supports single-item conversation management. Cleaning up or organizing multiple chats requires repeating the same hover-and-menu loop for every thread:

```mermaid
flowchart LR
    A[Open Sidebar] --> B[Hover over 1 chat]
    B --> C[Click ••• menu]
    C --> D{Choose Action}
    D -->|Delete| E[Click Delete → Confirm Modal]
    D -->|Archive| F[Click Archive]
    D -->|Move to Project| G[Click Move → Pick Project]
    E --> H{More chats?}
    F --> H
    G --> H
    H -->|Yes — repeat per chat| B
    H -->|No| I[Done]
```

---

### 4.2 Identify Friction Points

* **High repetitive effort:** Deleting or moving multiple chats forces users to repeat hover → `•••` → action → confirm for every single conversation.
* **No middle ground:** Users must choose between tedious one-by-one cleanup or all-or-nothing **Delete all / Archive all** in Settings.
* **Rate-limit errors:** Rapid manual deletion can trigger *"Too many requests"* errors mid-cleanup.
* **Extra step for new Projects:** Users cannot group several existing chats directly into a brand-new Project in one pass.

*(Full click-count comparisons and competitor context are documented in Phase 2.)*

---

### 4.3 Create the Proposed Flow

The end-to-end **ChatSweep** workflow brings all bulk actions inside one non-intrusive **Select Mode**:

```mermaid
flowchart TD
    A[Open Sidebar] --> B[Click 'Select' trigger]
    B --> C[Select Mode Active: checkboxes + toolbar appear]
    C --> D[Select conversations — see 4.4]
    D --> E{Choose Bulk Action}
    E -->|Delete| F[Bulk Deletion Flow — see 4.5]
    E -->|Archive| G[Process batch → Archive + Undo toast]
    E -->|Move to Existing Project| H[Existing Project Flow — see 4.6]
    E -->|Create New Project| I[New Project Flow — see 4.7]
    E -->|Cancel / Esc| J[Clear selection & exit Select Mode]
    F --> K[Reset & exit Select Mode on full success]
    G --> K
    H --> K
    I --> K
```

---

### 4.4 Design the Selection Flow

Instead of crowding the narrow sidebar, users open the **All Chats** view, enter Select Mode from the `•••` menu, pick individual chats, or select their entire history and optionally untick chats to exclude them:

```mermaid
flowchart TD
    A[Click 'View all' / 'All Chats' in sidebar] --> B[Full Chat History list opens]
    B --> C[Click '•••' menu → 'Select']
    C --> D[Select Mode active: checkboxes + floating action bar appear]
    D --> E[Count shows '0 selected' — action buttons disabled]
    E --> F{User Action}

    F -->|Tick / untick individual chat| G[Toggle chat ON/OFF → live count updates]
    F -->|Click 'Select all'| H[All chats selected — untick any to exclude]
    F -->|Click 'Clear' / 'Deselect all'| E
    F -->|Click '×' Exit or press Esc| I[Hide checkboxes, clear selection & exit Select Mode]

    G --> J{Count > 0?}
    H --> J
    J -->|Yes| K["Enable action bar: Move to Project (existing / + New), Archive, Delete"]
    J -->|No| E
```

*No hard user-facing cap is imposed; large selections (including **Select all**) are processed in throttled background batches, and newly loaded rows on scroll match the active selection mode (checked in **Select all** mode, unchecked in manual mode).*

### 4.5 Design the Deletion Flow

Because permanent deletion has no native Trash bin in ChatGPT, the flow pairs speed with explicit count confirmation and clear feedback:

```mermaid
flowchart TD
    A[Click 'Delete' in bulk toolbar] --> B[Open confirmation modal: 'Delete X chats?']
    B --> C{User Decision}
    C -->|Cancel| D[Close modal & preserve selection]
    C -->|Switch to Archive| E[Move X chats to Archived Chats + Undo toast]
    C -->|Confirm Delete| F[Delete selected chats in background batches]
    F --> G{Result?}
    G -->|All succeeded| H[Update sidebar + Toast: 'X chats deleted' + Exit Select Mode]
    G -->|Partial failure| I[Keep successes + Toast: 'X deleted, Y failed' + 'Retry failed']
    G -->|All failed| J[Keep chats untouched + Error toast: 'Couldn't delete chats' + 'Retry' / preserve selection]
```

### 4.6–4.7 Move Selected Chats to a Project (Existing or New)

Reuses ChatGPT's familiar **Move to Project** picker—showing existing Projects alongside **`+ New Project`**—so users can organize multiple selected chats in one pass:

```mermaid
flowchart TD
    A[Click 'Move to Project' in bulk action bar] --> B[Open Move to Project picker]
    B --> C{Choose Destination}

    C -->|Existing Project| D[Select target Project]
    D --> E[Click 'Move X chats']
    E --> F[Move selected chats in background batches]

    C -->|+ New Project| G[Enter Project name]
    G --> H{Valid name?}
    H -->|No — blank/invalid| I[Show inline validation error] --> G
    H -->|Yes| J[Click 'Create & Move X chats']
    J --> K[Create Project & move chats in background batches]

    F --> L{Result?}
    K --> L

    L -->|All succeeded| M[Update sidebar/Project + Toast: Success → Exit Select Mode]
    L -->|Partial failure| N[Keep successes + Toast: 'X moved, Y failed' + 'Retry failed']
    L -->|All failed| O[Keep chats untouched + Error toast: 'Couldn't move chats' + 'Retry' / preserve selection]
```

### 4.8 Identify Edge Cases

| Edge Case | System Behavior |
| :--- | :--- |
| **No chats selected (`0`)** | **Delete**, **Archive**, and **Move to Project** buttons remain disabled. |
| **Duplicate click on checkbox** | Standard toggle—second click deselects the chat and updates the count immediately. |
| **Scrolling while selecting** | Newly loaded rows match the current mode: **unchecked** during manual picking, or **checked** when **Select all** is active (unticking excludes that chat). |
| **Accidental deletion** | Blocked by a confirmation modal showing the exact count (**Delete X chats?**), with **Archive** offered as a safer alternative. |
| **Empty / blank new Project name** | Inline validation blocks submission until a valid name is entered. |
| **Partial failure** | Keep successful updates, report exact counts (e.g., *"3 deleted, 2 failed"*), and show a **Retry failed** action. |
| **All failed (e.g., offline / server error)** | Keep all chats untouched, preserve the user's current selection so they don't have to re-tick, and show an error toast with **Retry**. |
| **Large selection (rate limits)** | Processed in small, paced background batches so users don't hit *"Too many requests"* errors. |
| **Cancel during selection (before confirming)** | Clicking **`×` Exit** or pressing `Esc` clears all selections, hides checkboxes, and exits Select Mode with zero chats modified. |
| **Cancel mid-processing (after confirming)** | Clicking **Cancel** stops only the remaining queued chats—it **cannot undo** chats already processed. The system reports both numbers explicitly (e.g., *"Stopped: 18 chats already deleted, 32 chats left untouched"* — same pattern for **archived** or **moved**), keeps the already-processed changes reflected, and leaves the untouched chats intact. |

---

### 4.9 Define Navigation and Information Architecture

Defines where every **ChatSweep** element sits inside the desktop **Web** layout without cluttering the default ChatGPT sidebar:

| UI Element | Where It Lives | When It Appears |
| :--- | :--- | :--- |
| **`View all` / `All Chats` Entry** | Sidebar chat history section | Always visible on Web; opens the full chat history list. |
| **`Select` Trigger** | Inside the `•••` menu in the **All Chats** view header | Always available in **All Chats**; activates Select Mode. |
| **Checkboxes** | Left edge of each conversation row in **All Chats** | Only while **Select Mode** is active. |
| **Bulk-Action Bar** | Floating bar showing `X selected`, **Select all**, **Clear**, **Move to Project**, **Archive**, **Delete**, and **`×` Exit** | Only while **Select Mode** is active (action buttons disabled at `0 selected`). |
| **Delete Confirmation** | Centered modal overlay showing exact count (**Delete X chats?**) + **Archive** option | When user clicks **Delete**. |
| **Move / Create Project Picker** | Compact modal/popover anchored near the bar (existing Projects list + inline **`+ New Project`** input) | When user clicks **Move to Project**. |
| **Progress / Result Toast** | Bottom-center floating toast (with **Cancel** mid-batch, **Retry** / **Retry failed**, or **Undo** for Archive) | While batches process and after completion, cancellation, or failure. |

## Phase 5: UI/UX Design and Prototyping

### 5.1 Pattern Check
Before designing, I looked at how ChatGPT and Claude handle chats and bulk actions so the new feature feels natural inside ChatGPT:
- **ChatGPT's existing sidebar:** Kept the same layout (`New chat`, `Images`, `Library`, `Plugins`, `More`, `Pinned`, `Projects`, and `Recents`) and just added a **`View all`** link under `Recents`.
- **Claude-style library & select mode:** Added a dedicated `Your library / Chats` page where clicking `•••` on a chat shows **`Select`**. Once clicked, checkboxes appear next to every chat along with a top-right action bar (`Select all`, `Move to Project`, `Archive`, `Delete`, `×`).
- **Clear feedback:** Used confirmation pop-ups before deleting or archiving, progress bars while actions are running, and bottom messages (toasts) when done, including an **`Undo`** option for Archive.

---

### 5.2 Wireframes & UI Screens (01–17)
Since ChatGPT has a light theme, I built these 17 desktop screens in clean light mode so they work as both wireframes and the final UI screens. All image files are saved in the `Files/` folder.

| # | Screen | What it shows | Preview |
| :--- | :--- | :--- | :--- |
| **01** | **ChatGPT Home** | The normal home screen with a `View all` link added under `Recents`. | ![01 ChatGPT Home](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/01.%20ChatGPT%20Home.png?raw=true) |
| **02** | **All chats** | The `Your library → Chats` page with the `•••` menu open and `Select` highlighted. | ![02 All chats](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/02%20%C2%B7%20All%20chats.png?raw=true) |
| **03** | **Select chats** | Select mode active with 3 chats checked and the bulk action bar on the top right. | ![03 Select chats](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/03%20%C2%B7%20Select%20chats.png?raw=true) |
| **04** | **Confirm deletion** | Pop-up asking to confirm deleting 3 chats, with `Cancel`, `Switch to Archive`, and `Delete 3 chats`. | ![04 Confirm deletion](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/04%20%C2%B7%20Confirm%20deletion.png?raw=true) |
| **05** | **Processing** | Bottom progress bar showing `Deleting 2 of 3 chats...` with a `Cancel` button. | ![05 Processing](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/05%20%C2%B7%20Processing.png?raw=true) |
| **06** | **Action completed (Delete)** | The 3 deleted chats are gone from the list, with a `3 chats deleted` message at the bottom. | ![06 Action completed Delete](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/06%20%C2%B7%20Action%20completed.png?raw=true) |
| **07** | **Move to Project** | Pop-up to pick a project (`Work`, `Study`, `Personal`) or create a `+ New Project`, with the moving progress bar below. | ![07 Move to Project](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/07%20%C2%B7%20Move%20to%20Project.png) |
| **08** | **Action completed (Move)** | The 3 moved chats are removed from the list, with a `3 chats moved to Work` message at the bottom. | ![08 Action completed Move](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/8%20%C2%B7%20Action%20completed.png?raw=true) |
| **09** | **Confirm archive** | Pop-up saying the 3 chats will be hidden and can be restored in Settings, with `Cancel` and `Archive`. | ![09 Confirm archive](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/9%20%C2%B7%20Confirm%20archive.png?raw=true) |
| **10** | **Action completed (Archive)** | The 3 archived chats are gone from the list, with a `3 chats archived` message and `Undo` button. | ![10 Action completed Archive](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/10%C2%B7%20Action%20completed.png?raw=true) |
| **11** | **Create & Move to Project** | Lets the user type a new project name inside the modal and move the selected chats into it in one step (the button updates to `Create & move 3 chats`). | ![11 Create & Move to Project](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/11%20%C2%B7%20Create%20%26%20Move%20to%20Project.png) |
| **12** | **Action completed (New project)** | Confirmation state after creating the new project and moving the 3 selected chats, returning to the clean list with a completion toast. | ![12 Action completed New project](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/12%20%C2%B7%20Action%20completed.png?raw=true) |
| **13** | **Select all chats (Edge Case)** | All 10 chats are checked at once, the top bar shows `10 selected`, and `Select all` switches to `Deselect all`. | ![13 Select all chats Edge Case](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/13%20%C2%B7%20Select%20all%20chats%20(Edge%20Case).png?raw=true) |
| **14** | **Confirm delete 10 chats (Edge Case)** | Confirmation modal for deleting all 10 selected chats over a dimmed background overlay, with `Cancel`, `Switch to Archive`, and `Delete 10 chats` buttons. | ![14 Confirm Delete 10 chats Edge Case](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/14%20%C2%B7%20Confirm%20Delete%2010%20chats%20(Edge%20Case).png?raw=true) |
| **15** | **Processing delete 10 chats (Edge Case)** | Shows `Deleting 1 of 10 chats...` with a 10% filled progress bar and a `Cancel` button to stop the action midway. | ![15 Processing Delete 10 chats Edge Case](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/15%20%C2%B7%20Processing%20Delete%2010%20chats%20(Edge%20Case).png?raw=true) |
| **16** | **Cancelled midway (Edge Case)** | Returns to the clean list with 9 chats remaining after cancelling the 10-chat delete, with a `1 of 10 chats deleted, 9 kept` toast. | ![16 Cancelled Midway](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/16%20%C2%B7%20Cancelled%20Midway.png?raw=true) |
| **17** | **Deselected All chats** | Clean chat list state after clicking **Deselect all**, **×**, or **Undo**, with a hover state on a row (`•••`) to re-open the menu. | ![17 · Deselected All chats](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/Files/17%20%C2%B7%20Deselected%20All%20chats.png) |

---

### 5.3 Connect Prototype and Interactions in Figma
- **Figma Prototype (View-only):** [Click here to try the interactive ChatSweep prototype](https://www.figma.com/proto/AYiUNp2t4uo3nRCvpNj5Kj/Chatsweep?node-id=0-1&t=GgMNuANNkGF42XOM-1)
- **Display Size:** Standardized to `1440×900` (`Custom size`) with **Fit screen** enabled.

> *Note: Single-chat menu options (`Rename`, `Archive`, `Move to Project`, `Delete`) already exist in ChatGPT and are shown for UI realism only; interactive flows focus exclusively on the new **Select** / bulk-action workflow.*

#### Key Wired Flows (17 Screens)
- **Entry:** `01 · ChatGPT Home` (`View all` or `Library`) → `02 · All chats` (`•••` → `Select`) → `03 · Select chats` (3 selected)
- **Delete path (Happy path):** `03` (`Delete`) → `04 · Confirm deletion` (`Delete 3 chats`) → `05 · Processing` *(auto-advances via `After delay`)* → `06 · Action completed`
- **Move to existing Project:** `03` (`Move to Project`) → `07 · Move to Project` (`Move 3 chats`) → `08 · Action completed` (`Work`)
- **Create & Move to new Project:** `07` (`+ New Project`) → `11 · Create & Move to Project` (`Portfolio`) → `12 · Action completed`
- **Archive & Undo:** `03` (`Archive`) or `04` (`Switch to Archive`) → `09 · Confirm archive` (`Archive`) → `10 · Action completed` (`Undo` → `17 · Deselected All chats`)
- **Select all & Bulk Delete (Edge Case):** `03` (`Select all`) → `13 · Select all chats` (`Delete`) → `14 · Confirm Delete 10 chats` (`Delete 10 chats`) → `15 · Processing` (`Cancel`) → `16 · Cancelled Midway`
- **Modal Cancel & Reset:** Clicking `Cancel` on any modal (`04`, `07`, `09`, `11`, `14`) returns to the active selection state (`03` or `13`). Clicking `Deselect all` or `×` lands on `17 · Deselected All chats` (where clicking `•••` on `Recent chat 2` re-opens `02 · All chats`). Clicking `View all` or `Library` in the sidebar on any completion/cancelled screen (`06`, `08`, `10`, `12`, `16`) returns to `02 · All chats`.

---

### 5.4 Test the prototype internally
- [x] `01` → `02` → `03` entry flow works smoothly at a uniform `1440×900` size
- [x] All modal `Cancel` buttons (`04`, `07`, `09`, `11`, `14`) preserve active selections (`03` or `13`)
- [x] `05 · Processing` is the only screen using an `After delay` auto-advance transition
- [x] `Deselect all`, `×`, and `Undo` land on `17 · Deselected All chats`, where `•••` re-opens `02 · All chats`
- [x] Completion and cancelled screens (`06`, `08`, `10`, `12`, `16`) stay visible until `View all` / `Library` (or `Undo` on `10`) is clicked
- [x] Shared Figma prototype link opens cleanly in an Incognito window with `Fit screen` scaling and view-only access

---

### Why the Prototype Works the Way It Does (Things I Intentionally Didn't Wire Up)

Since this is a static Figma prototype and not a real coded app with a database, every screen is fixed in advance. If I tried to make every single button, checkbox, and chat row clickable on every screen, it would actually break the flow and look like a buggy app to testers. Here is the exact situation behind the things I chose **not** to build:

#### 1. Why I ended each task on the "Done" screen instead of going back to the start
Take **Move multiple chats to an existing project** as an example. Here is what happens step by step:
1. You open **View all** to see your full chat list (**Your library**).
2. You enter Select mode and **3 chats (`Earlier chat 1–3`)** get selected.
3. You pick an existing project (**Work**) and click **Move 3 chats**.
4. The flow ends on the confirmation screen saying **"3 chats moved to Work."**

I thought about whether it should jump back to the starting page (the one with the `•••` hover icon and the **Select** dropdown) after finishing the task. The same question came up for **Create a new project & move**, **Archive multiple chats**, and **Select All & cancel midway**.

Here is why sending the user back to that starting page would cause a big problem:
* Since those 3 chats (`Earlier chat 1–3`) were **already moved, deleted, or archived**, they shouldn't have the hover icon on them anymore.
* That means I would have to put the `•••` hover icon on one of the remaining chats instead (one of **Recent chat 1–7**).
* But when a tester clicks **Select** from that recent chat, Figma would have to jump into the **Your library** flow where the hover icon and **Select** dropdown are hardcoded onto **`Earlier chat 1`**.
* To a real user, clicking one chat and suddenly watching a completely different chat light up looks like a broken UI bug.
* On top of that, jumping straight back to the starting screen takes away the clear "3 chats moved to Work" feedback. So ending on the confirmation screen keeps every task clean, honest, and easy to understand.

#### 2. Why I didn't put checkboxes on every row (`Frame 17`) or a `•••` hover menu on every chat in **Your library**
In a real app, every chat row has its own `•••` hover menu—and when you click **Deselect all**, empty checkboxes stay visible next to every chat so you can freely pick whichever ones you want.

I intentionally left both of those off in Figma for two main reasons:
* **Every combination would require rebuilding every flow:** Even if I tried creating extra wireframes, letting users pick any random chats (say, a few from **`Recent chat 1–7`**) or a different number of chats (like **5** instead of **3**) means I would have to recreate the *entire* set of downstream screens—**Archive, Move to Project, Create & Move, Delete, Deselect, and Cancel**—for every single combination. That would flood the prototype with endless wireframes just to handle dynamic counts that only a real database should track.
* **Spatial mismatch (looks like a bug):** Since the downstream screens are fixed to **`Earlier chat 1–3`**, clicking a checkbox or `•••` menu on **`Recent chat 1–7`** would either do nothing or jump to a screen where `Earlier chat 1–3` suddenly light up instead—which looks broken to a tester.

The goal of this prototype was never to simulate every possible combination of selected chats; it was simply to test whether the **bulk-action workflow itself** is clear, discoverable, and easy to use.

#### 3. Why all 10 chats stay visible while deleting (Frame 15)
While the progress popup says chats are actively being deleted (`Deleting 1 of 10 chats`), all 10 rows stay visible behind it. In a real app, rows should only disappear *after* the deletion finishes—not while it's still running—so the screen doesn't jump around.

#### 4. Why deleted or archived chats reappear if you restart from "View all"
Because there is no real backend database behind Figma, starting the flow over resets the list back to its default state. That is a normal limit of testing a static prototype.


## Phase 6: Usability Testing

**Goal:** Check if real users can find and use the **ChatSweep** bulk actions smoothly using the Figma prototype in **Maze**.  
**Live Maze Link:** [ChatSweep Usability Test](https://t.maze.co/623561652)  
**Prototype Setup:** Desktop web Figma prototype (`1440 × 900`, scaling set to **Fit**).

---

### 6.1 Test Plan

* **What I'm testing:**
  * Can users find **`View all`** on `01 · ChatGPT Home` on their own without any hint?
  * Do they understand how to open **`•••` → `Select`** and complete **Delete**, **Move to existing project**, **Create new project & move**, **Archive**, and **Select All & cancel midway**?
  * Are the selection counts, popups, and confirmation messages clear?
* **Note on timing:** I won't compare raw Maze seconds directly against live ChatGPT because `3 selected` is already pre-filled in Figma and there's no real loading time. The click-count comparison is already covered earlier; Maze is mainly here to test **if people can find it, finish it, and find it easy to use**.
* **Participants (`n = 11`):** ChatGPT desktop/web users who have cluttered chat lists (`10+` chats).
* **Devices allowed:** **Desktop** and **Tablet** only (Mobile is turned off in Maze because the prototype is desktop-sized).
* **What Maze tracks:** Success/drop-off rate, misclicks, time spent per screen, click heatmaps, ease-of-use rating (Block 12), and written feedback (Block 13).

---

### 6.2 Test Flow in Maze

* **Block 1 — Welcome Screen:** Short intro to the test.
* **Block 2 — Quick tip before you start:** Tells testers to use a laptop/desktop or tablet with the browser maximized, and that `•••` is only used to enter **Select** mode.
* **Blocks 3–6 — Starting questions:** Device used (Desktop/Tablet only), how often they use ChatGPT, roughly how many old chats they have, and how messy their sidebar feels.
* **Blocks 7–11 — Prototype tasks:**
  * **Block 7 — Delete multiple old chats:** Starts on `01 · ChatGPT Home` (no mention of `View all` in the prompt so I can see if they find it naturally) → Ends on `06 · Action completed`.
  * **Block 8 — Move multiple chats to an existing project:** Starts on `02 · All chats`.
  * **Block 9 — Create a new project & move:** Starts on `02 · All chats`.
  * **Block 10 — Archive multiple chats:** Starts on `02 · All chats`.
  * **Block 11 — Select All & cancel midway:** Starts on `02 · All chats`.
* **Block 12 — Opinion Scale:** How easy it was to select and manage chats.
* **Block 13 — Open Question:** Anything confusing or frustrating.
* **Block 14 — Thank You Screen.**

---

### 6.3 My Pilot Test & Fixes Before Launching

I tested the full published study myself first and fixed these issues before sharing it:
* **Removed the premature progress box (`07 · Move to Project`):** Deleted the *"Moving 2 of 3 chats to Work"* box that was showing up *before* the user even clicked **Move 3 chats**.
* **Matched the starting hover menu (`02 · All chats` & `17 · Deselected All chats`):** Moved the `•••` hover menu down to `Earlier chat 1` so clicking **Select** matches the pre-selected `Earlier chat 1–3` rows on the next screen.
* **Fixed Maze settings:** Set scaling to **Fit**, turned off **Mobile** in Study Requirements (which cleared the red warnings on Blocks 7–11), removed Mobile from Block 3, and updated the Block 2 Quick tip text.
* **Note:** I'll exclude my own test run when counting the final 10 responses.

---

### 6.4 Run usability tests, record observations & collect responses

* **Status:** Completed — **11 total responses** collected (downloaded January 1, 2027). *(Includes 1 self-test run, leaving 10 external testers.)*
* **Live Link:** https://t.maze.co/623561652
* **Where I shared the link:** WhatsApp.
* **Device split (`n = 11`):** 10 Laptop/Desktop (**91%**), 1 Tablet (**9%**).
* **Observations during rollout:**
  * The study loaded and finished cleanly on laptops and on at least one tester's tablet, but failed to open on a smaller tablet I tried.
  * Instead of unpublishing the live study, I kept the same link running and updated my WhatsApp message to ask testers to use a **laptop or desktop only**.

---

### 6.5 Consolidate the dataset & summarize key findings

#### Who took the test (`n = 11`)
* **Device used:** Laptop/Desktop **91%** (10), Tablet **9%** (1).
* **How often they use ChatGPT:** Daily **73%** (8), A few times a week **27%** (3), Once a week or less **0%** (0).
* **Old chats in sidebar:** More than 30 **55%** (6), 10–30 **27%** (3), Under 10 **18%** (2).
* **How messy their history feels (1–5):** **3.6 / 5** average — **0%** rated 1 (Very clean), **9%** (1) rated 2, **36%** (4) rated 3 (Okay), **36%** (4) rated 4, and **18%** (2) rated 5 (Very messy).

#### Task-by-Task Results
| Task | Responses | Success Rate | Drop-off | Misclick Rate | Avg. Duration |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Delete multiple old chats | 11 | 63.6% | 36.4% | 71.9% | 50.5s |
| Move multiple chats to an existing project | 11 | 63.6% | 36.4% | 71.5% | 11.0s |
| Create a new project & move | 10 | 80.0% | 20.0% | 32.7% | 15.9s |
| Archive multiple chats | 10 | 90.0% | 10.0% | 6.9% | 9.9s |
| Select All & cancel midway | 10 | 90.0% | 10.0% | 28.1% | 23.8s |

#### Post-Test Feedback
* **How easy was it to select and manage multiple chats? (`n = 10`):** **4.6 / 5** average — **0%** rated 1 (Very hard), **0%** rated 2, **10%** (1) rated 3 (Okay), **20%** (2) rated 4, and **70%** (7) rated 5 (Very easy).
* **Open question (`n = 7` — 5 Positive, 2 Neutral, 0 Negative):**
  * *"No everything was easy"* (Positive)
  * *"It was smooth."* (Positive)
  * *"Nope, it was very easy to do!"* (Positive)
  * *"no"* (Neutral)
  * *"Overall, the experience was smooth and easy to use. However, sometimes finding or managing recent chats can be a little confusing. Better organization and easier access to previous conversations would make the experience more convenient."* (Positive)
  * *"Noting Confusing it's easy"* (Positive)
  * *"nothing"* (Neutral)

#### Key Findings for Phase 7
1. **The entry point is the main friction spot:** On the first two tasks (*Delete* and *Move to existing project*), success was **63.6%** with **~72% misclicks**, and *Delete* took **50.5s** on average. Finding **`View all` → `•••` → `Select`** on the first try wasn't immediately obvious.
2. **Once learned, the flow is fast and clear:** By *Create & move*, success jumped to **80.0%** (**32.7%** misclicks). By *Archive*, success hit **90.0%** with only **6.9%** misclicks in **9.9s**. *Select All & cancel midway* also hit **90.0%** success (**28.1%** misclicks, **23.8s**).
3. **Strong overall satisfaction:** Testers who deal with messy sidebars (**3.6 / 5** clutter) rated the feature **4.6 / 5** for ease of use with zero negative comments.
4. **Scope reminder:** Raw prototype duration is **not** compared 1:1 against live ChatGPT because `3 selected` was pre-filled in Figma with no loading delay.

## Phase 7: Comparative Analysis

**Objective:** Compare ChatGPT's current one-by-one workflow (**Baseline**) against **ChatSweep** using the earlier click-count check from Phase 2 and the live Maze usability results from Phase 6.  
**Deliverable:** Baseline vs. ChatSweep comparison summary.

## Phase 7: Comparative Analysis

**Objective:** Compare ChatGPT's current one-by-one workflow (**Baseline**) against **ChatSweep** using the earlier click-count check from Phase 2 and the live Maze usability findings from Phase 6.  
**Deliverable:** Baseline vs. ChatSweep comparison summary.

---

### 7.1 Define comparison criteria

To keep the comparison fair and honest, I compared both workflows on three things:

* **Click count (theoretical efficiency):** How many clicks it takes to manage multiple chats in ChatGPT's current one-by-one flow vs. ChatSweep's single **Select Mode** flow.
* **Usability & completion (from Phase 6 Maze test, `n = 11`):** Whether real users could finish each ChatSweep task, where they misclicked or dropped off, and how easy they rated it (**4.6 / 5** average).
* **Note on task time:** I did **not** compare Maze's raw seconds directly against live ChatGPT. In the static Figma prototype, the **3 chats (`Earlier chat 1–3`)** were already pre-selected and there was no real loading delay, so comparing raw seconds 1:1 would be unfair.

---

### 7.2 Compare Baseline vs. ChatSweep performance

ChatGPT's current flow repeats **Hover → `•••` → Delete → Confirm** (**3 clicks per chat**).

In **ChatSweep**, you click **`View all` (1)** → **`•••` (1)** → **`Select` (1, which auto-selects that first chat)** → tick the remaining **`N − 1` chats** → **`Delete` (1)** → **`Confirm Delete` (1)** = **`5 + (N − 1)` clicks**.

| Number of Chats Deleted | ChatGPT Baseline (1-by-1) | ChatSweep (Bulk Select Mode) | Clicks Saved |
| :--- | :---: | :---: | :---: |
| **5 chats** | 15 clicks | 9 clicks | **6 clicks (40% fewer)** |
| **10 chats** | 30 clicks | 14 clicks | **16 clicks (53% fewer)** |
| **50 chats** | 150 clicks | 54 clicks | **96 clicks (64% fewer)** |

*(Same idea applies to **Move to Project**, **Create & Move**, and **Archive**—you only open the menu and confirm once instead of repeating it for every single chat. For the task-by-task success, drop-off, misclick, and timing numbers, see **Section 6.5**.)*

---

### 7.3 Summarize efficiency gains, limitations & product recommendations

#### What worked well
* **Scales much better for real cleanups:** The more chats a user wants to clean up, the bigger the win—dropping 50-chat deletion from **150 clicks down to 54 clicks (64% fewer)** while avoiding ChatGPT's repeated manual deletions and *"Too many requests"* rate-limit errors.
* **Fast to learn once inside the flow:** As seen in **6.5**, success jumped from **63.6%** on the first two tasks to **80.0%** (*Create & move*) and **90.0%** (*Archive* and *Select All & cancel*), while misclicks dropped from **71.9%** down to **6.9%** on *Archive*.
* **Users genuinely liked it:** Testers rated overall ease of use **4.6 / 5** (**70%** gave it a 5/5) with **zero negative written comments**.

#### Honest limitations
* **Small sample size (`n = 11`):** Includes 1 self-test pilot run (10 external testers), recruited through WhatsApp.
* **Static prototype limits:** Only **bulk actions** were clickable; rows stayed fixed at **3 pre-selected chats (`Earlier chat 1–3`)** instead of letting users pick any random combination, and there was no backend database or Retry wireframe wired into Maze.
* **Tablet inconsistency:** The `1440 × 900` layout worked on laptops and one tester's tablet, but failed to open on a smaller tablet I tried—so I asked later testers to use **Laptop/Desktop only**.
* **No live production A/B test:** These numbers validate the workflow concept and UX, not live server speed or real-world retention.

#### Product recommendations (what to improve next)
1. **Make the entry point easier to spot:** Because Task 1 had **71.9% misclicks** and took **50.5s**, hiding Select mode under **`View all` → `•••` → `Select`** creates first-time friction. Add a visible **Select** button (or a short one-time tooltip) so users find it immediately.
2. **Keep the bulk-action bar & confirmation flow as-is:** Once users found Select mode, the **Move**, **Archive**, **Delete**, and **Cancel** flows hit **80–90%** success and **4.6 / 5** ease of use.
3. **Add the error/retry toast in real development:** Implement the **Retry** (*all failed*) and **Retry failed** (*partial failure*) states documented in **Phase 4 (Sections 4.5–4.9)** so large batches fail safely in production.

## Phase 8: Product Analytics and Event Tracking

**Objective:** Define how product success would be measured if **ChatSweep** launched natively inside ChatGPT.  
**Deliverable:** KPI definitions and event tracking plan table.

---

## Phase 8: Product Analytics and Event Tracking

**Objective:** Define how product success would be measured if **ChatSweep** launched natively inside ChatGPT.  
**Deliverable:** KPI definitions and event tracking plan table.

---

### 8.1 Define core product KPIs

If **ChatSweep** shipped to all ChatGPT Web users, I would track four core KPIs to measure whether people discover it, finish what they start, and avoid errors:

| KPI Category | Metric | Formula / How It's Measured | What Good Looks Like |
| :--- | :--- | :--- | :--- |
| **Adoption Rate** | % of active users who try Select Mode | `Users who trigger Select Mode ÷ Active Web users` | Steady week-over-week usage among users with **10+ chats** |
| **Completion Rate** | % of started bulk actions that finish | `bulk_action_completed ÷ (bulk_delete_clicked [confirmed=true] + bulk_archive_clicked + bulk_move_clicked)` | **> 85%** overall (high confidence, low friction) |
| **Abandonment Rate** | % of users who exit or cancel before finishing | `(Select Mode exited with 0 actions + bulk_action_cancelled) ÷ bulk_selection_started` | **< 20%** *(spikes mean users are confused or nervous about permanent deletion)* |
| **Failure Rate** | % of bulk batches that fail partially or fully | `bulk_action_failed ÷ Total bulk batches started` | **< 2%** *(tracked separately for partial vs. all-failed batches)* |

---

### 8.2 Create event tracking plan table

This table maps the exact product events, triggers, and properties needed to calculate every KPI above *(using consistent `snake_case` naming)*:

| Event Name | When It Fires (Trigger) | Key Properties | Linked KPI |
| :--- | :--- | :--- | :--- |
| `bulk_selection_started` | User clicks **`View all` → `•••` → `Select`** | `entry_point`, `total_chats_loaded` | Adoption Rate, Abandonment Rate |
| `conversation_selected` | User ticks or unticks a chat (or clicks **Select all**) | `action` (`select` / `deselect` / `select_all`), `selected_count` | Adoption Rate |
| `bulk_delete_clicked` | User clicks **Delete** in the bulk-action bar (fires again or sets `confirmed` on modal choice) | `selected_count`, `confirmed` (`true` / `false`) | Completion Rate *(when `confirmed = true`)*, Abandonment Rate *(when `confirmed = false`)* |
| `bulk_archive_clicked` | User clicks **Archive** in the bulk-action bar | `selected_count`, `source` (`toolbar` / `delete_modal`) | Completion Rate |
| `bulk_move_clicked` | User confirms moving selected chats to an existing or new Project | `selected_count`, `target_type` (`existing` / `new`) | Completion Rate |
| `project_created` | User submits a valid name in **`+ New Project`** inside the picker | `initial_chat_count` | Adoption Rate, Completion Rate |
| `bulk_action_completed` | Background batch finishes processing with zero errors | `action_type`, `selected_count`, `duration_ms` | Completion Rate |
| `bulk_action_cancelled` | User clicks **Cancel** mid-batch (or exits Select Mode without acting) | `action_type`, `processed_count`, `untouched_count` | Abandonment Rate |
| `bulk_action_failed` | One or more chats fail to process in a batch | `action_type`, `failure_type` (`partial` / `all`), `failed_count`, `error_code` | Failure Rate |
| `bulk_action_retried` | User clicks **Retry** or **Retry failed** on an error toast | `action_type`, `retry_count` | Failure Rate *(recovery)* |
| `bulk_action_undone` | User clicks **Undo** on the **Archive** or **Move** success toast | `action_type`, `selected_count` | Completion Rate *(accidental-action / undo signal)* |

#### Secondary Guardrail Metric (User-Reported Complaints)
* **Support / Complaint Rate:** Number of support tickets, bug reports, or user feedback submissions citing failed or broken bulk actions per **1,000 completed/attempted bulk actions** (`bulk_action_complaints ÷ total_bulk_attempts × 1,000`).
  * *Why track it:* Captures silent failures, UI confusion, or unexpected edge cases that automated `bulk_action_failed` telemetry may miss.

## Phase 9: Final Product Case Study and Portfolio Presentation

**Objective:** Bring Phases 1–8 together into one clear, recruiter-ready case study on GitHub.  
**Deliverable:** Complete portfolio case study in GitHub.

---

### 9.1 Polish & link all phase deliverables (Phases 1–8)

| Phase | Core Focus | Main Deliverable |
| :--- | :--- | :--- |
| **Phase&nbsp;1** | Problem Discovery & User Research | Survey (`n = 27`), Reddit dataset (`n = 139`), OpenAI Forum threads (`n = 9`), personas & problem statement |
| **Phase&nbsp;2** | Product Analysis & Competitor Benchmarking | Feature & click-count audit across ChatGPT, Claude, Gemini, Perplexity & Copilot |
| **Phase&nbsp;3** | Product Definition (PRD) | User stories, functional/non-functional requirements (`FR-1`–`FR-8`), MoSCoW & MVP scope |
| **Phase&nbsp;4** | User Flows & Information Architecture | Baseline vs. Select Mode flows, edge cases (*All failed*, cancel mid-batch) & Web IA |
| **Phase&nbsp;5** | UI/UX Design & Prototyping | Clickable `1440 × 900` desktop light-mode Figma prototype (`01`–`17`) |
| **Phase&nbsp;6** | Usability Testing | Maze test (`n = 11`: 10 external + 1 pilot) & consolidated task/feedback findings |
| **Phase&nbsp;7** | Comparative Analysis | Click-count efficiency (`9 / 14 / 54` vs. `15 / 30 / 150`), limitations & recommendations |
| **Phase&nbsp;8** | Product Analytics & Event Tracking | Core KPIs & `snake_case` event tracking plan table |

---

### 9.2 Executive summary, final recommendations & retro/learning highlights

#### Executive Summary
**ChatSweep** is an end-to-end 0-to-1 product case study exploring native **multi-select and bulk chat management** for ChatGPT Web.

* **The Problem:** ChatGPT only lets users manage chats one by one or wipe/archive everything at once. Active cleaners in the survey (`n = 27`) averaged **3.44 / 5 frustration** (with **40.7%** flagging one-by-one deletion as their top complaint), backed by **139** cleaned Reddit records and **9** OpenAI Developer Community feature requests.
* **The Solution:** A single **Select Mode** inside **`All Chats`** that lets users bulk **delete**, **archive**, **move to an existing Project**, or **create a new Project**—paired with count confirmations, **Cancel** mid-batch, and **Undo / Retry** safety guardrails.
* **Key Validation:**
  * Cuts deletion effort to **`5 + (N − 1)` clicks**—saving **6 clicks (40%)** on 5 chats, **16 clicks (53%)** on 10 chats, and **96 clicks (64%)** on 50 chats vs. ChatGPT's current 1-by-1 flow.
  * In Maze usability testing (**`n = 11`**), task success rose from **63.6%** on the first two tasks to **90.0%** by *Archive* (misclicks dropped from **71.9%** to **6.9%**), earning a **4.6 / 5** ease-of-use rating with **zero negative written comments**.

#### Final Recommendations (Next Steps for v1.1+)
1. **Surface the entry point earlier:** Move **Select** out from behind **`View all` → `•••` → `Select`** (or add a one-time tooltip) to fix first-time discovery friction.
2. **Ship error/retry recovery in production:** Implement the **Retry** (*all failed*) and **Retry failed** (*partial failure*) toast states scoped in Phase 4 (`4.5`–`4.9`).
3. **Add mobile parity & search-then-select later:** Expand Select Mode beyond desktop Web and let users filter by keyword before bulk selecting.

#### Retro & Learnings Highlights
* **Real-world device testing matters:** Keeping both Desktop and Tablet enabled in Maze led to a smaller tablet failing to load; switching WhatsApp instructions to **Laptop/Desktop only** without unpublishing protected live responses.
* **Scope prototypes for the question you're testing:** Fixing rows at 3 pre-selected chats (`Earlier chat 1–3`) and leaving the Retry error wireframe out of Maze kept the test focused on core flows instead of bloating Figma.
* **Double-check formulas and eliminate duplication:** Catching the auto-select shortcut on `Select` corrected click math from `5 + N` to **`5 + (N − 1)`**, filtering `confirmed = true` tightened Phase 8's Completion Rate denominator, and trimming redundant Phase 6/7 tables kept the final doc lean.

---

### 9.3 Final QA (links, images & formatting)

- [x] All anchor links, GitHub CSV links, Figma link, and Maze link open properly
- [x] Mermaid flowcharts in Phase 4 render cleanly on GitHub
- [x] Images/screenshots load cleanly with no broken paths
- [x] Headings, numbering, and `snake_case` event names are consistent across Phases 1–9
- [x] Disclaimer is present at the bottom of the README

---

## Disclaimer
This is an independent portfolio project created for educational purposes and is not affiliated with or endorsed by OpenAI.

[↑ Back to Table of Contents](#table-of-contents)
