---
title: "Using the Single Git Integration Wizard in Jira Cloud"
description: "The single git integration wizard in Git Integration for Jira Cloud connects one repository by its clone URL, with HTTPS credentials or an SSH private key."
post_date: "2022-05-04 16:22:04"
post_excerpt: "The single git integration wizard in Git Integration for Jira Cloud connects one repository by its clone URL, with HTTPS credentials or an SSH private key."
product: "Git Integration for Jira Cloud"
feature: "Using the Single git integration wizard"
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
    nav_label: "Using the Single git integration wizard"
    nav_order: 20
    nav_parent: "setting-up-integrations-gij-cloud"
    page_type: "content"
    rank_math_description: "The single git integration wizard in Git Integration for Jira Cloud connects one repository by its clone URL, with HTTPS credentials or an SSH private key."
---
<kbd>Last updated: March 2026</kbd>

Connect specific single git repositories using Git Integration for Jira.

> **Tip:** Copy the git clone URL from your repository home portal before proceeding.

&nbsp;

### Step 1

On the Manage integrations page, click **Add integration**.

![](/wp-content/uploads/gij-gitcloud-managed-ui-integrations-page-2025.png)

&nbsp;

### Step 2

On the Git hosting service selection screen, use the **Quick start** section by pasting the git clone URL in the provided box (HTTPS or SSH), then click **Connect** to proceed.

You can also click **Plain Git Repository** to connect single git repositories.

<img src='/wp-content/uploads/gij-gitcloud-managed-ui-single-repo-sel-https-2025.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

&nbsp;

### Step 3

Set up the integration depending on the type of git clone URL you are using. Enter the git clone URL into the **Host URL** field. The login form automatically adjusts to the type of URL provided.

&nbsp;

#### 3a. HTTPS Authentication

![](/wp-content/uploads/gij-gitcloud-managed-ui-single-repo-add-new-http-2025.png)

Provide login credentials as required, then click **Add integration** to complete this setup.

> **Tip:** If two-factor authentication is enabled in your git host service account, enter the personal access token as the password.

&nbsp;

### 3b. SSH Authentication

![](/wp-content/uploads/gij-gitcloud-quick-start-plain-git-integration-ssh-2025.png)

Provide SSH credentials as required, then click **Add integration** to complete this setup.

If the [generated SSH key pair](/git-integration-for-jira-cloud/working-with-ssh-keys-gij-cloud) has a passphrase, enter the **Passphrase** for your private key.

> **Note:** The SSH server is the Git server (git service such as GitHub, GitLab, etc.), and the SSH client is the Jira server (in this case, the Jira Cloud instance).

> **Warning:** **SSH**
>
> When setting up repositories with Git Integration for Jira, you need the necessary access permissions on the private key in the Git server to proceed.

&nbsp;

### Setup Complete

After completing the setup, the wizard indexes the git repository to build change history. This completes the setup, and the newly added repository appears in the integration list on the Manage integrations page.

&nbsp;
* * *

[**Prev:** Using the Git service integration wizard](/git-integration-for-jira-cloud/using-the-git-service-integration-wizard-gij-cloud)

[**Next:** Self-signed HTTPS integration](/git-integration-for-jira-cloud/self-signed-https-integration-gij-cloud)

<p>&nbsp;</p>
