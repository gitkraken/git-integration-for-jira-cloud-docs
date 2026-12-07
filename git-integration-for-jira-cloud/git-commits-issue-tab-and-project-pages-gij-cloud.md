---
title: "Git Commits Issue Tab and Project Pages in Jira Cloud"
description: "See the git commits linked to a Jira issue or project in Git Integration for Jira Cloud, open a commit's full diff, or change its associated issues."
post_date: "2022-05-04 19:35:45"
post_excerpt: "See the git commits linked to a Jira issue or project in Git Integration for Jira Cloud, open a commit's full diff, or change its associated issues."
product: "Git Integration for Jira Cloud"
feature: "Git Commits Issue Tab and Project Pages (Features)"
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
    nav_category: "features-gij-cloud"
    nav_label: "Git Commits Issue Tab and Project Pages (Features)"
    nav_order: 120
    nav_parent: "features-gij-cloud"
    page_type: "content"
    card_icon: "list-details"
    card_color: "green"
    card_description: "Learn how to view git commits associated with Jira issues and projects using the Git Commits Issue Tab and Project Page"
    rank_math_description: "See the git commits linked to a Jira issue or project in Git Integration for Jira Cloud, open a commit's full diff, or change its associated issues."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud lists the git commits associated with a Jira issue on the Git Commits Issue tab, and those associated with a Jira project on the Git Commits Project Page.

<!-- FEATURES -->

> **Note:** **Features**
>
> - By default, [Git Integration for Jira](https://marketplace.atlassian.com/4984) has the Git Commits Issue and Project Tabs enabled. ([How to disable](#how-can-a-jira-administrator-enable-or-disable-the-git-commits-issue-tabs-and-project-page))
> - By default, [Dev Info for Jira](https://marketplace.atlassian.com/1219270) has the Git Commits Issue and Project Tabs disabled. ([How to enable](#how-can-a-jira-administrator-enable-or-disable-the-git-commits-issue-tabs-and-project-page))

> **Warning:** The **View developer tools** *permission* is required to view the Git Commits Issue Tab and Projects Page. Jira users must also have the **Browse Project** *permissions* to a project associated with a repository to view.

&nbsp;

## Git Commits Issue Tab

The Git Commits Issue tab lists the git commits associated with the Jira issue, grouped by repository and sorted by commit time.

![](/wp-content/uploads/gij-gitcloud-git-commits-issue-tab-1455.png)

&nbsp;

## Git Commits Project Page

The Git Commits Project Page lists the git commits associated with the Jira project, grouped by repository and sorted by commit time.

![](/wp-content/uploads/gij-gitcloud-git-commits-project-page-1455.png)

&nbsp;

## View Full Commit

The View Full Commit button opens a screen that details the source code change in the commit.

![](/wp-content/uploads/gij-gitcloud-gitcommits-diff-change-1455.png)

&nbsp;

## Change Association

The Change association feature allows you to update the Jira issues associated with a commit.

![](/wp-content/uploads/gij-git-cloud-change-association-1455.png)

&nbsp;

## How can a Jira administrator enable or disable the Git Commits Issue Tabs and Project Page?

1. Install the **[Git Integration for Jira](https://marketplace.atlassian.com/4984)** or the **[Dev Info for Jira](https://marketplace.atlassian.com/1219270)** app.

2. Navigate to the **General settings** page of the application.

3. Enable or disable the setting: _**Show Git Commits Issue Tab and Project Page**_.

4. Click the **Update** button.

![](/wp-content/uploads/gij-gitcloud-general-settings-git-commits-issue-project.png)

> **Note:** If you still have a question, reach out to our [Support Desk](https://help.gitkraken.com/git-integration-for-jira-cloud/gij-cloud-contact-support/) or email us at [support@gitkraken.com](mailto:support@gitkraken.com).

&nbsp;

## See more features

- [Deep linking feature](/git-integration-for-jira-cloud/deeplinking-feature-gij-cloud/)
- [CI/CD for Jira Cloud](/git-integration-for-jira-cloud/cicd-getting-started-with-ci-cd-for-jira-gij-cloud/)
- [Git Integration + Jira Automation](/git-integration-for-jira-cloud/git-integration-jira-automation-gij-cloud/)
- [Jira Development Information](/git-integration-for-jira-cloud/jira-issue-page-gij-cloud#jira-development-information)
- [JQL Searching for Commits and Pull Requests](/git-integration-for-jira-cloud/jql-searching-for-commits-and-pull-requests-gij-cloud/)
- [Jira Cloud Smart Commits and Workflow Triggers](/git-integration-for-jira-cloud/smart-commits-gij-cloud#workflow-transitions)
- [Git Roll Up Issue Tab features](/git-integration-for-jira-cloud/git-roll-up-issue-tab-gij-cloud/)
- **Git Commits Issue Tab and Project Pages** (this page)
- [Issue Git Source Code Panel](/git-integration-for-jira-cloud/issue-git-source-code-panel-gij-cloud/)
- [Create branch](/git-integration-for-jira-cloud/create-branch-gij-cloud/)
- [Create pull or merge request](/git-integration-for-jira-cloud/create-pull-or-merge-request-gij-cloud/)
- [Repository Browser](/git-integration-for-jira-cloud/repository-browser-gij-cloud)
- [Classic Indexing Explainer](/git-integration-for-jira-cloud/classic-indexing-explainer-gij-cloud/)
- [Webhook Indexing Explainer](/git-integration-for-jira-cloud/webhook-indexing-explainer-gij-cloud/)
- [Feature matrix of Git Integration for Jira Cloud](/git-integration-for-jira-cloud/feature-matrix-of-git-integration-for-jira-cloud-gij-cloud/)
- [Git Integration Server/Data Center vs Jira Cloud – Feature Comparison](/git-integration-for-jira-cloud/git-integration-server-data-center-vs-jira-cloud-feature-comparison-gij-cloud/)
- [Migrating from Jira Server + Data Center to Jira Cloud](/git-integration-for-jira-cloud/migrating-from-jira-server-data-center-to-jira-cloud-gij-cloud/)
- [User Settings](/git-integration-for-jira-cloud/user-settings-gij-cloud/)
