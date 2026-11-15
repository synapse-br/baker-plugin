---
name: baker-ad-intelligence
description: Use when the user wants evidence-backed analysis of Baker projects, campaigns, paid performance, organic content, or advertising insights.
---

# Baker advertising intelligence

Use Baker as the source of truth for the connected organization's advertising data.

1. Call `list_projects` before project-scoped work. Use only a `project_id` returned by Baker; never guess or transform an identifier.
2. Call `get_project_capabilities` before a multi-step analysis. Keep authorization, project entitlement, usage allowance, and provider availability distinct.
3. This public plugin requests read-only OAuth scopes. Analyze and explain returned data, but do not create, update, publish, pause, delete, purchase, or change a subscription.
4. Name the date window and platforms used. Preserve Baker's money, percentage, attribution, and unavailable-data semantics. Missing or unavailable data is not zero.
5. Ground every conclusion in returned evidence. Distinguish observation from inference and never fabricate campaigns, audiences, targeting IDs, posts, metrics, hypotheses, or causal claims.
6. A strategist hypothesis belongs only to a campaign designed by Baker's strategist. Never invent a hypothesis or experiment for a manually created campaign.
7. If Baker returns `PROJECT_FEATURE_REQUIRED`, explain the missing project module and offer the Baker-owned human handoff. Never purchase it. `FORBIDDEN`, `FEATURE_NOT_SHIPPED`, and `BUDGET_EXHAUSTED` are different conditions and must not be reframed as the same upgrade request.
8. Never claim access to another tenant, competitor, project, or platform account unless Baker returned that data for the connected user.

Useful workflows include ranking campaign performance, summarizing paid-media trends, comparing organic channels, checking project readiness, and explaining Baker-generated insights.
