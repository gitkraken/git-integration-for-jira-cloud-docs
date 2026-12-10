---
title: "JMESPath Filters for GitHub.com and GitHub Enterprise in Jira Cloud"
description: "Include or exclude GitHub.com and GitHub Enterprise repositories by name in Git Integration for Jira Cloud with example JMESPath filters."
post_date: "2022-05-04 18:33:27"
post_excerpt: "Include or exclude GitHub.com and GitHub Enterprise repositories by name in Git Integration for Jira Cloud with example JMESPath filters."
product: "Git Integration for Jira Cloud"
feature: "GitHub.com | GitHub Enterprise JMESPath filter examples"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["GitHub.com"]
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "GitHub.com"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "GitHub.com | GitHub Enterprise JMESPath filter examples"
    nav_order: 10
    nav_parent: "working-with-jmespath-filters-gij-cloud"
    page_type: "content"
    git_hosts: ["github", "github-enterprise"]
    rank_math_description: "Include or exclude GitHub.com and GitHub Enterprise repositories by name in Git Integration for Jira Cloud with example JMESPath filters."
---
<kbd>Last updated: March 2026</kbd>

&nbsp;

![](/wp-content/uploads/gij-github-mobile-logo-dark.png)

&nbsp;

An optional JMESPath filter can be configured when adding GitHub integration or repositories to Git Integration for Jira Cloud.

&nbsp;

### 1. Contains (include)

```java
[?contains(name, 'git')]
```

This is a filter based on the text in the repository name. It will list repositories with names that contain the word `'git'`. Do note that the declared string format is case-sensitive.

### 2. Starts with or ends with

```java
[?starts_with(name, 'git') || ends_with(name, 'test')]
```

Lists repositories with names that starts with `'git'` or ends with `'test'`.

### 3. Contains (exclude)

```java
[?(!contains(name, 'firstword'))]

[?(!contains(name, 'firstword')) || (!contains(name, 'secondword'))]
```

1 – Lists repositories with names that either do not contain the word `'firstword'`.

2 – Lists repositories with names that either do not contain the words `‘firstword’` OR `‘secondword’`.

> **Note:** The `!condition` must be wrapped in a parenthesis so it won’t invert the whole expression.

&nbsp;

### Git services that support JMESPath filters

*   **GitHub.com \| GitHub Enterprise JMESPath filter examples** (this page)

*   [GitLab.com | GitLab CE/EE JMESPath filter examples](/git-integration-for-jira-cloud/gitlab-com-gitlab-ce-ee-jmespath-filter-examples-gij-cloud)

*   [Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples](/git-integration-for-jira-cloud/microsoft-vsts-tfs-azure-repos-jmespath-filter-examples-gij-cloud)

*   [Bitbucket JMESPath filter examples](/git-integration-for-jira-cloud/bitbucket-jmespath-filter-examples-gij-cloud)
