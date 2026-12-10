---
title: "JQL Searching for Commits and Pull Requests in Jira Cloud"
description: "Find Jira issues that have commits or open pull requests from Git Integration for Jira Cloud by using the JQL development fields."
post_date: "2022-05-04 20:10:44"
post_excerpt: "Find Jira issues that have commits or open pull requests from Git Integration for Jira Cloud by using the JQL development fields."
product: "Git Integration for Jira Cloud"
feature: "JQL Searching for Commits and Pull Requests"
content_type: "integration"
audience: "developer"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "User"
version_required: "all"
status: "GA"
last_verified: "2026-08"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "developer", "jql", "pull request", "commit"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "features-gij-cloud"
    nav_label: "JQL Searching for Commits and Pull Requests"
    nav_order: 70
    nav_parent: "features-gij-cloud"
    page_type: "content"
    card_icon: "search"
    card_color: "green"
    card_description: "Learn how to use JQL syntax to search for Jira issues based on commit and pull request activity"
    rank_math_description: "Find Jira issues that have commits or open pull requests from Git Integration for Jira Cloud by using the JQL development fields."
---
<kbd>Last updated: August 2026</kbd>

<!-- FEATURES -->

Use JQL to find Jira issues by the commits and pull requests that Git Integration for Jira Cloud links to them. Access JQL searching via _Issues and Filters_ ➜ **Search Issues**.

> **Warning:** **Limitation**
>
> Only Jira ***Company-managed*** projects support development JQL searching. ***Team-managed*** projects are not currently supported.

&nbsp;

## JQL: Commits

Use the following JQL syntax to locate all Jira issues with at least one commit:

```java
development[commits].all > 0
```

![JQL to find issues with at least one commit](/wp-content/uploads/gij-gitcloud-jql-seach-commit-issues-2.png)

**Example:** Find all issues with more than 15 commits:

```java
development[commits].all > 15
```

&nbsp;

## JQL: Pull Requests

Use the following JQL syntax to locate all Jira issues with at least one pull request:

```java
development[pullrequests].all > 0
development[pullrequests].open > 0 (to search for open pull requests only)
```

![JQL to find issues with at least one pull request](/wp-content/uploads/gij-gitcloud-jql-seach-pull-requests-2.png)

&nbsp;

### Examples

Find all issues with more than 5 open or merged pull requests:

```java
development[pullrequests].all > 5
```

Find all issues with any open pull requests:

```java
development[pullrequests].open > 0
```

> **Tip:** [**More information from Atlassian**](https://confluence.atlassian.com/jirasoftwarecloud/advanced-searching-developer-reference-967312910.html)

&nbsp;

## More related topics on Jira Development Information

- [Development Information Views](/git-integration-for-jira-cloud/development-information-views-gij-cloud)
- **JQL searching for commits and pull requests** (this page)
- [Jira Cloud Smart Commits and Workflow Triggers](/git-integration-for-jira-cloud/jira-cloud-smart-commits-and-workflow-triggers-gij-cloud/)
- [Jira Development Information general settings](/git-integration-for-jira-cloud/jira-development-information-settings-gij-cloud)
