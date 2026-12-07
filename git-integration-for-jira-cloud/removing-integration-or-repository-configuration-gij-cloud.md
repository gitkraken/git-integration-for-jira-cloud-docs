---
title: "Disconnecting Integrations or Repositories from Jira Cloud"
description: "When an integration or repository is no longer needed or is broken, disconnect it from the Manage integrations list in Git Integration for Jira Cloud."
post_date: "2022-05-04 16:22:04"
post_excerpt: "When an integration or repository is no longer needed or is broken, disconnect it from the Manage integrations list in Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Disconnecting integrations or repositories"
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
    nav_label: "Removing integration or repository configuration"
    nav_order: 70
    nav_parent: "managing-integration-or-repository-configuration-gij-cloud"
    page_type: "content"
    rank_math_description: "When an integration or repository is no longer needed or is broken, disconnect it from the Manage integrations list in Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

Disconnect a repository or integration if it isn't needed or is broken in the Git Integration for Jira app configuration list.

&nbsp;

&nbsp;

* * *

&nbsp;

## Disconnecting an Integration or Repository

On the Manage integrations page, click **Actions** for the selected integration or repository, then select **Disconnect integration**.

<img src='/wp-content/uploads/gij-gitcloud-actions-disconnect-integration.png' style='margin: 25px 0 35px 0' />

The Disconnect integration confirmation dialog appears.

<img src='/wp-content/uploads/gij-gitcloud-actions-disconnect-integration-dlg-prompt.png' style='display:block;max-width:100%;margin:25px auto 35px auto' />

Click **Disconnect integration** to remove the repository. All associated repositories under this integration are removed from Git Integration for Jira Cloud.

Click **Cancel** to abort this process.

&nbsp;

* * *

&nbsp;

## Disconnecting a Nested Repository

> **Note:** **Note**
>
> You can only disconnect a nested git repository settings if it's a standalone integration.

Go to the **Manage integrations** configuration page and choose a plain git integration with the nested repository to disconnect.

1.  Click &nbsp;<img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ **Disconnect integration**.

    ![](/wp-content/uploads/gij-cloud-nested-repo-disconnect-integration.png)

2.  The following screen appears.

    ![](/wp-content/uploads/gij-cloud-nested-repo-disconnect-repo-prompt.png)

3.  To complete this process, click **Disconnect integration** to remove the git repository settings from the Manage integrations list.

&nbsp;

* * *

&nbsp;

[**Prev:** View repository indexing logs](/git-integration-for-jira-cloud/view-repository-indexing-logs-gij-cloud)

[**Next:** Associating project permissions](/git-integration-for-jira-cloud/associating-project-permissions-gij-cloud)

&nbsp;

### More Related Topics About Managing Repository/Integration Configuration

[Managing integration or repository configuration](/git-integration-for-jira-cloud/managing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Managing integrations via Actions (Jira Cloud)](/git-integration-for-jira-cloud/managing-integrations-via-actions-jira-cloud-gij-cloud/) (Git Integration for Jira Cloud)

[Edit integration settings](/git-integration-for-jira-cloud/edit-integration-gij-cloud/) (Git Integration for Jira Cloud)

[Edit repository settings](/git-integration-for-jira-cloud/edit-repository-gij-cloud/) (Git Integration for Jira Cloud)

[Edit nested repository settings](/git-integration-for-jira-cloud/edit-nested-repository-settings-gij-cloud/) (Git Integration for Jira Cloud)

[SSL verify](/git-integration-for-jira-cloud/ssl-verify-gij-cloud/) (Git Integration for Jira Cloud)

[View repository indexing logs](/git-integration-for-jira-cloud/view-repository-indexing-logs-gij-cloud/) (Git Integration for Jira Cloud)

**Disconnecting integrations or repositories** (this page)

[Associating project permissions](/git-integration-for-jira-cloud/associating-project-permissions-gij-cloud/) (Git Integration for Jira Cloud)

<p>&nbsp;</p>
