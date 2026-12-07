---
title: "Gerrit Webhook Indexing Integration for Jira Cloud"
description: "For a Gerrit webhook indexing integration in Git Integration for Jira Cloud, install the Gerrit webhook plugin and add the integration's Webhook URL with curl."
post_date: "2022-05-04 18:08:18"
post_excerpt: "For a Gerrit webhook indexing integration in Git Integration for Jira Cloud, install the Gerrit webhook plugin and add the integration's Webhook URL with curl."
product: "Git Integration for Jira Cloud"
feature: "Gerrit webhook indexing integration"
content_type: "install"
audience: "admin"
plan_required: "Standard, Advanced"
deployment: "Jira Cloud"
git_host_support: ["Gerrit"]
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-07"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "install", "admin", "Gerrit", "Standard, Advanced"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "integration-guide-gij-cloud"
    nav_label: "Gerrit webhook indexing integration"
    nav_order: 40
    nav_parent: "webhook-indexing-integration-gij-cloud"
    page_type: "content"
    git_hosts: ["gerrit"]
    rank_math_description: "For a Gerrit webhook indexing integration in Git Integration for Jira Cloud, install the Gerrit webhook plugin and add the integration's Webhook URL with curl."
---
<kbd>Last updated: July 2026</kbd>

> **Note:** Webhooks are not built into Gerrit by default. You must install and configure the Gerrit webhook plugin before using webhooks with Git Integration for Jira Cloud.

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

Replace `https://example.com/webhook/url` with your webhook URL from Git Integration for Jira Manage Integration page ➜ **Gerrit Webhook Indexing Integration** ➜ &#9881; ➜ Edit Integration ➜ 'Webhook URL'.

&nbsp;


&nbsp;

## Related Articles

- [GitHub webhook indexing integration](/git-integration-for-jira-cloud/github-webhook-indexing-integration-gij-cloud)
- [GitLab webhook indexing integration](/git-integration-for-jira-cloud/gitlab-webhook-indexing-integration-gij-cloud)
- [Microsoft webhook indexing integration](/git-integration-for-jira-cloud/microsoft-webhook-indexing-integration-gij-cloud)
