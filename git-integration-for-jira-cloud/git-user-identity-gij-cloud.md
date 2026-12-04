---
title: "Git User Identity in Git Integration for Jira Cloud"
description: "Set your git user name and email so Git Integration for Jira Cloud can match your commits to your Jira profile and avatar."
post_date: "2022-05-03 15:02:03"
post_excerpt: "Set your git user name and email so Git Integration for Jira Cloud can match your commits to your Jira profile and avatar."
product: "Git Integration for Jira Cloud"
feature: "Git User Identity"
content_type: "integration"
audience: "all"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "all"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "integration"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "Git User Identity"
    nav_order: 120
    nav_parent: "documentation-gij-cloud"
    page_type: "content"
    card_icon: "id-badge"
    card_color: "blue"
    card_description: "How Git user identity is configured and displayed in Jira"
    rank_math_description: "Set your git user name and email so Git Integration for Jira Cloud can match your commits to your Jira profile and avatar."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud matches the email address in each commit to a Jira user, and shows that user's Jira profile link and avatar when it finds one. A git user can identify themselves on their local computer using the following commands:

```bash
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

Or, for a specific repository:

```bash
$ git config user.name "John Doe"
$ git config user.email johndoe@example.com
```

Every commit is then associated with the configured user information.

Hosting services (like GitHub and Bitbucket, for example) try to match this data in commits with a particular account:

*   **If the email is unknown, the app displays the name from the commit.**
    If there is no Jira user associated with the email, Git Integration for Jira will use the author's name from the commit and display this name without any associated links.

    ![](/wp-content/uploads/gij-git-user-non-matching-email.png)

*   **If an email is configured in the local repository, the account is detected and displayed.**
    Git Integration for Jira uses the email from a commit and searches for a Jira user using this email. If a Jira user is found, the associated link to their Jira profile is displayed with the accompanying Jira avatar beside the name.

    ![](/wp-content/uploads/git-user-matching-email.png)

&nbsp;
* * *

[**Prev:** Viewing commit code diffs](/git-integration-for-jira-cloud/viewing-commit-code-diffs-gij-cloud)

[**Next:** Jira user information card](/git-integration-for-jira-cloud/jira-user-information-card-gij-cloud)

<p>&nbsp;</p>
