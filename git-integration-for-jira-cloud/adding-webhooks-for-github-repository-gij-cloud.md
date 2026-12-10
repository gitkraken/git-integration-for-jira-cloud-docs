---
title: "Adding Webhooks for GitHub Repositories in Jira Cloud"
description: "Add a GitHub webhook for pushes and pull requests, or let Git Integration for Jira Cloud register it automatically if you connect GitHub as a repository admin."
post_date: "2022-05-04 18:59:37"
post_excerpt: "Add a GitHub webhook for pushes and pull requests, or let Git Integration for Jira Cloud register it automatically if you connect GitHub as a repository admin."
product: "Git Integration for Jira Cloud"
feature: "Adding webhooks for GitHub repository"
content_type: "how-to"
audience: "developer"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["GitHub"]
role_required: "User"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "reference", "developer", "GitHub"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Adding Indexing Triggers for GitHub repository"
    nav_order: 10
    nav_parent: "indexing-triggers-gij-cloud"
    page_type: "content"
    git_hosts: ["github", "github-enterprise"]
    rank_math_description: "Add a GitHub webhook for pushes and pull requests, or let Git Integration for Jira Cloud register it automatically if you connect GitHub as a repository admin."
---
<kbd>Last updated: March 2026</kbd>

Add a webhook to a GitHub repository so Git Integration for Jira Cloud receives its push and pull request events. When the connecting GitHub user is the organization owner or has repository admin rights, Git Integration for Jira Cloud registers these indexing triggers automatically.

> **Note:** **Supported webhook events:**
>
> - Pushes
> - Pull requests

> **Warning:** **Prerequisite:** Enable indexing triggers in the Git Integration for Jira app before proceeding. See [**Indexing Triggers - Getting Started**](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud).

&nbsp;

## Configure GitHub Webhooks

1. Log in to your GitHub account and select a repository.

    ![](/wp-content/uploads/gij-new-github-webhook-setting-page-c1.png)

2. Go to **Settings** ➜ **Webhooks** (sidebar).

3. Click **Add webhook**.

    ![](/wp-content/uploads/gij-web-hooks-github-settings-add-c.png)

4. Configure the webhook:

    - **Payload URL**: Paste the Secret URL from Git Integration for Jira ➜ **Indexing triggers** page
    
        ![](/wp-content/uploads/gij-gitcloud-gitmgr-indexing-triggers-url-link-loc-2025.png)
    
    - **Content type**: Select **application/json**
    - **Secret**: Enter the Secret key from the Indexing triggers page

5. Under **Which events would you like to trigger this webhook?**, select **Just the push event** for commits only.

6. Leave **Active** enabled.

7. Click **Add webhook**.

&nbsp;

## Enable Pull Request Webhooks

To receive both commit and pull request events:

1. Go to your repository's **Settings** ➜ **Webhooks**.

2. Edit your existing webhook or create a new one.

3. Under **Which events would you like to trigger this webhook?**, select **Let me select individual events**.

4. Enable both **Pushes** and **Pull requests**.

    ![](/wp-content/uploads/gij-github-pull-request-event-trigger-webhook.png)

5. Click **Update webhook** or **Add webhook**.

### Event Trigger Options

| Option | Behavior | Recommended |
|--------|----------|-------------|
| Just the push event | Commits only | For basic indexing |
| Send me everything | All events (very verbose) | Not recommended |
| Let me select individual events | Choose Pushes + Pull requests | Recommended for full functionality |

&nbsp;

## Automatic Webhook Registration

Indexing triggers are automatically registered for each GitHub repository connected to Jira Cloud. For automatic registration to work, the connecting GitHub user must be:

- The Organization Owner, OR
- Have repository **ADMIN** rights

> **Note:** Indexing triggers for GitHub are deleted when you disconnect the GitHub integration from Git Integration for Jira Cloud.

> **Note:** Git Integration for Jira indexes only the repositories indicated by the GitHub organization webhook, not all repositories.

