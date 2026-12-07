---
title: "Trusted Users in Git Integration for Jira Cloud"
description: "The Trusted role gives users administrative permissions for Git Integration for Jira Cloud, so they can see every page of the app and invite other users."
post_date: "2022-05-04 17:54:54"
post_excerpt: "The Trusted role gives users administrative permissions for Git Integration for Jira Cloud, so they can see every page of the app and invite other users."
product: "Git Integration for Jira Cloud"
feature: "Trusted Users"
content_type: "security"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "security", "admin"]
llms_include: false
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    rank_math_description: "The Trusted role gives users administrative permissions for Git Integration for Jira Cloud, so they can see every page of the app and invite other users."
---
<kbd>Last updated: March 2026</kbd>

Trusted users have administrative permissions for the Git Integration for Jira app. They can see all pages of the app and invite other users.

&nbsp;
* * *
&nbsp;

## Understand Trusted Users

When you assign the **Trusted** role to a user:

- The user gains administrative permissions for the [Git Integration for Jira Cloud](https://marketplace.atlassian.com/apps/4984/git-integration-for-jira?hosting=cloud&tab=overview) app
- The user can see all pages of the Git Integration app
- The user can invite other users
- Adding this user to the `jira-administrators` group does not change their Git Integration app access because the Trusted role already grants equivalent permissions

Jira administrators can grant the Trusted role when inviting users and can change roles later according to organizational requirements.

&nbsp;

## Invite a User and Assign the Trusted Role

1. Go to ![](/wp-content/uploads/actions-icon.png) **Jira Administration** ➜ **User Management**.

    ![](/wp-content/uploads/gij-gitcloud-jira-admin-user-mgr-menu-access-2025.png)

2. Click **Invite Users**.

    ![](/wp-content/uploads/gij-gitcloud-jira-admin-user-mgr-invite-2025.png)

3. Configure the invitation:

    ![](/wp-content/uploads/gij-gitcloud-jira-admin-invite-users-2025.png)

    - Enter one or more email addresses for the users you want to invite
    - Select **Trusted** from the **Role** dropdown

4. Click **Invite # user(s)** to send the invitations.

&nbsp;

## Change a User's Role

1. Go to ![](/wp-content/uploads/actions-icon.png) **Jira Administration** ➜ **User Management**.

2. Scroll to the user list at the bottom of the page.

    ![](/wp-content/uploads/gij-gitcloud-user-mgr-userlist-2025.png)

3. Locate the user whose role you want to change.

4. Click the role dropdown next to the user's name.

5. Select the new role from the dropdown options.

6. The role change takes effect immediately.
