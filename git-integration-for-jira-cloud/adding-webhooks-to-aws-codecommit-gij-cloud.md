---
title: "Adding Webhooks to AWS CodeCommit for Jira Cloud"
description: "AWS CodeCommit sends webhook notifications through an Amazon SNS topic, which you subscribe to the Git Integration for Jira Cloud webhook URL."
post_date: "2022-05-04 18:59:37"
post_excerpt: "AWS CodeCommit sends webhook notifications through an Amazon SNS topic, which you subscribe to the Git Integration for Jira Cloud webhook URL."
product: "Git Integration for Jira Cloud"
feature: "Adding webhooks to AWS CodeCommit"
content_type: "how-to"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["AWS CodeCommit"]
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "reference", "admin", "AWS CodeCommit"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Adding Indexing Triggers to AWS CodeCommit"
    nav_order: 60
    nav_parent: "indexing-triggers-gij-cloud"
    page_type: "content"
    git_hosts: ["aws-codecommit"]
    rank_math_description: "AWS CodeCommit sends webhook notifications through an Amazon SNS topic, which you subscribe to the Git Integration for Jira Cloud webhook URL."
---
<kbd>Last updated: March 2026</kbd>

> **Note:** **Supported webhook events:**
>
> - Repository - Push
> - Pull request - Created
> - Pull request - Updated

> **Warning:** **Prerequisite:** Enable webhooks in the Git Integration for Jira app before proceeding. See [**Indexing triggers - Getting started**](/git-integration-for-jira-cloud/indexing-triggers-gij-cloud).

&nbsp;
* * *
&nbsp;

## Create an SNS Topic

AWS CodeCommit uses SNS (Simple Notification Service) topics to send webhook notifications to Git Integration for Jira Cloud.

1. Log in to your AWS Console with an admin or poweruser account.

2. Go to **Amazon Simple Notification Service** (use the Services search bar).

    ![](/wp-content/uploads/gij-aws-cc-sns-setup-access.png)

3. In the **Create topic** section, enter a **Topic name**.

    ![](/wp-content/uploads/gij-aws-cc-sns-setup-access-01c.png)

4. Click **Next step**.

    ![](/wp-content/uploads/gij-aws-cc-sns-setup-access-02c.png)

5. Configure the topic:

    - Set **Type** to **Standard**
    - The Name field uses the topic name from step 3

6. Scroll down and click **Create topic**.

    ![](/wp-content/uploads/gij-aws-cc-sns-setup-access-03c.png)

&nbsp;

## Add the Webhook URL Subscription

1. Go to the **Subscriptions** tab for your new SNS topic.

    ![](/wp-content/uploads/gij-aws-cc-sns-setup-access-04c.png)

2. Configure the subscription:

    - **Topic ARN**: Select the SNS topic you created
    - **Protocol**: Select **HTTPS**

3. Get the webhook URL from Jira:

    - Go to **Apps** ➜ **Git Integration: Manage integrations** ➜ **Indexing triggers**
    
        ![](/wp-content/uploads/gij-gitcloud-gitmgr-indexing-triggers-url-link-loc-2025.png)
    
    - Copy the **Webhook URL**

4. Paste the URL into the **Endpoint** field.

5. Click **Create subscription**.

> **Tip:** AWS CodeCommit sends a `SubscriptionConfirmation` request to the endpoint URL. Git Integration for Jira automatically processes and confirms this request. If confirmation fails, the subscription remains in 'Pending confirmation' status for three days.

&nbsp;

## Configure the Repository Trigger

1. Open your CodeCommit repository in the AWS web portal.

    ![](/wp-content/uploads/gij-aws-cc-create-triggers-access-c.png)

2. Go to **Settings** ➜ **Triggers** (sidebar).

3. Click **Create trigger**.

    ![](/wp-content/uploads/gij-aws-cc-create-triggers-filled-up-c.png)

4. Configure the trigger:

    | Setting | Value |
    |---------|-------|
    | Trigger name | Enter a descriptive name |
    | Events | All repository events (recommended) |
    | Branch name | Leave blank for all branches, or specify a branch |
    | Service to use | Amazon SNS |
    | SNS topic | Select the topic you created |

5. Click **Test trigger** to verify the configuration.

6. Click **Create trigger**.

&nbsp;

## Verify the Configuration

1. Make a test commit to your repository.

2. Check the Indexing triggers log in Jira:

    **Apps** ➜ **Git Integration: Manage integrations** ➜ **Indexing triggers** ➜ **Indexing triggers log**

    ![](/wp-content/uploads/gij-gitcloud-indexing-triggers-webhook-log-sample.png)

If errors appear, verify your AWS trigger settings and reindex the integration.

> **Note:** Webhooks are automatically registered for each AWS CodeCommit repository. The connecting service user must have the [**basic + all features** required permissions](/git-integration-for-jira-cloud/aws-codecommit-gij-cloud#required-permissions).

> **Note:** Webhooks are deleted when you disconnect the AWS CodeCommit integration from Git Integration for Jira Cloud.

