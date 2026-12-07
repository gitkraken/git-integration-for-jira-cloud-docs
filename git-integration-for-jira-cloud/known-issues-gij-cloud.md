---
title: "Known Issues in Git Integration for Jira Cloud"
description: "Known issues in Git Integration for Jira Cloud include a 10,000-repository limit per integration, a 2GB object limit, and SSH limits on Automation triggers."
post_date: "2022-05-02 17:12:53"
post_excerpt: "Known issues in Git Integration for Jira Cloud include a 10,000-repository limit per integration, a 2GB object limit, and SSH limits on Automation triggers."
product: "Git Integration for Jira Cloud"
feature: "Known Issues (GIJ Cloud)"
content_type: "troubleshooting"
audience: "developer"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "User"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "troubleshooting", "developer"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "troubleshooting-articles-gij-cloud"
    nav_label: "Known Issues (GIJ Cloud)"
    nav_order: 10
    nav_parent: "troubleshooting-articles-gij-cloud"
    page_type: "content"
    rank_math_description: "Known issues in Git Integration for Jira Cloud include a 10,000-repository limit per integration, a 2GB object limit, and SSH limits on Automation triggers."
---
<kbd>Last updated: March 2026</kbd>

Git Integration for Jira Cloud has known issues and limitations in repository and object size, Smart Commits, Microsoft integrations, SSH automation, and web linking. The table summarizes each area and its workaround status.

| Issue area | Affected scope | Impact | Workaround status |
| :--- | :--- | :--- | :--- |
| Repository and object size limits | Large integrations or repositories | Performance or data limits | Documented workaround available |
| Smart Commits attribution or duplicate commands | Smart Commit processing | Incorrect attribution or duplicate command handling | Use the documented API or processor choice |
| Microsoft integration edge cases | Azure DevOps or Microsoft integrations | PAT or pull-request behavior issues | Configuration workaround available |
| SSH automation limits | Single SSH repositories with Automation for Jira | Automation triggers do not run | Use HTTPS instead |
| Web-linking and UI issues | Plain Git integrations or sidebar rendering | Delayed updates or stale links | Re-enable integration or wait for Atlassian-side fix |

&nbsp;
* * *
&nbsp;

## Repository limits per integration

Git Integration for Jira Cloud limits the number of connected repositories per integration:

| Git Service | Maximum Repositories |
|-------------|---------------------|
| GitHub | 10,000 |
| GitLab | 10,000 |
| All others | 10,000 |

_Reference: GITCL-1395, GITCL-1846_

&nbsp;

## 2GB object size limit

Git Integration for Jira uses the JGit library, which does not support objects over 2GB in size stored in git repositories.

**Workaround:** Remove large objects from repository history or use Git LFS for large files.

&nbsp;

## Smart Commits user search issue

Some users have smart commits attributed to the app user rather than specific users when user search via email fails.

**Workaround:** Use the assignable users API endpoint:

```
/rest/api/2/user/assignable/search?issueKey=ABC-123
```

_Reference: GITCL-800_

&nbsp;

## Microsoft pull request status updates

Microsoft integrations require all pull requests for configured repositories to be requested each time for status updates. Microsoft's Pull Request APIs do not provide filtering by last changed date/time.

_Reference: GIT-3889_

&nbsp;

## Microsoft PAT organization permission

<b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>IMPORTANT</b>

When creating personal access tokens (PAT) for Microsoft/Azure integrations, select **All accessible organizations**. Otherwise, the integration will not work.

See [Creating Personal Access Tokens](/git-integration-for-jira-cloud/creating-personal-access-tokens-gij-cloud) for instructions.

For more information, see the [official Azure DevOps PAT documentation](https://developercommunity.visualstudio.com/content/problem/902833/azure-devops-personal-access-token-does-).

_Reference: GIT-3978_

&nbsp;

## SSH repository automation triggers

Automation for Jira triggers work with auto-connected integrations and single HTTPS authenticated git repositories, but single repositories authenticated via SSH are not supported by Atlassian Jira Cloud.

See Atlassian bug: [JSWCLOUD-20935](https://jira.atlassian.com/browse/JSWCLOUD-20935)

**Workaround:** Use HTTP/HTTPS connections for single repository git URLs:

| Connection Type | Example | Trigger Support |
|-----------------|---------|-----------------|
| SSH (not supported) | `git@github.com:admin/repo.git` | ❌ |
| HTTPS (supported) | `https://github.com/admin/repo.git` | ✅ |

_Reference: GITCL-1624_

&nbsp;

## Tag loading timeout

Loading tags on integrations with large git history can take a long time. Git Integration for Jira Cloud limits tag loading to **10 seconds** before timing out.

&nbsp;

## Left sidebar loading delay

The Git Integration for Jira app panel in the left sidebar takes up to 10 seconds to load.

![](/wp-content/uploads/gij-left-sidebar-loading-delay-bug-example.png)

Atlassian has opened a [bug ticket](https://ecosystem.atlassian.net/browse/ACJIRA-2415) for this issue.

&nbsp;

## Duplicate Smart Commit commands

When both Atlassian and GitKraken Smart Commit processors are enabled, users see duplicate `#comment` and `#time` commands.

![](/wp-content/uploads/gij-gitcloud-gencfg-dup-smart-commits-sel.png)

| Processor | Commands Supported |
|-----------|-------------------|
| Atlassian | `#comment`, `#time`, `#<transition>` + workflow triggers |
| GitKraken | `#comment`, `#time`, `#<transition>`, `#assign`, `#label` |

**Recommendation:** Use Atlassian processor (default) for workflow trigger support. Use GitKraken processor only if you need `#assign` and `#label` commands.

_Reference: GITCL-1334_

&nbsp;

## Web links not updating

In rare cases, web links for branches and tags do not update automatically after modifying the web-linking template.

**Workaround:**

![](/wp-content/uploads/gij-cloud-disable-reenable-plain-git-repo-via-actions.png)

1. Temporarily disable the affected Plain Git integration.
2. Re-enable the integration to apply the web linking update.

_Reference: GITCL-3981_

