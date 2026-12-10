---
title: "Bitbucket Cloud Webhooks for Git Integration for Jira Cloud"
description: "For Bitbucket Cloud, add a repository webhook with the Git Integration for Jira Cloud secret URL and trigger it on pushes and, optionally, pull requests."
post_date: "2022-05-04 18:59:37"
post_excerpt: "For Bitbucket Cloud, add a repository webhook with the Git Integration for Jira Cloud secret URL and trigger it on pushes and, optionally, pull requests."
product: "Git Integration for Jira Cloud"
feature: "Adding webhooks for Bitbucket Cloud"
content_type: "how-to"
audience: "developer"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["Bitbucket Cloud"]
role_required: "User"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "reference", "developer", "Bitbucket Cloud"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Adding Indexing Triggers for Bitbucket Cloud"
    nav_order: 50
    nav_parent: "indexing-triggers-gij-cloud"
    page_type: "content"
    git_hosts: ["bitbucket"]
    rank_math_description: "For Bitbucket Cloud, add a repository webhook with the Git Integration for Jira Cloud secret URL and trigger it on pushes and, optionally, pull requests."
---
<kbd>Last updated: March 2026</kbd>

A Bitbucket Cloud repository webhook sends pushes, and optionally pull request events, to the Secret URL from Git Integration for Jira Cloud.

> **Note:** **Supported webhook events:**
>
> - Repository - Push
> - Pull request - Created
> - Pull request - Updated

> **Warning:** **Prerequisite:** Enable webhooks in the Git Integration for Jira app before proceeding. See [**Indexing triggers - Getting Started**](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud).

&nbsp;

## Configure Bitbucket Cloud Webhooks

1. Log in to Bitbucket and open your project.

    ![](/wp-content/uploads/gij-webhooks-bitbucket-add-shooks-c.png)

2. Go to **Repository Settings** ➜ **Webhooks** (under WORKFLOW).

3. Click **Add webhook**.

    ![](/wp-content/uploads/gij-webhooks-add-new-whook-bitbucket-dlg-w.png)

4. Configure the webhook:

    - **Title**: Enter a descriptive name for the webhook
    - **URL**: Paste the Secret URL from Git Integration for Jira ➜ **Indexing triggers** page
    
        ![](/wp-content/uploads/gij-gitcloud-gitmgr-indexing-triggers-url-link-loc-2025.png)

5. Under **Triggers**, select one of these options:

    **For commits only:**
    - Select **Repository push**

    **For commits and pull requests (recommended):**
    - Click **Choose from a full list of triggers**
    - Select **Repository** ➜ **Push**
    - Select **Pull Request** ➜ **Created** and **Updated**

6. Click **Save**.

&nbsp;

## Enable Pull Request Webhooks

For pull request events, configure three separate triggers:

1. Repository - **Push** (required)
2. Pull Request - **Created**
3. Pull Request - **Updated**

![](/wp-content/uploads/gij-webhooks-bitbucket-sample.png)
