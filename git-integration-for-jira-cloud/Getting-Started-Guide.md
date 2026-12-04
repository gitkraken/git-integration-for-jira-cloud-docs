---
title: "Git Integration for Jira Cloud Admin Getting Started Guide"
description: "Before you configure Git Integration for Jira Cloud, see what it shows in Jira issues and check your team's rules on code cloning and project visibility."
post_date: "2024-08-01 18:07:39"
post_excerpt: "Before you configure Git Integration for Jira Cloud, see what it shows in Jira issues and check your team's rules on code cloning and project visibility."
product: "Git Integration for Jira Cloud"
feature: "Admin Getting Started Guide"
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
    nav_category: "gijc-getting-started"
    nav_label: "Admin Getting Started Guide"
    nav_order: 10
    nav_parent: "gijc-getting-started"
    page_type: "content"
    card_icon: "rocket"
    card_color: "green"
    card_description: "Essential configuration guide for Jira Admins setting up Git Integration for Jira Cloud"
    entry_title: "Admin Getting Started Guide"
    entry_role: "Jira admin"
    entry_desc: "Essential configuration guide for Jira Admins setting up Git Integration for Jira Cloud"
    entry_order: 10
    rank_math_description: "Before you configure Git Integration for Jira Cloud, see what it shows in Jira issues and check your team's rules on code cloning and project visibility."
---
<kbd>Last updated: March 2026</kbd>

## Application Overview

Git Integration for Jira Cloud (GIJ) is designed as a "set it and forget it" application: once a Jira Admin configures it, the app shows commits, branches, and pull/merge requests on each Jira issue whose key they include.

&nbsp;

## What to Expect

GIJ displays commits, branches, and pull/merge requests associated with specific Jira issues. To link items to Jira issues, include the Jira issue key in:

- The commit message
- The branch name
- The pull/merge request title

For more details, see [Linking Git Commits](/git-integration-for-jira-cloud/linking-git-commits-to-jira-issues-gij-cloud/).

### Information Displayed in Jira Issues

![Jira Issue View](/wp-content/uploads/Jira-Issue-Breakdown-2025.png)

**Activity Stream - Git Commits**

1. Git Commits tab in the activity stream, organized by repository
2. Individual commit with the developer who made it
3. Commit message
4. Commit line change summary by file
5. Link to view code diff in Jira

**Git Integration Panel**

6. Options to create a branch or pull request directly from a Jira issue
7. Associated branches and pull requests with status icons

&nbsp;

## Security Restrictions and Policies

Before configuring the application, discuss your team's needs and security requirements. Consider:

- Whether your team has restrictions on third-party applications cloning code
- Whether you need to restrict code visibility between Jira projects

Use [Project Association Permissions](/git-integration-for-jira-cloud/setting-project-permissions-gij-cloud/) to limit visibility between Jira projects. See [Permissions](/git-integration-for-jira-cloud/permissions-gij-cloud/) for details on limiting visibility of GIJ panels and data between Jira users.

&nbsp;

---

[<b style='background-color:#FFFCC3; padding:1px 5px; color:#181D28; border-radius:3px; margin: 0 5px; font-size: medium;'>NEXT</b>](/git-integration-for-jira-cloud/Getting-Started-Guide-App-operations-and-planning) <a href="https://help.gitkraken.com/git-integration-for-jira-cloud/Getting-Started-Guide-App-operations-and-planning/">Application Operations and Integration Structure Planning</a>

<p>&nbsp;</p>
