---
title: "Connecting a Single Git Repository to Jira Cloud"
description: "Connect one git repository to Git Integration for Jira Cloud over HTTPS or SSH by entering its git clone URL in the Quick start integration section."
post_date: "2022-05-04 18:08:18"
post_excerpt: "Connect one git repository to Git Integration for Jira Cloud over HTTPS or SSH by entering its git clone URL in the Quick start integration section."
product: "Git Integration for Jira Cloud"
feature: "Connecting to a Single Git Repository"
content_type: "security"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "security", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "integration-guide-gij-cloud"
    nav_label: "Single Repo Plain Git Connections"
    nav_order: 110
    nav_parent: "integration-guide-gij-cloud"
    page_type: "content"
    card_icon: "git-branch"
    card_color: "purple"
    card_description: "Learn how to connect a single git repository to Jira Cloud using HTTP/HTTPS or SSH protocols with Git Integration for Jira"
    rank_math_description: "Connect one git repository to Git Integration for Jira Cloud over HTTPS or SSH by entering its git clone URL in the Quick start integration section."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud connects a single git repository to Jira over HTTP/HTTPS or SSH, using the repository's git clone URL.

&nbsp;

* * *

&nbsp;

## Connecting via HTTP/HTTPS

An HTTPS connection requires an existing git host repository. Obtain the **HTTPS** git clone URL from the repository home of your git host service. The figure below is an example from GitHub:

![](/wp-content/uploads/gij-github-single-repo-demo-clone-url-2025.png)

To connect a git repository to Jira via the Git Integration for Jira app:

1.  On your Jira dashboard menu, go to Apps ➜ **Git Integration: Manage integrations**.

    ![](/wp-content/uploads/gij-gitcloud-jira-apps-manage-integrations-sel-2025.png)

2.  On the Manage integrations page, click **Add integration.**

    ![](/wp-content/uploads/gij-gitcloud-managed-ui-webhook-idx-setup-2025.png)

3.  On the following screen, at the Quick start integration section of the page:

    ![](/wp-content/uploads/gij-gitcloud-managed-ui-single-repo-sel-https-2025.png)

    *   Click on the **HTTPS** tab.
    *   Enter the git clone URL on the provided box.

4.  Click **Connect** to complete this process.

    *   If prompted, enter login credentials for this repository integration. If 2FA is enabled for this account, enter the personal access token (PAT) for the password instead.

    *   Enable/disable [SSL Verify](/git-integration-for-jira-cloud/ssl-verify-gij-cloud) for this repository integration.

The repository is now connected for use with Jira.

&nbsp;

* * *

&nbsp;

## Connecting via SSH

An SSH connection requires an existing git host repository. Obtain the **SSH** git clone URL from the repository home of your git host service. The figure below is an example from GitHub:

![](/wp-content/uploads/gij-gitcloud-github-clone-repo-url-ssh-2025.png)

To connect a git repository to Jira via the Git Integration for Jira app:

1.  On your Jira dashboard menu, go to **Apps** ➜ **Git Integration: Manage integrations.**

    ![](/wp-content/uploads/gij-gitcloud-jira-apps-manage-integrations-sel-2025.png)

2.  On the Manage integrations page, click **Add integration.**

    ![](/wp-content/uploads/gij-gitcloud-managed-ui-webhook-idx-setup-2025.png)

3.  On the following screen, at the Quick start integration section of the page:

    ![](/wp-content/uploads/gij-gitcloud-managed-ui-single-repo-sel-ssh-2025.png)

    *   Click on the **SSH** tab.
    *   Enter the git clone URL on the provided box.

4.  Click **Connect** to complete this process.

    *   If prompted, enter login credentials for this repository integration. If 2FA is enabled for this account, enter the personal access token (PAT) for the password instead.

    *   Enable/disable [SSL Verify](/git-integration-for-jira-cloud/ssl-verify-gij-cloud) for this repository integration.

The repository is now connected for use with Jira.

&nbsp;

* * *

&nbsp;

## Configuring Repository Settings

You may configure repository settings for this integration via:

*   Manage integration page ➜ ![](/wp-content/uploads/actions-icon.png) Actions ➜ Edit integration ➜ Feature settings.

*   Manage repositories page ➜ ![](/wp-content/uploads/actions-icon.png) Actions ➜ Edit repository ➜ Feature settings.

&nbsp;
* * *
&nbsp;

[**Prev:** Introduction to Git integration](/git-integration-for-jira-cloud/introduction-to-git-integration-gij-cloud)

[**Next:** Setting up weblinks](/git-integration-for-jira-cloud/setting-up-web-links-gij-cloud)

<br>
