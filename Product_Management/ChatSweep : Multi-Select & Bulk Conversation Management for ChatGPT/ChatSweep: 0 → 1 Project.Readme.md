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

### 1.3 Research Questions (Interviews & Survey)

To keep things simple and easy for people to actually finish, I kept the survey short (under 2 minutes) and 100% click-only. I also avoided asking leading questions like *"Would you use a bulk-delete feature?"* since people usually say yes to free hypothetical features.

Instead, the questions focus on three things:
- **Context:** Who they are, how often they use ChatGPT, and roughly how many chats they've built up.
- **Current habits & workarounds:** How they handle old chats, whether they use Temporary Chat to avoid clutter, and how often they clean up.
- **Actual friction:** What bothers them most right now, how frustrating it feels overall (1–5 scale), and whether they've noticed other AI tools handling this better.

- **Survey Form:** [Fill out / View the Google Form](https://forms.gle/SWAhin9jLSojLzCB7)
- **Qualitative Interviews:** Planning a few quick, casual 10–15 minute chats alongside the survey to dig into the *why* behind people's habits (since most people skip open-ended text boxes on forms).
