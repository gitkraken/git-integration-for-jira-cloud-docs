---
title: "Git URL Ports for Jira Cloud"
description: "Allow the default Git URL ports (22 for SSH, 9418 for git, 80 for HTTP, and 443 for HTTPS) through your firewall for Git Integration for Jira Cloud."
post_date: "2022-05-03 15:02:03"
post_excerpt: "Allow the default Git URL ports (22 for SSH, 9418 for git, 80 for HTTP, and 443 for HTTPS) through your firewall for Git Integration for Jira Cloud."
product: "Git Integration for Jira Cloud"
feature: "Git URL Ports"
content_type: "install"
audience: "admin"
plan_required: "all"
deployment: "Jira Cloud"
git_host_support: []
role_required: "Jira Administrator"
version_required: "all"
status: "GA"
last_verified: "2026-03"
tags: ["Git Integration for Jira Cloud", "Jira Cloud", "install", "admin"]
llms_include: true
taxonomy:
    category: git-integration-for-jira-cloud
custom_fields:
    nav_category: "documentation-gij-cloud"
    nav_label: "Git URL Ports"
    nav_order: 30
    nav_parent: "documentation-gij-cloud"
    page_type: "content"
    card_icon: "plug"
    card_color: "blue"
    card_description: "Default port configurations for Git URL protocols"
    rank_math_description: "Allow the default Git URL ports (22 for SSH, 9418 for git, 80 for HTTP, and 443 for HTTPS) through your firewall for Git Integration for Jira Cloud."
---
<kbd>Last updated: March 2026</kbd>

If your Git servers are running through a firewall, configure the firewall to allow Git Integration for Jira Cloud to connect using the URL schemes for git repositories. For authentication issues, make sure to check the correct port for the connection.

Below are the default ports for common git URL protocols:

| **Protocol** | **Default Port** |
| --- | --- |
| ssh:// | port 22 |
| git:// | port 9418 |
| http:// | port 80 |
| https:// | port 443 |

&nbsp;

## Testing Git Connection

Test the git connection and repository URL by doing the following:

1.  Install the git client (or run `sudo apt-get install git`).

2.  Place your SSH key into `~/.ssh`.

3.  Clone the repository (or run `git clone <your_repository_url>`).

Git Integration for Jira will run successfully if the connection test completes without errors.

For detailed information on whitelisting your Git server, see [Allow list (whitelist) BigBrassBand Cloud](/git-integration-for-jira-cloud/allow-list-whitelist-bigbrassband-cloud-gij-cloud).

<p>&nbsp;</p>
