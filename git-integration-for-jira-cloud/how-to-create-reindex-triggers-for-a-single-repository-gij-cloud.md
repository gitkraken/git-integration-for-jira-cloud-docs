---
title: "Reindex a Single Repository with a Webhook in Jira Cloud"
description: "Create webhook triggers to reindex a single repository in Git Integration for Jira Cloud."
post_date: "2022-05-04 18:19:32"
post_excerpt: "Create webhook triggers to reindex a single repository in Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "How to Create Reindex Triggers for a Single Repository"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "How to Create Reindex Triggers for a Single Repository"
    nav_order: 50
    nav_parent: "how-to-articles-gij-cloud"
    page_type: "content"
    card_icon: "refresh"
    card_color: "amber"
    card_description: "Create webhook triggers to reindex a single repository in Git Integration for Jira Cloud"
    rank_math_description: "Create webhook triggers to reindex a single repository in Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

Create a webhook that triggers reindexing for a specific repository in Git Integration for Jira Cloud.

## Requirements

Your webhook must meet these criteria:

1. The **`git_http_url`** in the request body must match the **Repository Origin** URL from your Jira git configuration (**Git** ➜ **Manage repositories** ➜ **Actions** ➜ **Edit integration settings**).

2. Set the **Content-Type** request header to **application/json**.

3. Include the webhook secret key from your git configuration page (**Webhooks** section).

## Configure the Webhook

Send a POST request with this JSON body structure:

```json
{
  "repository": {
    "git_http_url": "https://gitlab.com/your-org/your-repo.git"
  }
}
```

Replace `https://gitlab.com/your-org/your-repo.git` with your actual repository URL.

**Example request:**

![](https://bigbrassband.com/images/bbb/webhook-reindex-post-api-json.png)

## Verify the Result

After sending the webhook request, the repository enters the indexing queue. You can verify this on the **Git** ➜ **Manage git repositories** page.
