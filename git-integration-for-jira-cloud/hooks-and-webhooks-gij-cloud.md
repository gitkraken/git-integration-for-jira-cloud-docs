---
title: "Hooks and Webhooks in Git Integration for Jira Cloud"
description: "Configure client-side hooks, server-side hooks, and indexing triggers for Git Integration for Jira Cloud."
post_date: "2022-05-02 17:12:53"
post_excerpt: "Configure client-side hooks, server-side hooks, and indexing triggers for Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Hooks and Webhooks"
content_type: "overview"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "concept"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Hooks and Webhooks"
    nav_order: 40
    nav_parent: "how-to-articles-gij-cloud"
    page_type: "content"
    card_icon: "webhook"
    card_color: "amber"
    card_description: "Configure client-side hooks, server-side hooks, and indexing triggers for Git Integration for Jira Cloud"
    rank_math_description: "Configure client-side hooks, server-side hooks, and indexing triggers for Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud supports client-side and server-side Git hooks that enforce commit policies, and webhooks that trigger near real-time repository indexing.

## Hook Types

### [Configure Client-Side Hooks](/git-integration-for-jira-cloud/commit-msg-hook-gij-cloud)

Set up the **commit-msg** hook as a Python script in developers' local repositories to validate commit messages before they're accepted.

### [Configure Server-Side Hooks](/git-integration-for-jira-cloud/server-side-hook-gij-cloud)

Apply project policies using server-side hooks. These scripts run before and after pushes, requiring Python on the server.

## Indexing Triggers

### [Set Up Indexing Triggers](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud)

Configure webhooks to trigger immediate reindexing of your repositories from remote systems, providing near real-time git data in Jira.
