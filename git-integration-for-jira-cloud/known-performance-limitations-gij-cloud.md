---
title: "Known Performance Limitations in Git Integration for Jira Cloud"
description: "If Git Integration for Jira Cloud indexes slowly, check the soft limits for tags, repositories, branches, pull requests, builds, and repository size."
post_date: "2022-05-03 21:39:04"
post_excerpt: "If Git Integration for Jira Cloud indexes slowly, check the soft limits for tags, repositories, branches, pull requests, builds, and repository size."
product: "Git Integration for Jira Cloud"
feature: "Known Performance Limitations"
content_type: "troubleshooting"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "troubleshooting"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "gijc-getting-started"
    nav_label: "Known Performance Limitations"
    nav_order: 30
    nav_parent: "gijc-getting-started"
    page_type: "content"
    card_icon: "gauge"
    card_color: "green"
    card_description: "Soft limits and performance guidelines for Git Integration for Jira Cloud"
    rank_math_description: "If Git Integration for Jira Cloud indexes slowly, check the soft limits for tags, repositories, branches, pull requests, builds, and repository size."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud has soft limits beyond which some customers experience performance issues, such as slow indexing or timeouts when loading development data. The app runs on AWS instances and has fewer configuration options than Git Integration for Jira on a self-hosted Jira instance.

> **Warning:** The thresholds below are guidelines rather than hard limits. In most cases, you can exceed these limits, but depending on severity, this could lead to degraded performance or halted operation. If you experience issues due to exceeding these limits, our support team will suggest alternative configurations, but we cannot guarantee performance or operation when limits are breached.

&nbsp;

## Git Tags

| Limit | Possible Issues |
| :--- | :--- |
| >2,000 | Slow indexing |

&nbsp;

## Total Repositories in an Integration

| Limit | Possible Issues |
| :--- | :--- |
| >2,000 | Slow indexing |
| | Rate limit errors when retrieving PR/Builds/Deployments data during indexing |
| | Long loading times or timeout errors when loading development data |

&nbsp;

## Individual Repository Size

| Limit | Possible Issues |
| :--- | :--- |
| >2 GB | Extended indexing time |
| | Rate limit errors when retrieving PR/Builds/Deployments data during indexing |
| | Long loading times or timeout errors when loading development data |

&nbsp;

## Individual File Size in a Repository

The 2 GB file size limit is a hard limit due to a restriction in an internal component used by Git Integration for Jira. If the file size limit is exceeded, the repository cannot be indexed.

See [Max Object Error](/git-integration-for-jira-cloud/error-while-reindexing-java-heap-space-object-too-large-rejecting-the-pack-gij-cloud) for further details.

| Limit | Possible Issues |
| :--- | :--- |
| >2 GB | Repository will not clone or index |

&nbsp;

## Number of Branches in a Repository

| Limit | Possible Issues |
| :--- | :--- |
| >2,000 | Slow indexing |
| | Rate limit errors when retrieving PR/Builds/Deployments data during indexing |
| | Long loading times or timeout errors when loading development data |

&nbsp;

## Number of Pull/Merge Requests

| Limit | Possible Issues |
| :--- | :--- |
| >2,000 | Slow indexing |
| | Rate limit errors when retrieving PR/Builds/Deployments data during indexing |
| | Long loading times or timeout errors when loading development data |

&nbsp;

## Number of Builds and/or Deployments

| Limit | Possible Issues |
| :--- | :--- |
| >2,000 | Slow indexing |
| | Rate limit errors when retrieving PR/Builds/Deployments data during indexing |
| | Long loading times or timeout errors when loading development data |

<p>&nbsp;</p>
