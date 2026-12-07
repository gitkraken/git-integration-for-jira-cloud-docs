---
title: "SSL Verify in Git Integration for Jira Cloud"
description: "SSL Verify in Git Integration for Jira Cloud is enabled by default and can be turned off for a private git server with a custom SSL certificate."
post_date: "2022-05-04 16:22:04"
post_excerpt: "SSL Verify in Git Integration for Jira Cloud is enabled by default and can be turned off for a private git server with a custom SSL certificate."
product: "Git Integration for Jira Cloud"
feature: "SSL verify"
content_type: "security"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "security"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "SSL verify"
    nav_order: 50
    nav_parent: "managing-integration-or-repository-configuration-gij-cloud"
    page_type: "content"
    rank_math_description: "SSL Verify in Git Integration for Jira Cloud is enabled by default and can be turned off for a private git server with a custom SSL certificate."
---
<kbd>Last updated: March 2026</kbd>

The **SSL Verify** setting in Git Integration for Jira Cloud controls whether the app verifies SSL certificates when it connects to a git server. Access this setting at the following locations on the Manage Git repositories page:

<ul style='line-height:2;'>
    <li>
        <b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 0 0 5px; font-size: small;'>EXISTING INTEGRATION</b> <img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ <b>Edit integration</b>.
    </li>
    <li>
        <b style='background-color:#DEE0E5; padding:1px 5px; color:#44516C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING REPOSITORY</b> <img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ <b>Edit repository</b>.
    </li>
    <li><b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 0 0 5px; font-size: small;'>EXISTING INTEGRATION</b> <b style='background-color:#DEE0E5; padding:1px 5px; color:#44516C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING REPOSITORY</b> Under the <b>Integration/Repository</b> column ➜ click an integration or repository URL name.
    </li>
</ul>

If this setting is not displayed, the git host service does not support this feature. For example, SSL Verify is not available for git services such as:

*   GitHub.com
*   GitLab.com
*   Azure/VSTS
*   AWS CodeCommit
*   Bitbucket.org

SSL Verify is available for the following integrations:

*   GitHub Enterprise
*   GitLab CE/EE
*   Azure DevOps Server/TFS
*   Gerrit
*   Plain git repository

The **SSL Verify** option is set to `Enabled` by default. If set to `Disabled`, Git Integration for Jira Cloud ignores verification of SSL certificates when connecting to a git server. This is useful for private Git servers that have custom SSL certificates.

<img src='/wp-content/uploads/gij-gitcloud-edit-repo-cfg-ssl-verify.png' style='margin:25px auto;max-width:100%;display:block;' />

> **Note:** The **SSL Verify** setting is available in Jira Server, Data Center, and Jira Cloud. This option is not available for non-fetched repositories.

&nbsp;
* * *

[**Prev:** Edit nested repository settings](/git-integration-for-jira-cloud/edit-nested-repository-settings-gij-cloud/)

[**Next:** View repository indexing logs](/git-integration-for-jira-cloud/view-repository-indexing-logs-gij-cloud)

&nbsp;

### More Related Topics About Managing Repository/Integration Configuration

[Managing integration or repository configuration](/git-integration-for-jira-cloud/managing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Managing integrations via Actions (Jira Cloud)](/git-integration-for-jira-cloud/managing-integrations-via-actions-jira-cloud-gij-cloud/) (Git Integration for Jira Cloud)

[Edit integration settings](/git-integration-for-jira-cloud/edit-integration-gij-cloud/) (Git Integration for Jira Cloud)

[Edit repository settings](/git-integration-for-jira-cloud/edit-repository-gij-cloud/) (Git Integration for Jira Cloud)

[Edit nested repository settings](/git-integration-for-jira-cloud/edit-nested-repository-settings-gij-cloud/) (Git Integration for Jira Cloud)

**SSL verify** (this page)

[View repository indexing logs](/git-integration-for-jira-cloud/view-repository-indexing-logs-gij-cloud/) (Git Integration for Jira Cloud)

[Disconnect an integration or repository configuration](/git-integration-for-jira-cloud/removing-integration-or-repository-configuration-gij-cloud/) (Git Integration for Jira Cloud)

[Disconnect a nested repository configuration](/git-integration-for-cloud/remove-a-nested-repository-gij-cloud/) (Git Integration for Jira Cloud)

[Associating project permissions](/git-integration-for-jira-cloud/associating-project-permissions-gij-cloud/) (Git Integration for Jira Cloud)

<p>&nbsp;</p>
