---
title: "Using the Git Service Integration Wizard in Jira Cloud"
description: "Connect multiple repositories from one git host to Git Integration for Jira Cloud with the Git service integration wizard."
post_date: "2022-05-04 16:22:04"
post_excerpt: "Connect multiple repositories from one git host to Git Integration for Jira Cloud with the Git service integration wizard."
product: "Git Integration for Jira Cloud"
feature: "Using the Git service integration wizard"
content_type: "integration"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "Using the Git service integration wizard"
    nav_order: 10
    nav_parent: "setting-up-integrations-gij-cloud"
    page_type: "content"
    rank_math_description: "Connect multiple repositories from one git host to Git Integration for Jira Cloud with the Git service integration wizard."
---
<kbd>Last updated: March 2026</kbd>

The Git service integration (formerly full feature integration panel) in Git Integration for Jira Cloud contains special integration for specific git hosts, supports multiple connected repositories, and automates git integration.

> **Tip:** We highly recommend this feature for multiple repository configuration.

<br>

## Step 1

On the Manage integrations page, click **Add integration** to start connecting git repositories from your git host service.

<img src='/wp-content/uploads/gij-gitcloud-managed-ui-webhook-idx-setup-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Step 2

Click a git service from the list, then set up the **OAuth** or **PAT** integration type. Click **Connect...** to proceed.

<img src='/wp-content/uploads/gij-gitcloud-managed-ui-sel-git-host-service-page-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Step 3

After the scan completes, select one or more repositories to connect to Jira, then click **Connect repositories**.

<img src='/wp-content/uploads/gij-gitcloud-managed-ui-bitbucket-repo-sel-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Completed Integration

The integration is added to the git integration configuration list.

<img src='/wp-content/uploads/gij-gitcloud-gitmgr-add-new-integration-complete-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

## Other Integration Setup

For more detailed information on specific integration steps for supported git host services, see our [Integration Guides](/git-integration-for-jira-cloud/integration-guide-gij-cloud).

&nbsp;
* * *

[**Prev:** Git integration configuration page](/git-integration-for-jira-cloud/git-integration-configuration-page-gij-cloud)

[**Next:** Using the Webhook indexing integration wizard](/git-integration-for-jira-cloud/webhook-indexing-integration-gij-cloud)

<p>&nbsp;</p>
