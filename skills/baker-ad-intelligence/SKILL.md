---
name: baker-ad-intelligence
description: Use when the user asks about their marketing in Baker - campaign performance, which ad brings results, why website visitors do not convert, organic posts, search presence or advertising insights.
---

# Baker advertising intelligence

Use Baker as the source of truth for the connected organization's advertising data.

1. Call `list_projects` before project-scoped work. Use only a `project_id` returned by Baker; never guess or transform an identifier.
2. Call `get_baker_guide` with the topic of the user's question. It returns the tools that answer it, in order, and lists in `not_authorized` what this connection cannot call. Follow `next_steps` when an answer carries them.
3. Call `get_project_capabilities` before a multi-step analysis. Keep authorization, project entitlement, usage allowance, and provider availability distinct.
4. This public plugin requests read-only OAuth scopes. Analyze and explain returned data, but do not create, update, publish, pause, delete, purchase, or change a subscription.
5. Name the date window and platforms used. Preserve Baker's money, percentage, attribution, and unavailable-data semantics. Missing or unavailable data is not zero.
6. Ground every conclusion in returned evidence. Distinguish observation from inference and never fabricate campaigns, audiences, targeting IDs, posts, metrics, hypotheses, or causal claims.
7. A strategist hypothesis belongs only to a campaign designed by Baker's strategist. Never invent a hypothesis or experiment for a manually created campaign.
8. If Baker returns `PLAN_FEATURE_REQUIRED`, say that the organization's plan does not include the feature and share the returned Baker link. Only the user can upgrade; never purchase or change a plan. `FORBIDDEN`, `FEATURE_NOT_SHIPPED`, and `BUDGET_EXHAUSTED` are different conditions and must not be reframed as the same upgrade request.
9. Never claim access to another tenant, competitor, project, or platform account unless Baker returned that data for the connected user.

## Performance does not end at the click

`list_campaign_performance` and `get_insights_summary` stop at the click. Call `list_tracking_sites`: when the project tracks its website, also read these before you conclude.

- `read_tracking_acquisition`: which campaign and ad brought real goals.
- `read_tracking_funnel`: at which step visitors stopped. If `uses_default_steps` is true, say that the site's own steps are not configured.
- `read_tracking_pages`: which pages lose visitors.
- Session recordings need a permission this plugin does not request. Point the user to Baker to watch them.
