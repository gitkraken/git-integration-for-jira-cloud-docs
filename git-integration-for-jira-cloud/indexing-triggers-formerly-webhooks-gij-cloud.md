---
title: "Indexing Triggers (formerly Webhooks) in Jira Cloud"
description: "Turn on indexing triggers in Git Integration for Jira Cloud and add the Webhook URL to your git host so repositories reindex as soon as git data changes."
post_date: "2022-05-03 15:02:03"
post_excerpt: "Turn on indexing triggers in Git Integration for Jira Cloud and add the Webhook URL to your git host so repositories reindex as soon as git data changes."
product: "Git Integration for Jira Cloud"
feature: "Indexing triggers (formerly Webhooks)"
content_type: "install"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "install", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "Indexing triggers (formerly Webhooks)"
    nav_order: 170
    nav_parent: "documentation-gij-cloud"
    page_type: "content"
    card_icon: "bolt"
    card_color: "blue"
    card_description: "How to configure indexing triggers for faster repository updates in Git Integration for Jira Cloud"
    rank_math_description: "Turn on indexing triggers in Git Integration for Jira Cloud and add the Webhook URL to your git host so repositories reindex as soon as git data changes."
---
<kbd>Last updated: March 2026</kbd>

Indexing triggers (formerly webhooks) in Git Integration for Jira Cloud enable immediate reindexing of your repositories from remote systems. When your git data changes, triggers send near real-time data to Jira, eliminating the wait for the regular 5-minute polling interval.

Most git providers also support account-level or organization-level webhooks. For details, see [About GitLab Webhooks](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/web_hooks/web_hooks.md).

&nbsp;
* * *
&nbsp;

## Enable Indexing Triggers

1. From your Jira dashboard, go to **Apps** ➜ **Git Integration: Manage Git repositories**.

2. Click **Indexing triggers** in the sidebar.

    ![](/wp-content/uploads/gij-gitcloud-indexing-triggers-loc-new.png)

3. Set **Indexing triggers enabled** to **ON**.

    ![](/wp-content/uploads/gij-gitcloud-indexing-triggers-enable.png)

&nbsp;

## Configure the Webhook URL

Use the **Webhook URL** displayed on the Indexing triggers page to configure webhooks on your remote git host.

The **Secret Key** is a secure, randomly-generated alphanumeric string created when you install Git Integration for Jira. You can generate a new secret token according to your git host's requirements.

**URL format:**

```
<JIRA_BASE_URL>/git/webhook/reindex/<SECRET_KEY>
```

> **Note:** Activating this URL through `GET`, `POST`, or `PUT` triggers reindexing of all repositories when webhooks are enabled.
>
> `DELETE` and `HEAD` methods are not supported.

&nbsp;

## More Information

- [Detailed indexing triggers guide](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud)
- [Create reindex triggers for a single repository](/git-integration-for-jira-cloud/creating-indexing-triggers-for-a-single-repository-gij-cloud)

&nbsp;
* * *

[**Prev:** Reindexing](/git-integration-for-jira-cloud/reindexing-gij-cloud/)

[**Next:** Localization support](/git-integration-for-jira-cloud/localization-support-gij-cloud/)

<p>&nbsp;</p>
