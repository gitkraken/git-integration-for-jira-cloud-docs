---
title: "Using the Webhook Indexing Integration Wizard in Jira Cloud"
description: "Copy the Webhook URL and Secret key from the Webhook indexing integration wizard in Git Integration for Jira Cloud into a webhook on your git host."
post_date: "2023-05-01 09:37:08"
post_excerpt: "Copy the Webhook URL and Secret key from the Webhook indexing integration wizard in Git Integration for Jira Cloud into a webhook on your git host."
product: "Git Integration for Jira Cloud"
feature: "Using the Webhook indexing integration wizard"
content_type: "how-to"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "reference"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "Using the Webhook indexing integration wizard"
    nav_order: 30
    nav_parent: "setting-up-integrations-gij-cloud"
    page_type: "content"
    rank_math_description: "Copy the Webhook URL and Secret key from the Webhook indexing integration wizard in Git Integration for Jira Cloud into a webhook on your git host."
---
<kbd>Last updated: March 2026</kbd>

Webhook indexing integration in Git Integration for Jira Cloud enables git servers behind firewalls to send data to Jira. This integration type has limited features, including no branch or pull/merge request creation from Jira.

> **Note:** Supported git host services: GitHub, GitLab, Microsoft, and Gerrit.

&nbsp;

## Step 1: Select a Git Service

1. Go to the **Manage integration** page.
2. Click **Add integration**.
3. Select a supported Git service from the list.

<img src='/wp-content/uploads/gij-gitcloud-managed-ui-integrations-page-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Step 2: Choose Webhook Indexing

1. Click the **Webhook indexing** integration type.
2. Click **Add integration** to proceed.

<img src='/wp-content/uploads/gij-gitcloud-add-new-integration-type-webhook-indexing-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Step 3: Configure Webhooks in Your Git Host

> **Warning:** **Important:** Don't click **Finish** yet! First, set up webhooks in your git host service using the information on this screen.

<img src='/wp-content/uploads/gij-gitcloud-webhook-indexing-data-sample-info-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

1. Copy the **Webhook URL** and **Secret key** from the wizard.
2. Follow the links under **Instructions** for your specific git host.
3. Create a webhook in your git host using the copied information.
4. Return to the wizard and click **Finish**.

> **Tip:** Webhook events from this integration also appear in the indexing triggers log: **Git integration sidebar** ➜ **Indexing triggers** ➜ **Indexing triggers log**.

For detailed information, see [Webhook indexing integration guide](/git-integration-for-jira-cloud/webhook-indexing-integration-gij-cloud/).

&nbsp;
* * *

[**Prev:** Using the Git service integration wizard](/git-integration-for-jira-cloud/using-the-git-service-integration-wizard-gij-cloud/)

[**Next:** Using the Single git repository integration](/git-integration-for-jira-cloud/using-the-single-git-integration-wizard-gij-cloud/)

&nbsp;

## Related Topics

- [Git integration configuration page](/git-integration-for-jira-cloud/git-integration-configuration-page-gij-cloud/)
- [Managing integration or repository configuration](/git-integration-for-jira-cloud/managing-integration-or-repository-configuration-gij-cloud/)
- [Using the Single git integration wizard](/git-integration-for-jira-cloud/using-the-single-git-integration-wizard-gij-cloud/)
- [Using the Git service integration wizard](/git-integration-for-jira-cloud/using-the-git-service-integration-wizard-gij-cloud/)

<p>&nbsp;</p>
