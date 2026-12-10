---
title: "Issue Git Source Code Panel in Git Integration for Jira Cloud"
description: "See the commits, branches, pull or merge requests, and tags linked to a Jira issue in the Issue Git Source Code Panel of Git Integration for Jira Cloud."
post_date: "2022-05-04 19:35:45"
post_excerpt: "See the commits, branches, pull or merge requests, and tags linked to a Jira issue in the Issue Git Source Code Panel of Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Issue Git Source Code Panel"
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
    nav_label: "Issue Git Source Code Panel"
    nav_order: 90
    nav_parent: "features-gij-cloud"
    page_type: "content"
    card_icon: "code"
    card_color: "green"
    card_description: "Learn how to view commits, branches, pull requests, and tags in the Issue Git Source Code Panel on Jira issues"
    rank_math_description: "See the commits, branches, pull or merge requests, and tags linked to a Jira issue in the Issue Git Source Code Panel of Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

The Issue Git Source Code Panel in Git Integration for Jira Cloud shows the commits, branches, pull or merge requests, and tags associated with a Jira issue.

> **Note:** **Features**
>
> - By default, [Git Integration for Jira](https://marketplace.atlassian.com/4984) has the Git Source Code Panel enabled. ([How to disable](#how-can-a-jira-administrator-enable-or-disable-the-issue-git-source-code-panel))
> - By default, [Dev Info for Jira](https://marketplace.atlassian.com/1219270) has the Git Source Code Panel disabled. ([How to enable](#how-can-a-jira-administrator-enable-or-disable-the-issue-git-source-code-panel))

> **Warning:** The **View developer tools** *permission* is required to view the Git Source Code Panel (Git integration panel). Jira users must also have the **Browse Project** *permissions* to a project associated with a repository to view.

&nbsp;
* * *
&nbsp;

## Introduction

The Issue Git Source Code Panel displays:

- **Git Commits**: Number of commits and link to [Git Commits Issue Tab](/git-integration-for-jira-cloud/git-commits-issue-tab-and-project-page-gij-cloud), link to [Git Roll Up Issue Tab](/git-integration-for-jira-cloud/git-roll-up-issue-tab-gij-cloud)

- **Branches**: Create branch function, list of branches associated with the Jira issue (Jira issue key must be in branch title)

- **Pull/Merge Requests**: Create pull/merge request function, list of pull/merge requests associated with the Jira issue (Jira issue key must be in PR/MR title), status of pull/merge request

- **Tags**: Git tags associated with the Jira issue (via associated commit). Some products refer to tags as Releases.

&nbsp;

## Git Source Code Panel (old issue view)

![](/wp-content/uploads/gij-git-cloud-oldview-source-code-panel.png)

&nbsp;

## Git Source Code Panel (New issue view & next-gen projects)

The Git Commits Issue tab lists the git commits associated with the Jira issue, grouped by repository and sorted by commit time.

![](/wp-content/uploads/gij-git-cloud-newview-source-code-panel.png)

&nbsp;

## How can a Jira administrator enable or disable the Issue Git Source Code Panel?

1. Install the [Git Integration for Jira](https://marketplace.atlassian.com/4984) or the [Dev Info for Jira](https://marketplace.atlassian.com/1219270) app.

2. Navigate to the **General settings** page of the application.

3. Enable or disable the setting: [Show Git Source Code Panel](/git-integration-for-jira-cloud/general-settings-gij-cloud#issue-git-source-code-panel-setting).

4. Click the **Update** button.

![](/wp-content/uploads/gij-gitcloud-general-settings-git-source-code-panel-1455.png)

&nbsp;

For detailed information about this feature, see [Documentation: Jira Git integration development panel](/git-integration-for-jira-cloud/jira-issue-page-gij-cloud#jira-git-integration-development-panel).

> **Note:** **Contact Us**
>
> If you still have a question, reach out to our [Support Desk](https://help.gitkraken.com/git-integration-for-jira-cloud/gij-cloud-contact-support/) or email us at [support@gitkraken.com](mailto:support@gitkraken.com).

## See more features

- [Deep linking feature](/git-integration-for-jira-cloud/deeplinking-feature-gij-cloud/)
- [CI/CD for Jira Cloud](/git-integration-for-jira-cloud/cicd-getting-started-with-ci-cd-for-jira-gij-cloud/)
- [Git Integration + Jira Automation](/git-integration-for-jira-cloud/git-integration-jira-automation-gij-cloud/)
- [Jira Development Information](/git-integration-for-jira-cloud/jira-issue-page-gij-cloud#jira-development-information)
- [JQL Searching for Commits and Pull Requests](/git-integration-for-jira-cloud/jql-searching-for-commits-and-pull-requests-gij-cloud/)
- [Jira Cloud Smart Commits and Workflow Triggers](/git-integration-for-jira-cloud/smart-commits-gij-cloud#jira-cloud-smart-commits-and-workflow-triggers)
- [Git Roll Up Issue Tab features](/git-integration-for-jira-cloud/git-roll-up-issue-tab-gij-cloud/)
- [Git Commits Issue Tab and Project Pages](/git-integration-for-jira-cloud/git-commits-issue-tab-and-project-pages-gij-cloud/)
- **Issue Git Source Code Panel** (this page)
- [Create branch](/git-integration-for-jira-cloud/create-branch-gij-cloud/)
- [Create pull or merge request](/git-integration-for-jira-cloud/create-pull-or-merge-request-gij-cloud/)
- [Repository Browser – Viewing all repositories](/git-integration-for-jira-cloud/repository-browser-gij-cloud)
- [Classic Indexing Explainer](/git-integration-for-jira-cloud/classic-indexing-explainer-gij-cloud/)
- [Webhook Indexing Explainer](/git-integration-for-jira-cloud/webhook-indexing-explainer-gij-cloud/)
- [Feature matrix of Git Integration for Jira Cloud](/git-integration-for-jira-cloud/feature-matrix-of-git-integration-for-jira-cloud-gij-cloud/)
- [Git Integration Server/Data Center vs Jira Cloud – Feature Comparison](/git-integration-for-jira-cloud/git-integration-server-data-center-vs-jira-cloud-feature-comparison-gij-cloud/)
- [Migrating from Jira Server + Data Center to Jira Cloud](/git-integration-for-jira-cloud/migrating-from-jira-server-data-center-to-jira-cloud-gij-cloud/)
- [User Settings](/git-integration-for-jira-cloud/user-settings-gij-cloud/)
