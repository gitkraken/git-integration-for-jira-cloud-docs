---
title: "Edit Integration Settings in Git Integration for Jira Cloud"
description: "Change an integration's connection settings, feature settings, and chosen repositories in Git Integration for Jira Cloud."
post_date: "2022-05-04 16:22:04"
post_excerpt: "Change an integration's connection settings, feature settings, and chosen repositories in Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Edit integration settings"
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
    nav_label: "Edit integration settings"
    nav_order: 20
    nav_parent: "managing-integration-or-repository-configuration-gij-cloud"
    page_type: "content"
    rank_math_description: "Change an integration's connection settings, feature settings, and chosen repositories in Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

On the Manage integrations page of Git Integration for Jira Cloud, click <img src='/wp-content/uploads/actions-icon.png' style='margin: 0 3px' /> Actions ➜ **Edit integration** for the selected integration to open its configuration page.

![](/wp-content/uploads/gij-gitcloud-manage-integration-actions-edit-cfg-2025.png)

> **Tip:** The displayed options and settings depend on the type of connected git service.

&nbsp;

## Connection Settings

![](/wp-content/uploads/gij-gitcloud-edit-integration-connection-cfg-2025.png)

The connection settings page contains configuration options to manage integration connection and displayed repositories.

Use the following options to configure the selected integration:

| Option | Description |
| :--- | :--- |
| _**Enable this integration**_ | Toggle to enable or disable this integration for use with Jira. |
| _**Reconnect**_ | Click this button to refresh the integration connection and indexing. |
| _**Display Name**_ | This is the name that appears in the Integration column on the Manage integrations page. |
| _Advanced:_  <br>_**Custom API Path**_ | Git Integration for Jira supports this feature for GitHub and GitLab integrations. For more details, see [**Working with Custom API Path**](/git-integration-for-jira-cloud/working-with-custom-api-path-gij-cloud/). |
| _Advanced:_  <br>_**JMESPath Filters**_ | JMESPath is a query language for JSON used to filter API results and limit which repositories are integrated. For more information, see [**Working with JMESPath Filters**](/git-integration-for-jira-cloud/working-with-jmespath-filters-gij-cloud/). |

&nbsp;

## Feature Settings

![](/wp-content/uploads/gij-gitcloud-edit-integration-features-cfg-2025.png)

The Feature settings page contains configuration options related to user and project access, and the indexing triggers URL.

| Option | Description |
| :--- | :--- |
| _**Indexing triggers**_ | This is the automatically-generated webhook URL upon installation of Git Integration for Jira Cloud.<br><br>Use the URL to set up webhook triggers to your git host service, which allows immediate reindex of connected integrations. |
| _**Require User PAT**_ | Enable this option to require users to provide PAT, which is used for branch and merge/pull request creation/deletion (via the developer panel on the Jira issue page). This is a security feature of Git Integration for Jira for git hosts that support two-factor authentication.<br><div class="bbb-callout bbb--tip"><div class="irow"><div class="ilogobox"><span class="logoimg"></span></div><div class="imsgbox">This option requires the <a href='/git-integration-for-jira-cloud/repository-browser-gij-cloud'>Repository Browser</a> feature enabled.</div></div></div><br><div class="bbb-callout bbb--info" style='margin-bottom:0px'><div class="irow"><div class="ilogobox"><span class="logoimg"></span></div><div class="imsgbox">This setting is only available for integrations connected via the <a href='/git-integration-for-jira-cloud/introduction-to-git-integration-gij-cloud/'>Git service integration panel</a>.</div></div></div> |
| _**Project permissions**_ | This feature allows administrators to configure project associations with repositories/integration to restrict which users can view development information. For more information, see [Associating project permissions](/git-integration-for-jira-cloud/associating-project-permissions-gij-cloud/). |

&nbsp;

## Choose Repositories

![](/wp-content/uploads/gij-gitcloud-managed-ui-github-repo-sel-2025.png)

The Choose repositories settings page contains configuration options to manage which repositories to connect to Jira.

Adjacent to the **Search** box are search filters to control which repositories are displayed.

On the panel (highlighted in blue) are selection options for which repositories to connect. Repositories inside an organization can also be included, provided that the current service user has access permissions for these.

In the **Organizations** section, select all or specific repositories to connect to Jira.

* * *

Click **Cancel** to return to the Manage integrations page and discard changes.

Click **Save** to save the changes and apply the integration settings.

&nbsp;
* * *

[**Prev:** Managing integrations via Actions (Jira Cloud)](/git-integration-for-jira-cloud/managing-integrations-via-actions-jira-cloud-gij-cloud/)

[**Next:** Edit repository settings](/git-integration-for-jira-cloud/edit-repository-gij-cloud/)

&nbsp;

### More Related Topics About Managing Repository/Integration Configuration

[Managing integration or repository configuration](/git-integration-for-jira-cloud/managing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Managing integrations via Actions (Jira Cloud)](/git-integration-for-jira-cloud/managing-integrations-via-actions-jira-cloud-gij-cloud/) (Git Integration for Jira Cloud)

**Edit integration settings** (this page)

[Edit repository settings](/git-integration-for-jira-cloud/edit-repository-gij-cloud/) (Git Integration for Jira Cloud)

[Edit nested repository settings](/git-integration-for-jira-cloud/edit-nested-repository-settings-gij-cloud/) (Git Integration for Jira Cloud)

[SSL Verify](/git-integration-for-jira-cloud/ssl-verify-gij-cloud/) (Git Integration for Jira Cloud)

[View repository indexing logs](/git-integration-for-jira-cloud/view-repository-indexing-logs-gij-cloud/) (Git Integration for Jira Cloud)

[Disconnect an integration or repository configuration](/git-integration-for-jira-cloud/removing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Disconnect a nested repository configuration](/git-integration-for-jira-cloud/removing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Associating project permissions](/git-integration-for-jira-cloud/associating-project-permissions-gij-cloud/) (Git Integration for Jira Cloud)

<p>&nbsp;</p>
