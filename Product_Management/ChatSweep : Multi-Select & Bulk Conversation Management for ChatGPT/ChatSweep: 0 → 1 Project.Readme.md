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

- **Survey Form:** [Fill out / View the Google Form](PASTE_YOUR_GOOGLE_FORM_LINK_HERE)
- **Survey Responses Dataset (`n = 27`):** [ChatSweep PM project (Responses) - Form Responses 1.csv](https://github.com/ShreyanshiJaiswal/Practice_Project_Log/blob/main/Product_Management/ChatSweep%20%3A%20Multi-Select%20%26%20Bulk%20Conversation%20Management%20for%20ChatGPT/ChatSweep%20PM%20project%20(Responses)%20-%20Form%20Responses%201.csv)

---

### 1.4 Secondary Research

To validate whether bulk-management friction shows up unprompted outside my personal network, I analyzed public discussions from **Reddit** and the **OpenAI Developer Community**.

#### A. Reddit Data Collection & Cleaning Funnel (`671 → 139`)
- **Tool used:** Apify **Reddit Scraper Search Fast** (`dataset_reddit-scraper-search-fast_2026-12-23_15-27-32-896.csv`), searching across `r/ChatGPT`, `r/OpenAI`, and `r/ChatGPTPro` for terms around bulk delete, archive, multi-select, folders, and Projects.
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
A single Reddit post rarely talks about just one problem—for example, a user might complain about having no bulk delete *and* link a Chrome extension workaround *and* mention losing chats in Projects. Putting only one category label per row would hide those secondary issues, while duplicating the row would inflate the sample size. Using `True`/`False` flags lets each record stay **one row** while allowing accurate counts and percentages for every theme (`n = 139`,
