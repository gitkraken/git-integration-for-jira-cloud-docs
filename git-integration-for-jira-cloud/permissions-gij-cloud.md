---
title: "Jira Permissions for Git Integration for Jira Cloud"
description: "Users need the View Development Tools permission to see Git Integration for Jira Cloud commits, branches, and pull requests on Jira issue pages."
post_date: "2022-05-02 17:12:53"
post_excerpt: "Users need the View Development Tools permission to see Git Integration for Jira Cloud commits, branches, and pull requests on Jira issue pages."
product: "Git Integration for Jira Cloud"
feature: "Permissions"
content_type: "integration"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "permissions-gij-cloud"
    nav_label: "Permissions"
    nav_order: 50
    nav_parent: ""
    page_type: "content"
    rank_math_description: "Users need the View Development Tools permission to see Git Integration for Jira Cloud commits, branches, and pull requests on Jira issue pages."
---
<kbd>Last updated: March 2026</kbd>

Users and administrators need the **View Development Tools** permission in Jira to see Git Integration for Jira Cloud commits, branches, and pull requests on Jira issue pages. To view code diffs with the default permission scheme, users must also belong to the `developers` group.

| Access need | Required Jira permission or group | Notes |
| :--- | :--- | :--- |
| View commits, branches, and pull requests on Jira issue pages | `View Development Tools` | Administrators must grant this to themselves too |
| View code diffs with the default Jira permission scheme | Membership in the `developers` group | Applies when the default permission scheme is still in use |
| View Git Integration content for a project | Project-level permissions configured in Jira | Permission names can vary by Jira setup |

## How Git Integration for Jira Cloud permissions affect commit visibility

> **Warning:** Users must have the **View Development Tools** permission to view commit information on issue pages.
>
> Administrators must also grant themselves this permission to view commit information.

Users must belong to the developers group to view code diffs when using the default permission scheme.

![](/wp-content/uploads/gij-gitcloud-jira-view-dev-tools-project-acl.png)

When setting permissions, keep the following in mind:

- Permission names may differ depending on your Jira version.
- Configure project permissions on the project administration page. Different projects may have different permissions.
- The default permission scheme grants access to the app for all members of the **administrators** and **developers** groups. No additional configuration is required in this case.

<p>&nbsp;</p>
