---
title: "Azure Repos (VSTS, TFS) JMESPath Filter Examples for Jira Cloud"
description: "Filter the Azure Repos repositories that Git Integration for Jira Cloud lists by name, project, project state, or visibility with a JMESPath expression."
post_date: "2022-05-04 18:33:27"
post_excerpt: "Filter the Azure Repos repositories that Git Integration for Jira Cloud lists by name, project, project state, or visibility with a JMESPath expression."
product: "Git Integration for Jira Cloud"
feature: "Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["Azure DevOps Server"]
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "Azure DevOps Server"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "how-to-articles-gij-cloud"
    nav_label: "Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples"
    nav_order: 30
    nav_parent: "working-with-jmespath-filters-gij-cloud"
    page_type: "content"
    git_hosts: ["azure-devops", "azure-devops-server"]
    rank_math_description: "Filter the Azure Repos repositories that Git Integration for Jira Cloud lists by name, project, project state, or visibility with a JMESPath expression."
---
<kbd>Last updated: March 2026</kbd>

&nbsp;

![](/wp-content/uploads/azure2-logo.png)

&nbsp;

When adding Azure Repos integration or repositories to Git Integration for Jira Cloud, you can configure an optional JMESPath filter.

&nbsp;

### 1\. Contains (include)

`{value:value[?contains(name, 'example')]}`

This is a filter based on text in the repository name. It will list repositories with names containing the word `'example'`. Do note that the declared string format is case-sensitive.

### 2\. Contains (exclude)

`{value:value[?(!contains(name, 'Test'))]}`

The `"!"` expression excludes all repositories with `'test'` in the repository name.

### 3\. Starts with or ends with

`{value:value[?(starts_with(name, 'git')||(ends_with(name, 'test')))]}`

`{value:value[?(starts_with(name, 'git') || (ends_with(name, 'test')))]}`

Lists repositories with names that starts with `'git'` or ends with `'test'`.

### Other examples

`{value:value[?contains(project.state, 'wellFormed')]}`

`{value:value[?contains(project.name, 'test2')]}`

`{value:value[?contains(project.visibility, 'private')]}`

`{value:value[?contains(project.visibility, 'public')]}`

1.  Displays repositories from projects where its state is _completely created and ready to use_.

2.  List all repositories from project named "_**test2**_".

3.  Displays all private repositories.

4.  Displays all public repositories.

&nbsp;

### Git services that support JMESPath filters

*   [GitHub.com | GitHub Enterprise JMESPath filter examples](/git-integration-for-jira-cloud/github-com-github-enterprise-jmespath-filter-examples-gij-cloud)

*   [GitLab.com | GitLab CE/EE JMESPath filter examples](/git-integration-for-jira-cloud/gitlab-com-gitlab-ce-ee-jmespath-filter-examples-gij-cloud)

*   **Microsoft \| VSTS \| TFS \| Azure Repos JMESPath filter examples** (this page)

*   [Bitbucket JMESPath filter examples](/git-integration-for-jira-cloud/bitbucket-jmespath-filter-examples-gij-cloud)
