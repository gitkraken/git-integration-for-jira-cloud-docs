---
title: "Git Integration for Jira Cloud User Guide"
description: "With Git Integration for Jira Cloud, Jira users see commits, branches, and pull requests on their issues and create branches or pull requests from Jira."
post_date: "2024-09-25 17:11:54"
post_excerpt: "With Git Integration for Jira Cloud, Jira users see commits, branches, and pull requests on their issues and create branches or pull requests from Jira."
product: "Git Integration for Jira Cloud"
feature: "User Guide - GIJ Cloud"
content_type: "concept"
audience: "developer"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "User"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "concept", "developer"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "gijc-getting-started"
    nav_label: "User Guide"
    nav_order: 20
    nav_parent: "gijc-getting-started"
    page_type: "content"
    card_icon: "user"
    card_color: "green"
    card_description: "End user guide for Git Integration for Jira Cloud - learn how to view and create Git data in Jira"
    entry_title: "User Guide"
    entry_role: "Developer"
    entry_desc: "Learn how to view and create Git data in Jira"
    entry_order: 20
    rank_math_description: "With Git Integration for Jira Cloud, Jira users see commits, branches, and pull requests on their issues and create branches or pull requests from Jira."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud helps Jira users view commits, branches, pull requests, and repository actions directly from Jira Cloud issues and projects. You link Git activity to an issue by including its Jira issue key, create branches or pull requests from the Git Integration panel, and manage your personal settings in **Git Integration: User Settings**.

**Requirements**

- Jira Cloud with Git Integration for Jira Cloud installed
- A Jira project with linked Git repositories
- User access to the Jira issues and projects you want to work in

## How Git Integration for Jira Cloud appears in Jira

In Jira issues, Git information from Git Integration for Jira Cloud appears in the Git Commits tab, the Git Roll Up tab, and the Git Integration panel.

> **Note:** Have an idea for an improvement or want to request a specific feature? Submit a feature request on our [Feature Request Board](https://gitkraken.canny.io/git-integration-for-jira-feedback).

&nbsp;

## How to review Git activity on the Jira issue view

Git Integration for Jira Cloud displays commits, branches, and pull/merge requests associated with a specific Jira issue. To link items to a Jira issue, include the Jira issue key in the commit message, branch name, or pull/merge request title.

See [Linking Git Commits](/git-integration-for-jira-cloud/linking-git-commits-to-jira-issues-gij-cloud/) for more details.

**Breakdown of information provided by GIJ in Jira issues:**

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

The [Git Rollup Tab](/git-integration-for-jira-cloud/git-roll-up-tab-gij-cloud/) shows a summary of files, lines changed, and the developers who made changes associated with the Jira issue.

![Git Rollup Tab](/wp-content/uploads/gij-gitcloud-jira-issue-rollup-tab-2025.png)

&nbsp;

## How linking between Git activity and Jira issues works

GIJ uses the Jira issue key to determine whether repository activity (commits, branches, pull/merge requests) links to any Jira items. Include the Jira issue key in the commit message, branch name, or pull request title. The key can appear anywhere in the message or name.

See [Linking Git Commits to Jira Issues](/git-integration-for-jira-cloud/linking-git-commits-to-jira-issues-gij-cloud/) for more details.

![Jira Issue Key](/wp-content/uploads/Jira-Issue-key-linking-cloud.png)

![Commit Example](/wp-content/uploads/Linking-Commit-example.png)

![Pull request Example](/wp-content/uploads/Pull-Request-Linking-Example.png)

&nbsp;

## How to create a branch from a Jira issue

You can [create branches](/git-integration-for-jira-cloud/create-branch-gij-cloud/) directly from a Jira issue using GIJ.

**To create a branch:**

1. Open the Git Integration panel from the right side of the Jira issue.
2. Click **Create branch**.

![Create Branch 1](/wp-content/uploads/Enduserguide-Cloud-Create-Branch-1-2025.png)

3. Select the repository to create the branch in.
4. Select the source branch.
5. Enter the branch name. Make sure the Jira issue key is included.
6. Click **Create branch**.

![Create Branch 2](/wp-content/uploads/Enduserguide-Cloud-Create-Branch-2-2025.png)

A confirmation popup appears after the branch is created. Click the link to open the newly created branch directly.

&nbsp;

## How to create a pull or merge request from Jira

You can [create pull/merge requests](/git-integration-for-jira-cloud/create-pull-or-merge-request-gij-cloud/) directly from Jira using GIJ.

**To create a pull/merge request:**

1. Open the Git Integration panel from the right side of the Jira issue.
2. Click **Create Pull Request** or **Create Merge Request**.

![Create PR 1](/wp-content/uploads/Enduserguide-Cloud-Creating-PR-1-2025.png)

3. Select the repository.
4. Select the source and target branches.
5. Verify the title contains the Jira issue key.
6. Click **Create pull/merge request**.

![Create PR 2](/wp-content/uploads/Enduserguide-Cloud-Creating-PR-2-2025.png)

A confirmation popup appears after the pull/merge request is created. Click the link to open it directly.

&nbsp;

## How to manage Git Integration for Jira Cloud user settings

GIJ lets you manage your connected apps, default repository, default branch, and personal access tokens through the [GIJ User Settings](/git-integration-for-jira-cloud/user-settings-gij-cloud/) page.

**To access User Settings:**

1. Click your Jira profile picture icon.
2. Select **Git Integration: User Settings**.

![User-Settings](/wp-content/uploads/GIJ-General-Settings-navigation-cloud-2025.png)

### How to manage connected apps

Enable or disable the visibility of GitKraken and GitLens icons in Jira issues. These icons let you open specific Git items in the respective application directly from the issue.

![Connected Apps](/wp-content/uploads/GIJ-Cloud-User-Settings-Connnected-Apps.png)

![Connected Apps - icons](/wp-content/uploads/GIJ-Connected-Apps-Jiraissue-icons-2025.png)

### How to set a default repository

Set a default repository on a per-project basis.

![Default-repo](/wp-content/uploads/GIJ-Cloud-User-Settings-Default-Repo.png)

### How to set a default branch

Set a default branch for a specific repository, configured by Jira project.

![Default-Branch](/wp-content/uploads/GIJ-Cloud-User-Settings-Default-Branch.png)

### How to manage personal access tokens

Manage the personal access tokens used to authenticate your requests to create branches and pull requests directly from Jira. You need to provide a token for each integration.

You can enter an existing personal access token or click the link to create a new token. The link takes you directly to the token creation page for that Git service.

See [Creating Personal Access Tokens](/git-integration-for-jira-cloud/creating-personal-access-tokens-gij-cloud/) for detailed instructions.

![PAT](/wp-content/uploads/GIJ-Cloud-User-Settings-PAT.png)

<p>&nbsp;</p>

