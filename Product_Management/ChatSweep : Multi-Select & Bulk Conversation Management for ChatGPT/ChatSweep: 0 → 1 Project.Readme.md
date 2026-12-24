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
- [Phase 7: Comparative Analysis and Statistical Testing](#phase-7-comparative-analysis-and-statistical-testing)
- [Phase 8: Product Analytics and Event Tracking](#phase-8-product-analytics-and-event-tracking)
- [Phase 9: SQL Analysis and BI Dashboard](#phase-9-sql-analysis-and-bi-dashboard)
- [Phase 10: Final Product Case Study and Portfolio Presentation](#phase-10-final-product-case-study-and-portfolio-presentation)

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
- **Survey Responses Dataset (`n = 27`):** [ChatSweep PM project (Responses) - Form Responses 1.csv](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/ChatSweep%20PM%20project%20(Responses)%20-%20Form%20Responses%201.csv)

---

### 1.4 Secondary Research

To validate whether bulk-management friction shows up unprompted outside my personal network, I analyzed public discussions from **Reddit** and the **OpenAI Developer Community**.

#### A. Reddit Data Collection & Cleaning Funnel (`671 → 139`)
- **Tool used:** Apify **Reddit Scraper Search Fast**, searching across `r/ChatGPT`, `r/OpenAI`, and `r/ChatGPTPro` for terms around bulk delete, archive, multi-select, folders, and Projects.
- **Final locked-in dataset:** [ChatSweep_Reddit_Cleaned_Final_139.csv](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/ChatSweep_Reddit_Cleaned_Final_139.csv) — **139 unique records** (**66 posts**, **73 comments**; `r/ChatGPT`: 110, `r/OpenAI`: 17, `r/ChatGPTPro`: 12).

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

**Goal:** Look closely at how other major AI apps handle conversation history, organization, and bulk cleanup right now—so I can see what already works, what is still missing, and whether the gap I noticed in ChatGPT is actually unique or common across the whole space.

*Note: All feature details below reflect what was available when I checked each product in December 2026. Since AI apps update constantly, these can change over time.*

---

### 2.1 Competitors Selected (and Why)

I looked at five major AI chat apps that people actually use day-to-day for ongoing work, plus a quick note on third-party extensions:

- **ChatGPT:** The product this project is built around. Including it here gives me a clear picture of what users can and cannot do natively right now.
- **Claude:** The closest real example of native multi-select. It already lets people check off multiple chats and delete them together, which makes it the best reference point for what works well and what's still missing.
- **Google Gemini:** Another tool many ChatGPT users also use. It handles history cleanup differently (through Google's Activity page instead of sidebar checkboxes), so it's useful for comparing approaches.
- **Perplexity:** Built heavily around search threads stored inside a **Library** and grouped into **Spaces**—a great comparison since a lot of users pile up quick one-off searches just like they do in ChatGPT.
- **Microsoft Copilot:** Widely used across work and personal accounts. It gives a good sense of how a big mainstream assistant handles conversation history and cleanup.

*(I also kept an eye on third-party Chrome extensions for ChatGPT—like GPT Master and ConvoBay—since 30.2% of my Reddit data mentioned people installing extensions or scripts just to delete chats in bulk.)*

---

### 2.2 Feature Comparison Matrix

I kept this table strictly focused on the exact things that matter for **ChatSweep**—selecting multiple chats, deleting or archiving them together, moving them into folders/Projects, and finding them safely.

| Feature | ChatGPT | Claude | Google Gemini | Perplexity | Microsoft Copilot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Multi-select checkboxes in sidebar** | No | Yes *(Web & Android; not on iOS)* | No | No *(one menu at a time in Library)* | No |
| **Bulk delete selected chats** | No *(1-by-1 or Delete all)* | Yes | No *(1-by-1, or date-range delete in Activity)* | No | No *(1-by-1 or Delete all activity)* |
| **Bulk archive selected chats** | No *(1-by-1 or Archive all)* | No | No | No | No |
| **Move multiple chats into a Project / Folder / Space** | No *(1-by-1 only)* | No *(1-by-1 only)* | No | No *(1-by-1 only)* | No |
| **Create a new Project / Folder from selected chats** | No | No | No | No | No |
| **Search or filter, then bulk select results** | No | No | No | No | No |
| **Basic grouping (Projects / Spaces / Notebooks)** | Yes *(flat Projects)* | Yes *(flat Projects)* | Yes *(Notebooks)* | Yes *(Spaces)* | Limited / account-dependent |
| **Delete all / full wipe option** | Yes *(Settings → Data controls)* | No separate bulk wipe needed if Select all is used | Yes *(via Apps Activity)* | Individual threads / Spaces | Yes *(via Activity history)* |
| **Safety net (Undo / Trash after bulk delete)** | No | No *(confirmation prompt only)* | Auto-delete rules in Activity | No | No |

---

### 2.3 What Actually Happens Right Now (Quick Manual Walkthrough)

Instead of guessing or running full timed user tests yet *(I'll measure real user completion time later with Maze in Phases 6–7)*, I walked through the current flow for a simple everyday task: **deleting 5 old chats you don't need anymore**.

- **ChatGPT:** Hover over a chat → click `•••` → click **Delete** → click **Confirm**. Repeat 5 times (**15 clicks total**, plus extra scrolling/hovering). If you try to do dozens quickly, users on Reddit also report hitting temporary *"Too many requests"* rate limits.
- **Claude (Web):** Open `Recents` → `⋮` → **Select** → tick 5 chats → click **Delete** → **Confirm** (**~10 clicks total**). The big win is how it scales: deleting 50 chats just means ticking more boxes instead of repeating the menu and confirm popup 50 times.
- **Google Gemini:** Open the chat's `⋮` menu → **Delete** → **Confirm**, repeated 5 times (**15 clicks**)—unless you leave the chat sidebar and go into Google's Activity page to wipe everything from a date range.
- **Perplexity:** Go to **Library** → open each thread's `•••` menu → **Delete** (**10–15 clicks** depending on confirmation). Same 1-by-1 friction when old searches pile up.
- **Microsoft Copilot:** Open the sidebar → click `•••` (or right-click on desktop) → **Delete** → repeat for each chat. If you want to clear more at once, the only native shortcut is going to your Microsoft privacy/activity dashboard and wiping all Copilot activity history at once.

*(Because none of these tools—except Claude for deleting—let you select multiple chats natively, users end up leaving clutter alone or installing third-party browser extensions on desktop.)*

---

### 2.4 Main Gaps I Noticed

Putting all five apps side by side made a few clear patterns stand out:

1. **Almost every AI app still forces an "all-or-nothing" choice:** ChatGPT, Gemini, Perplexity, and Copilot all make users choose between deleting chats one by one or wiping large chunks/everything from account settings. Only Claude gives regular users a native multi-select mode right in the sidebar.
2. **Nobody has solved bulk *organizing* yet:** Even Claude—the best benchmark here—only uses multi-select for **deleting**. None of the five apps let you pick 5 or 10 related chats and **move them into an existing Project/Space** or **create a new one from that selection**.
3. **No "search first, then clean up" flow:** None of the native apps let you search a keyword (like `"resume"` or `"test"`) and select all matching chats to delete, archive, or group together.
4. **Mobile parity is lagging:** Even where multi-select exists (Claude on Web and Android), iOS users are still left out—and third-party Chrome extensions only work on desktop browsers anyway.
5. **Safety matters once you add bulk actions:** Since permanent deletion can't be undone in most of these apps, users understandably hesitate before wiping lots of chats. Confirmation counts and an Archive-first or Undo safety net are important details to design properly.

---

### 2.5 Opportunity Assessment (Connecting Phase 1 & Phase 2)

Looking at my Phase 1 research together with this competitor check makes the direction for **ChatSweep** much clearer:

- **The problem isn't just a small quirk:** In Phase 1, active cleaners in my survey averaged **3.44/5 frustration** (vs. **1.33/5** for passive users), 139 Reddit discussions and 9 OpenAI Developer Community threads asked for better bulk control, and the same gap shows up across Gemini, Perplexity, and Copilot too.
- **Where ChatSweep can genuinely do better:** Instead of stopping at Claude's *bulk delete only* approach, ChatSweep can bring one simple **Select Mode** to ChatGPT that covers **both cleanup and organizing**:
  1. **Bulk delete** selected chats (with clear count confirmation + safety guardrail)
  2. **Bulk archive** selected chats
  3. **Move multiple selected chats into an existing Project**
  4. **Create a new Project directly from selected chats**
- **Next Step:** Take these exact findings into **Phase 3 (Product Definition & PRD)** to turn them into clear user stories, edge cases, and a realistic MVP using MoSCoW prioritization.

[↑ Back to Table of Contents](#table-of-contents)
