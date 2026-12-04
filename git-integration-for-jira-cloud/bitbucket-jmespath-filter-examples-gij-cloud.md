---
title: "Bitbucket JMESPath Filter Examples for Jira Cloud"
description: "Bitbucket JMESPath filters in Git Integration for Jira Cloud list repositories by name, and they apply to repositories only, not workspaces."
post_date: "2022-05-04 18:33:27"
post_excerpt: "Bitbucket JMESPath filters in Git Integration for Jira Cloud list repositories by name, and they apply to repositories only, not workspaces."
product: "Git Integration for Jira Cloud"
feature: "Bitbucket JMESPath filter examples"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["Bitbucket"]
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "Bitbucket"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Bitbucket JMESPath filter examples"
    nav_order: 40
    nav_parent: "working-with-jmespath-filters-gij-cloud"
    page_type: "content"
    git_hosts: ["bitbucket"]
    rank_math_description: "Bitbucket JMESPath filters in Git Integration for Jira Cloud list repositories by name, and they apply to repositories only, not workspaces."
---
<kbd>Last updated: March 2026</kbd>

&nbsp;

![](/wp-content/uploads/bitbucket-mobile2.png)

&nbsp;

In Git Integration for Jira Cloud, an optional JMESPath filter can be configured when adding Bitbucket integration or repositories.
- <b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px; font-size: small;'>IMPORTANT</b> JMESPath filters are only applied to repositories, not workspaces.

&nbsp;

### 1\. Contains (include)

```java
{values: values[?contains(name, 'myrepo')]}
```

This is a filter based on the text in the repository name. It will list repositories with names that contain the word `'myrepo'`. Do note that the declared string format is case-sensitive.

### 2\. Starts with or ends with

```java
{values: values[?starts_with(name, 'test') || ends_with(name, 'lab')]}
```

Lists repositories with names that starts with `'test'` or ends with `'lab'`.

### 3\. Contains (exclude)

```java
{values: values[?(!contains(name, 'firstword'))]}

{values: values[?(!contains(name, 'firstword')) || (!contains(name, 'secondword'))]}
```

1 – Lists repositories with names that either do not contain the word `'firstword'`.

2 – Lists repositories with names that either do not contain the words `‘firstword’` OR `‘secondword’`.

The `!condition` must be wrapped in a parenthesis so it won’t invert the whole expression.

### 4\. Has repository name

```java
{values: values[?(name == 'repo1name') || (name == 'repo2name')]}
```

Lists repositories with names `'repo1name'` and `'repo2name'`.

&nbsp;

### Git services that support JMESPath filters

*   [GitHub.com | GitHub Enterprise JMESPath filter examples](/git-integration-for-jira-cloud/github-com-github-enterprise-jmespath-filter-examples-gij-cloud)

*   [GitLab.com | GitLab CE/EE JMESPath filter examples](/git-integration-for-jira-cloud/gitlab-com-gitlab-ce-ee-jmespath-filter-examples-gij-cloud)

*   [Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples](/git-integration-for-jira-cloud/microsoft-vsts-tfs-azure-repos-jmespath-filter-examples-gij-cloud)

*   **Bitbucket JMESPath filter examples** (this page)
