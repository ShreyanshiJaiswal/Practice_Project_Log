
# Learning to Write Product Requirement Documents (PRDs)

## Introduction

I wanted to understand how PRDs are written and how the entire process of defining a product problem, identifying user needs, and documenting requirements works.

After understanding the basic structure and flow of a PRD, I decided to try writing a few on my own.

### How I selected the topics

I chose topics based on problems I have personally experienced while using products in my day-to-day life. Instead of picking random product ideas, I wanted to work on problems that I could relate to and understand from a user's perspective.

### How I approached the exercise

I started by roughly writing down my thoughts in a notebook and then worked through the different sections of a PRD, including the problem statement, target users, goals, user stories, requirements, acceptance criteria, success metrics, and scope.

I tried to think independently about what should go into each section. Whenever I struggled to understand a particular concept or frame my thoughts correctly, I took feedback and some help from AI to improve my understanding and wording.

The objective was not to create a perfect or industry-ready PRD, but to get familiar with the process as a beginner and understand how to approach product problems logically.

---

# PRD 1: ChatGPT – Multi-Select Feature

## 1. Problem Statement

As a frequent ChatGPT user, I find it tedious to manage, organize, and remove multiple conversations individually from my chat history.

## 2. Target Users

Users who frequently use ChatGPT and have accumulated many conversations, particularly students and working professionals who like to keep their chat history organized.

## 3. Goal

Make it easier and faster for users to manage their chat history by allowing them to select multiple conversations at once and perform actions on them.

## 4. User Stories

**1. Efficiency**

As a user, I want to multi-select chats so that I can delete them in one click instead of deleting them individually.

**2. Organization**

As a user, I want to remove unnecessary chats so that I can keep my chat history organized and easier to navigate.

**3. Discoverability**

As a user, I want to remove irrelevant chats so that I can find and manage my important conversations more easily.

**4. Project Organization**

As a user, I want to easily identify relevant conversations so that I can organize them into the appropriate Projects at once.

## 5. Requirements

**1. Multi-Select**

Users should be able to select multiple conversations at once.

**2. Bulk Actions**

After selecting conversations, users should be able to:

- Delete selected conversations.
- Move selected conversations to an existing Project.
- Create a new Project using selected conversations.

**3. Performance / Selection Constraint**

Limit the number of chats selected at once to maintain performance and reliability.

## 6. Acceptance Criteria

1. Users can select multiple conversations without errors or the interface becoming unresponsive.

2. Users can perform bulk actions such as deleting, moving to an existing Project, or creating a new Project after selecting multiple conversations.

3. The selected action is applied to all selected conversations successfully.

4. The system does not incorrectly trigger an "attempting too many actions" error when the user performs a supported bulk action.

5. The bulk action should be completed within a reasonable amount of time, without unnecessary delays or the interface becoming unresponsive.

## 7. Success Metrics

**1. Feature Adoption Rate**

Percentage of active users who use the bulk management feature.

**2. Successful Action Rate**

Percentage of bulk actions that are completed successfully, such as delete, move, or create Project, without errors.

**3. Repeat Usage Rate**

Percentage of users who use the feature again after their first use.

## 8. Out of Scope

**1. Bulk Actions on Individual Messages**

The feature applies to entire conversations, not individual messages within a conversation.

**2. Automatic AI-Based Organization**

The system will not automatically decide which Project a conversation belongs to.

**3. Bulk Editing of Chat Titles**

Renaming multiple conversations is not included in this feature.

**4. Bulk Export / Download of Conversations**

Exporting or downloading multiple conversations is outside the scope of this feature.

**5. Automatic Deletion Based on Age or Inactivity**

The system will not delete conversations automatically. The user must explicitly select the conversations and initiate the action.

---

# PRD 2: Improving Brand-Specific Search on E-commerce Platforms

## 1. Problem Statement

As a user searching for a specific brand, I find it difficult to quickly identify relevant products when search results contain products from multiple other brands.

## 2. Target Users

Online shoppers who frequently search for products from a specific brand and want to quickly find products from that brand.

This includes frequent e-commerce users across different age groups.

## 3. Goal

Make brand-specific search results more relevant and easier for users to navigate while still allowing opportunities for product discovery.

## 4. User Stories

**1. Relevance**

As a user, I want search results to prioritize the brand I searched for so that I can quickly find the products I'm looking for.

**2. Reduce Effort**

As a user, I want to easily identify products from the brand I searched for so that I don't have to spend extra time looking through irrelevant results.

## 5. Requirements

**1. Brand Relevance**

Search results should prioritize products from the brand specified by the user.

**2. Product Relevance**

Results should match the specific product/category searched for.

Example:

`Nike shoes` → Nike shoes, not Nike sweaters or sweatpants.

**3. Consistent Brand Filtering**

Brand-specific results should apply whether the user specifies the brand through the search query or the brand filter.

## 6. Acceptance Criteria

**1. Brand-Specific Search**

A brand-specific query returns relevant products from that brand.

**2. Category-Specific Results**

A query such as "Nike shoes" returns Nike shoes, not other Nike products.

**3. Filter-Based Search**

Selecting a brand through the filter returns products from that brand.

**4. Search / Filter Consistency**

Brand selection through search and filters produces appropriately consistent results.

**5. Result Relevance**

Unrelated products or brands do not unnecessarily occupy the primary results.

**6. Performance**

Results load without errors or significant delay.

## 7. Assumptions

Users are open to alternatives but prefer brand-specific results when their search explicitly specifies a brand.

## 8. Constraints

Alternative products should remain secondary to the primary brand-specific results.

## 9. Risks

**1. Brand Switching**

Users may choose and purchase an alternative brand instead of the brand they originally searched for.

**2. Reduced Discovery**

Over-prioritizing the searched brand may reduce discovery and sales of relevant alternative products.

## 10. Success Metrics

**1. Time to Relevant Product**

Measure whether users find and click a relevant product faster after a brand-specific search.

**2. Search-to-Purchase Conversion Rate**

Measure whether users who perform a brand-specific search are more likely to complete a purchase.

**3. Brand-Specific Search Success**

Measure the percentage of brand-specific searches that result in a relevant product click.

**4. Feature Usage**

Measure how often users use the improved brand-specific search experience.

## 11. Out of Scope

**1. Multiple-Category Searches**

Queries combining multiple product categories are not supported in this version.

**2. General Search Improvements**

This PRD focuses only on brand-specific search relevance, not broader improvements to search ranking, recommendations, or discovery.

**3. Automatic Alternative-Brand Recommendations**

The feature will not build a new recommendation system for suggesting alternative brands.

**4. Non-Search Discovery Surfaces**

Changes to homepage recommendations, category pages, or other discovery areas are outside the scope of this PRD.

---

## Learnings from the Exercise

Through these two PRDs, I got an opportunity to practise:

- Identifying problems from my own product experiences.
- Understanding the difference between a problem statement, goal, user story, and requirement.
- Identifying target users based on their behaviour and needs rather than relying only on demographics.
- Converting user problems into functional requirements.
- Writing acceptance criteria to define when a feature is working correctly.
- Understanding assumptions, constraints, and risks.
- Defining measurable success metrics.
- Deciding what should and should not be included in a feature's scope.

These are my initial attempts at writing PRDs as a beginner. I intend to keep practising with different products and problems so that I can gradually improve my product thinking, problem-solving ability, and documentation skills.

