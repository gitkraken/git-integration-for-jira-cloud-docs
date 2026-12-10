---
title: "Adding Azure DevOps Server (TFS) Webhooks for Jira Cloud"
description: "Service hooks in Azure DevOps Server send code push and pull request events to the indexing triggers URL in Git Integration for Jira Cloud."
post_date: "2022-05-04 18:59:37"
post_excerpt: "Service hooks in Azure DevOps Server send code push and pull request events to the indexing triggers URL in Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Adding webhooks for Azure DevOps Server | TFS"
content_type: "how-to"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["Azure DevOps Server"]
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "reference", "admin", "Azure DevOps Server"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Adding Indexing Triggers for Azure DevOps Server | TFS"
    nav_order: 30
    nav_parent: "indexing-triggers-gij-cloud"
    page_type: "content"
    git_hosts: ["azure-devops-server"]
    rank_math_description: "Service hooks in Azure DevOps Server send code push and pull request events to the indexing triggers URL in Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

On Azure DevOps Server, create a Web Hooks service hook in your project settings for each event that Git Integration for Jira Cloud should receive.

> **Note:** **Supported webhook events:**
>
> - Code pushed
> - Pull request created
> - Pull request updated
> - Pull request merge attempted

> **Warning:** **Prerequisite:** Enable webhooks in the Git Integration for Jira app before proceeding. See [**Indexing triggers - Getting Started**](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud).

&nbsp;

## Configure Azure DevOps Server Webhooks

1. Log in to your Azure DevOps Server/TFS account and open a project.

    ![](/wp-content/uploads/gij-webhooks-azure-devops-sel-proj-c.png)

2. Go to **Project Settings** ➜ **Service Hooks** (sidebar).

    ![](/wp-content/uploads/gij-cloud-TFS-create-add-new-subscription-c.png)

3. Click **Create subscription**.

4. Scroll down and select **Web Hooks**, then click **Next**.

    ![](/wp-content/uploads/gij-webhooks-azure-devops-triggers-cfg-c.png)

5. Configure the trigger:

    a. Set **Trigger on this type of event** to **Code pushed**
    
    b. Set all **FILTERS** to **Any**
    
    c. Click **Next**

    ![](/wp-content/uploads/gij-webhooks-azure-devops-action-cfg-c.png)

6. Get the webhook URL from Jira:

    - Go to **Apps** ➜ **Git Integration: Manage integrations** ➜ **Indexing triggers**
    
        ![](/wp-content/uploads/gij-gitcloud-gitmgr-indexing-triggers-url-link-loc-2025.png)
    
    - Click the copy icon to copy the complete webhook URL

7. Configure the action settings:

    ![](/wp-content/uploads/gij-cloud-TFS-action-settings-header-etc-c.png)

    | Setting | Value |
    |---------|-------|
    | URL | Paste the webhook URL from step 6 |
    | HTTP header | `X-GIJ-Microsoft-Event:1` |
    | Resource details to send | All |
    | Messages to send | None |
    | Detailed messages to send | None |

    > **Tip:** Setting Messages and Detailed messages to **None** limits data transfer and prevents performance degradation from excessive webhook traffic.

8. Click **Test** to verify the webhook configuration.

    ![](/wp-content/uploads/gij-cloud-TFS-webook-test-verify-c.png)

9. Click **Finish**.

&nbsp;

## Enable Pull Request Webhooks

Create separate service hooks for each pull request event:

1. **Code pushed** (configured above)
2. **Pull request created**
3. **Pull request updated**

Repeat steps 3-9 for each event type, changing only the trigger event in step 5a.

![](/wp-content/uploads/gij-cloud-TFS-webhook-service-hook-list-c.png)
