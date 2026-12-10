---
title: "Setting Project Permissions in Git Integration for Jira Cloud"
description: "Limit which Jira projects can see repository data from a Git Integration for Jira Cloud integration or from a single connected repository."
post_date: "2022-05-04 18:19:32"
post_excerpt: "Limit which Jira projects can see repository data from a Git Integration for Jira Cloud integration or from a single connected repository."
product: "Git Integration for Jira Cloud"
feature: "Setting Project Permissions"
content_type: "concept"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "concept", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Setting Project Permissions"
    nav_order: 30
    nav_parent: "how-to-articles-gij-cloud"
    page_type: "content"
    card_icon: "lock"
    card_color: "amber"
    card_description: "Configure project permissions to control which Jira projects can access Git integration data and repository content"
    rank_math_description: "Limit which Jira projects can see repository data from a Git Integration for Jira Cloud integration or from a single connected repository."
---
<kbd>Last updated: March 2026</kbd>

Project permissions determine which Jira projects can access repository data from a Git Integration for Jira Cloud integration or from an individual connected repository.

| Permission scope | What it controls | Common use case |
| :--- | :--- | :--- |
| Integration-level project permissions | Access to all repositories under an integration | Restrict one git host connection to a specific set of Jira projects |
| Repository-level project permissions | Access to one connected repository | Expose only a single repository to a smaller project subset |
| Jira project permissions | Visibility of Git data inside Jira | Confirm users can still view development information after mapping projects |

&nbsp;
* * *
&nbsp;

## How project permissions work in Git Integration for Jira Cloud

By default, integrations (GitLab, GitHub, etc.) and individual repositories associate with all Jira projects. Jira administrators can limit which projects have access to specific integrations or repositories.

### Affected Features

Project associations control which projects display repository content in:

- Git Commits issue tab
- Git Roll Up issue tab
- Git Source Code issue side panel
- View all repositories page
- Repository Browser: Browse page
- Repository Browser: Commits page
- Repository Browser: Compare page
- Create branch issue dialog
- Create pull/merge request issue dialog

> **Note:** Users must have the **View Development Tools** permission in a Jira project to view Git Integration for Jira content.

&nbsp;

## How to configure project permissions for integrations

Limit which Jira projects can access an integration's repositories:

1. Go to **Git** ➜ **Manage Git repositories**.

2. Add a new integration or edit an existing one.

3. Locate the **Project Permissions** setting.

4. Clear **Associate with all projects**.

5. Select one or more Jira projects from the list.

6. Click **Update** to save your changes.

&nbsp;

## How to configure project permissions for individual repositories

Limit which Jira projects can access a specific repository:

1. Go to **Git** ➜ **Manage Git repositories**.

2. Add a new repository or edit an existing one.

3. Locate the **Project Permissions** setting.

4. Clear **Associate with all projects**.

5. Select one or more Jira projects from the list.

6. Click **Update** to save your changes.
