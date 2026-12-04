---
title: "Adding Webhooks for Gerrit in Git Integration for Jira Cloud"
description: "Install the Gerrit webhook plugin, then use curl to add a webhook that points to your Git Integration for Jira Cloud indexing triggers URL."
post_date: "2022-05-04 18:59:37"
post_excerpt: "Install the Gerrit webhook plugin, then use curl to add a webhook that points to your Git Integration for Jira Cloud indexing triggers URL."
product: "Git Integration for Jira Cloud"
feature: "Adding webhooks for Gerrit"
content_type: "install"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["Gerrit"]
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "install", "admin", "Gerrit"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Adding Indexing Triggers for Gerrit"
    nav_order: 70
    nav_parent: "indexing-triggers-gij-cloud"
    page_type: "content"
    git_hosts: ["gerrit"]
    rank_math_description: "Install the Gerrit webhook plugin, then use curl to add a webhook that points to your Git Integration for Jira Cloud indexing triggers URL."
---
<kbd>Last updated: March 2026</kbd>

Webhooks are not built into Gerrit by default. You must install and configure the Gerrit webhook plugin before using webhooks with Git Integration for Jira Cloud.

&nbsp;
* * *
&nbsp;

## Install the Webhook Plugin

Install Gerrit with the webhook plugin from [https://gerrit.googlesource.com/plugins/webhooks/](https://gerrit.googlesource.com/plugins/webhooks/).

&nbsp;

## Configure Webhooks

### List Projects (Repositories)

```powershell
curl http(s)://your.org.com:8080/projects/?d
```

### Check Enabled Webhooks

```powershell
curl http(s)://your.org.com:8080/config/server/webhooks~projects/MyTestRepo/remotes
```

### Add a Webhook

```powershell
curl --user username:password -H 'Content-Type: application/json' -X PUT -d @webhook.json http(s)://your.org.com:8080/a/config/server/webhooks~projects/MyTestRepo/remotes/bbb-webhook
```

Create a `webhook.json` file:

```json
{
   "url" : "https://example.com/webhook/url",
   "maxTries" : 3,
   "sslVerify": true
}
```

Replace `https://example.com/webhook/url` with your webhook URL from Git Integration for Jira ➜ **Indexing triggers**.

&nbsp;

## Trigger Webhooks Manually

Create a webhook trigger for individual repositories. Use this with continuous integration services.

### Required Headers

| Header | Value |
|--------|-------|
| `x-bbb-webhook-type` | `PUSH` |
| `Content-Type` | `application/json` |

### Optional Headers

| Header | Description |
|--------|-------------|
| `x-bbb-webhook-id` | Any string representing the request ID |

### Examples

**Basic request:**

```powershell
curl -H 'x-bbb-webhook-type: push' -H 'content-type: application/json' -X POST -d @payload.json https://webhook/url
```

**Request with ID:**

```powershell
curl -H 'x-bbb-webhook-type: push' -H 'x-bbb-webhook-id: id-string' -H 'content-type: application/json' -X POST -d @payload.json https://webhook/url
```

### Payload Format

Create a `payload.json` file:

```json
{  
    "origin": "repository-origin"
}
```

Replace `repository-origin` with your repository's origin URL.
