---
title: "GitLab.com and GitLab CE/EE JMESPath Filter Examples for Jira Cloud"
description: "When you connect GitLab.com or GitLab CE/EE to Git Integration for Jira Cloud, a JMESPath filter can select repositories by name or project tag."
post_date: "2022-05-04 18:33:27"
post_excerpt: "When you connect GitLab.com or GitLab CE/EE to Git Integration for Jira Cloud, a JMESPath filter can select repositories by name or project tag."
product: "Git Integration for Jira Cloud"
feature: "GitLab.com | GitLab CE/EE JMESPath filter examples"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["GitLab CE/EE", "GitLab.com"]
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "GitLab CE/EE", "GitLab.com"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "GitLab.com | GitLab CE/EE JMESPath filter examples"
    nav_order: 20
    nav_parent: "working-with-jmespath-filters-gij-cloud"
    page_type: "content"
    git_hosts: ["gitlab-self-managed", "gitlab"]
    rank_math_description: "When you connect GitLab.com or GitLab CE/EE to Git Integration for Jira Cloud, a JMESPath filter can select repositories by name or project tag."
---
<kbd>Last updated: March 2026</kbd>

&nbsp;

![](/wp-content/uploads/gitlab-mobile-custom1.png)

&nbsp;

Git Integration for Jira Cloud accepts an optional JMESPath filter when you add a GitLab integration or repositories.

&nbsp;

### 1\. Contains (include)

```java
[?contains(name, 'git') || contains(name, 'Slap') || contains(name, 'est')]
```

This is a filter based on text in the repository name. It will list all the repositories that contain the specified names. Do note that the declared string format is case-sensitive.

### 2\. Contains (exclude)

```java
[?(!contains(tag_list, 'largemedia'))]
```

```java
[?(!contains(name, 'firstword'))]
```

```java
[?(!contains(name, 'firstword')) || (!contains(name, 'secondword'))]
```

**1** – Blacklists project tag.

**2** – Lists repositories with names that either do not contain the word `'firstword'`.

**3** – Lists repositories with names that either do not contain the words `'firstword'` OR `'secondword'`.

> **Note:** The `!condition` must be wrapped in a parenthesis so it won’t invert the whole expression.

### 3\. Tags

```java
[?contains(tag_list, 'largemedia')]
```

Whitelists project tag.

> **Note:** **Note!**
>
> GitLab refers to ***project tags*** as tags in the API and in some places in the UI but the actual setting is called **Topics**.

### 4\. Starts with or ends with

```java
[?starts_with(name, 'git') || ends_with(name, 'test')]
```

Lists repositories with names that starts with `'git'` or ends with `'test'`.

### 5\. Exclude projects without repositories

```java
[?!empty_repo]
```

Lists only repositories from projects that have existing repositories.

&nbsp;

### Git services that support JMESPath filters

*   [GitHub.com | GitHub Enterprise JMESPath filter examples](/git-integration-for-jira-cloud/github-com-github-enterprise-jmespath-filter-examples-gij-cloud)

*   **GitLab.com \| GitLab CE/EE JMESPath filter examples** (this page)

*   [Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples](/git-integration-for-jira-cloud/microsoft-vsts-tfs-azure-repos-jmespath-filter-examples-gij-cloud)

*   [Bitbucket JMESPath filter examples](/git-integration-for-jira-cloud/bitbucket-jmespath-filter-examples-gij-cloud)



&nbsp;
&nbsp;
* * *

1 _Logo owned by_ [_GitLab Inc_](https://gitlab.com/) _used under_ [_license_](https://creativecommons.org/licenses/by-nc-sa/4.0/)
