# ChatSweep: Multi-Select & Bulk Conversation Management for ChatGPT

> A product management case study on bringing multi-select and bulk actions to ChatGPT—letting users delete, organize, and move multiple conversations into Projects in one go.

## Project Overview

**ChatSweep** is an end-to-end product management case study exploring how users manage growing conversation histories in ChatGPT. The project follows a deliberate sequence from problem discovery through validation, design, testing, and post-launch analytics planning.

The initial proposed scope focuses on three core bulk actions:
1. **Bulk Delete** — Select and delete multiple conversations at once.
2. **Move to Existing Project** — Select multiple conversations and move them into an existing Project.
3. **Create New Project from Selection** — Select multiple conversations, create a new Project, and move them into it in one flow.

*Note: These actions are starting hypotheses. The final MVP will be shaped by what the research actually uncovers.*

---

## Project Phases

### Phase 1: Problem Discovery and User Research
**Objective:** Understand how people currently manage their ChatGPT conversations, identify pain points, and establish whether the problem is worth solving.  
**Deliverable:** Research findings and validated problem statement.

* Define research objectives and target user segments based on usage and organization behavior.
* Prepare non-leading research questions covering current workflows, cleanup frequency, difficulties, and workarounds.
* Recruit regular ChatGPT users and gather insights through user interviews and a structured survey.
* Conduct secondary research across public community discussions for recurring requests and existing workarounds.
* Synthesize interview themes and survey distributions to compare differences across user segments.
* Build 2–3 evidence-based user personas and map the existing user journey.
* Write the final research-backed problem statement and assess the opportunity (frequency, severity, affected users, and value).

---

### Phase 2: Product Analysis and Competitor Benchmarking
**Objective:** Understand how existing AI chatbot products manage conversations and identify opportunities to improve the experience.  
**Deliverable:** Competitor benchmarking and opportunity assessment.

* Identify relevant AI chatbot platforms with conversation-history features.
* Study how each handles history navigation, search, folders/Projects, archiving, deletion, and multi-select bulk actions.
* Compare user experience across click counts, discoverability, navigation, and ease of organization.
* Build a feature comparison matrix and document usability gaps and limitations.
* Connect competitor findings with user research to finalize the strongest opportunity.

---

### Phase 3: Product Definition and PRD
**Objective:** Translate research findings into a clearly defined product problem and a manageable MVP.  
**Deliverable:** Final PRD and prioritized MVP requirements.

* Finalize the problem statement, primary and secondary target users, and product goals.
* Define user stories, functional requirements, and non-functional requirements (performance, reliability, usability, data safety).
* Establish acceptance criteria for each requirement.
* Document assumptions, constraints, dependencies, risks, and explicit out-of-scope items.
* Define post-launch success metrics.
* Prioritize requirements using the **MoSCoW** framework (`Must Have`, `Should Have`, `Could Have`, `Won't Have`) and lock the MVP scope.
* Consolidate everything into a complete Product Requirements Document (PRD).

---

### Phase 4: User Flows and Information Architecture
**Objective:** Define how users will navigate and interact with the proposed feature before designing screens.  
**Deliverable:** Existing and proposed user flows.

* Map the existing single-item flows for deleting and moving conversations and highlight friction points.
* Design the proposed end-to-end bulk action flow from opening conversation history to completing an action.
* Detail individual flows for:
  * Selecting, deselecting, and identifying multiple conversations.
  * Bulk deletion, confirmation, and success feedback.
  * Moving selected conversations into an existing Project.
  * Creating a new Project using selected conversations.
* Identify edge cases (no selection, duplicate selection, partial/failed actions, accidental deletion).
* Define navigation and information architecture for selection controls, action menus, and confirmation dialogs.

---

## Phase 5: UI/UX Design and Prototyping ✅
**Objective:** Convert proposed user flows into an interactive desktop web prototype that users can test.  
**Deliverable:** Clickable 17-screen Figma prototype ([open prototype](https://www.figma.com/proto/AYiUNp2t4uo3nRCvpNj5Kj/Chatsweep?node-id=0-1&t=GgMNuANNkGF42XOM-1)).

- Review core UI design principles (consistency, hierarchy, affordances, feedback, accessibility) alongside ChatGPT's native sidebar and Claude-style library/bulk actions.
- Build a unified `1440×900` light-mode desktop flow (`01–17`) covering Home, All chats, Select mode, bulk deletion, move to existing Project, create new Project, archive/undo, processing, cancellation, and deselected states.
- Connect interactive bulk-action happy paths and edge cases in Figma (leaving native single-chat `•••` actions visible for UI realism but unwired).
- Test the prototype internally across key scenarios (`Delete 3`, `Move 3`, `Create & Move`, `Archive + Undo`, and `Select all 10 → Cancel midway`), modal `Cancel` retention, and Incognito view-only access.

---

## Phase 6: Usability Testing
**Objective:** Test whether real users can understand and successfully interact with the proposed solution.  
**Deliverable:** Usability-testing dataset and findings.

- Define testing objectives, target participant criteria, and measurement criteria (completion time, task success, error counts, and assistance needed).
- Prepare pre-test questions, realistic task scenarios, and post-test questions (ease of use, satisfaction, perceived usefulness) in one combined test flow.
- Run a pilot test to catch confusing instructions or prototype issues, then refine before the main study.
- Conduct usability tests, record quantitative and qualitative observations, and collect post-test responses.
- Consolidate observations and responses into one structured dataset ready for Phase 7.

---

## Phase 7: Comparative Analysis and Statistical Testing
**Objective:** Evaluate whether the proposed workflow performs better than the existing workflow in controlled tasks.  
**Deliverable:** Statistical analysis and product validation report.

- Define hypotheses around task completion time, errors, and success; design a within-subject study comparing the existing ChatGPT workflow (**Baseline**) against **ChatSweep** under standardized conditions with counterbalanced task order.
- Collect paired performance data for the baseline one-by-one workflow and reuse Phase 6 prototype data for **ChatSweep**.
- Clean the dataset, run descriptive analysis (averages, medians, completion rates, error counts), and compare paired participant performance.
- Apply appropriate statistical tests (e.g., paired t-test or Wilcoxon signed-rank test for task time; McNemar's test for paired binary success outcomes where applicable).
- Interpret effect sizes, uncertainty, and significance; document limitations (sample size, recruitment bias, prototype vs. production environment); and outline product recommendations.

> *Note: This is a controlled comparative usability study, not a live production A/B test. Faster interaction times reflect workflow efficiency rather than backend processing speed.*

---

## Phase 8: Product Analytics and Event Tracking
**Objective:** Define what data a product team would need to collect if the feature were launched natively.  
**Deliverable:** Product analytics tracking plan and clearly labeled synthetic event dataset.

- Define product KPIs covering feature adoption, completion, abandonment, and failure rates.
- Identify core product events (`bulk_selection_started`, `conversation_selected`, `bulk_delete_clicked`, `bulk_move_clicked`, `project_created`, `bulk_action_completed`, `bulk_action_failed`), define event properties (action type, selected count, status), and map each event to its KPI in a tracking plan.
- Generate a clearly labeled synthetic/simulated event dataset to model post-launch usage.

---

## Phase 9: SQL Analysis and BI Dashboard
**Objective:** Analyze simulated product-event data and communicate product performance through a dashboard.  
**Deliverable:** SQL analysis scripts and interactive BI dashboard.

- Design the relational schema (`users`, `conversations`, `projects`, `product_events`), populate it with synthetic records, and validate data quality.
- Write SQL queries (joins, CTEs, subqueries, window functions) to calculate adoption, completion, failure, and abandonment rates.
- Build a Power BI data model, DAX KPI measures, and dashboard visuals covering:
  - Feature adoption and usage trends
  - Bulk-action breakdown by action type
  - Successful vs. failed actions
  - Conversations selected per operation
  - Action abandonment
- Interpret dashboard findings and translate them into product recommendations.

---

## Phase 10: Final Product Case Study and Portfolio Presentation
**Objective:** Bring together the entire project to demonstrate end-to-end product thinking.  
**Deliverable:** Complete portfolio case study published on GitHub.

- Consolidate and link all phase deliverables (research, competitor benchmarking, PRD, user flows, Figma prototype, usability findings, statistical results, analytics/SQL work, and dashboard visuals) into one cohesive narrative.
- Add an Executive Summary, next-step recommendations, and key takeaways from **Retro & Learnings**.
- Perform final QA on all links, images, headings, and formatting across the repository.

## Disclaimer

This is an independent portfolio project created for educational purposes and is not affiliated with or endorsed by OpenAI. All product-event analytics used in Phases 8–9 are **synthetic/simulated data** and do not represent actual ChatGPT usage data.
