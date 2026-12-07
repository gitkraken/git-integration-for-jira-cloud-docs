---
title: "Set Up GitLab Server for Incoming API Calls from Jira Cloud"
description: "Before you add a GitLab server to Git Integration for Jira Cloud, set its external_url so GitLab displays correct repository clone links."
post_date: "2022-05-03 21:22:08"
post_excerpt: "Before you add a GitLab server to Git Integration for Jira Cloud, set its external_url so GitLab displays correct repository clone links."
product: "Git Integration for Jira Cloud"
feature: "Setup GitLab Server to respond to incoming network API calls"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: ["GitLab"]
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration", "GitLab"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "administration-gij-cloud"
    nav_label: "Setup GitLab Server to respond to incoming network API calls"
    nav_order: 20
    nav_parent: "administration-gij-cloud"
    page_type: "content"
    git_hosts: ["gitlab-self-managed"]
    rank_math_description: "Before you add a GitLab server to Git Integration for Jira Cloud, set its external_url so GitLab displays correct repository clone links."
---
<kbd>Last updated: March 2026</kbd>

GitLab needs to know the URL your users reach it at (for example, `http://gitlab.example.com`) to display correct repository clone links. Set this URL as `external_url` on your GitLab server, and then add its repositories to Git Integration for Jira Cloud.

To reconfigure:

1.  Access the GitLab configuration file in `/etc/gitlab/gitlab.rb`.

    ```java
    sudo vi /etc/gitlab/gitlab.rb
    ```

2.  Change the `external_url` value to your GitLab server URL.

    ```java
    external_url "http://gitlab.example.com" #this is the default URL
    external_url "http://X.X.X.X.local/" #change it to your GitLab Server URL
    ```

3.  Run the reconfigure command to make the change take effect.

    ```java
    sudo gitlab-ctl reconfigure
    ```



Read this [**GitLab documentation**](https://docs.gitlab.com/omnibus/settings/configuration.html#configuring-the-external-url-for-gitlab) to know more about configuring the external URL for GitLab.

You should be able to add the GitLab repositories via Git Integration for Jira app ➜ Manage Git repositories:

*   **Full feature integration panel** (recommended for multiple repository integration)

*   **Connect to Git Repository** (single repository or SSH repository integration)

*   **Limited feature connect** (Git – single repository or SSH repository integration)
