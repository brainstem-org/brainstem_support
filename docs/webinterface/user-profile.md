---
layout: default
title: User profile
parent: Account and security
grand_parent: Web interface
nav_order: 1
---

# User profile
{: .no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

Your profile page holds your account information, affiliation, preferences and memberships. Open it from the avatar menu in the top-right corner: **Profile & Settings** → **View profile**. The same menu holds the security pages under **Security & access**: **Change password**, **Two-factor authentication**, **API tokens** and **Active sessions**, and the **AI assistant settings** page when the assistant is enabled.

## Profile fields

| Section | Fields |
|---------|--------|
| Account | **Email**, **First name**, **Last name**, **User name in data storage** (the name used for you in file systems and repositories), **Bio** |
| **Affiliation** | **Department**, **Institution**, **City**, **Country** |
| **Professional Links** | **ORCID ID**, **Google Scholar**, **Website** |
| **User preferences** | **Atlas preference** |
| Memberships | **Group memberships**, **Membership invitations**, **Membership requests**, **Project memberships** |

![Your profile: email, name, user name in data storage, bio, affiliation, professional links and preferences, with your group memberships below.]({{site.baseurl}}/assets/images/screenshots/user-profile-page.png){: width="1440" }
{: .screenshot }
*Your profile: email, name, user name in data storage, bio, affiliation, professional links and preferences, with your group memberships below.*

Click **Edit** to change your details. The edit page also lets you upload a profile image (up to 5 MB) and change your email address through **Change email securely**: a confirmation link is sent to the new address and is valid for one hour.

A complete profile with an ORCID helps collaborators recognise you in shared projects. Public user pages show only your image and affiliation.

There are no preferences for time zone, date format, theme or page size.

## Atlas preference

**Atlas preference** sets the brain atlas that is preloaded in the **Atlas** field of procedure and interface forms ("Your atlas preference will be preloaded in forms"). Choose the atlas you work with most, for example the Allen Mouse Common Coordinate Framework. You can still pick another atlas in each form. See [Atlases and coordinates]({{"webinterface/atlases-and-coordinates/"|absolute_url}}).

## Group and project memberships

**Group memberships** lists the groups you belong to with your role: member, **Manager** ("Group managers can invite and remove group members.") or **Owner** ("Group owners can edit group details and assign managers."). Other users can see your membership from the group's page.

**Project memberships** lists the projects you have access to and your level on each: Member (read), Contributor (read and edit), Manager (also manage memberships) or Owner (full control). This list is private. Invitations you have received and requests you have sent appear under **Membership invitations** and **Membership requests**; invitations sent to people without an account expire after 14 days.

Permissions are explained on the [Permissions]({{"datamodel/permissions/"|absolute_url}}) page. How to invite colleagues, answer invitations and leave a project is described in [Sharing and memberships]({{"webinterface/sharing-and-memberships/"|absolute_url}}).

## Active projects

The projects you mark as active act as a global filter across list views, dashboard widgets and forms. They are chosen from the **Manage active projects** dialog in the list toolbar or dashboard tools bar, not on the profile page. See [Active projects]({{"webinterface/list-view/#active-projects"|absolute_url}}).

## API tokens

**Security & access** → **API tokens** opens **API tokens & connected apps**, where you "Manage the access of your scripts, tools and AI apps". The page has two parts: **Active connections**, which lists everything that can act as you, and **Connect with MCP**, the address an AI application is given.

![The API tokens page: Active connections with a read-only personal token (Analysis scripts) and a connected app, each with its access level, and the Connect with MCP panel with the server address.]({{site.baseurl}}/assets/images/screenshots/user-profile-api-token-management.png){: width="1440" }
{: .screenshot }
*The API tokens page: Active connections with a read-only personal token (Analysis scripts) and a connected app, each with its access level, and the Connect with MCP panel with the server address.*

"A personal token is a key you copy into a script or tool. A connected app is one you approved by signing in; it holds no key you can copy."

### Personal tokens
{: .no_toc}

**Personal tokens** lists the tokens you created for the [API]({{"api/"|absolute_url}}) and the [API tools]({{"tools/"|absolute_url}}), and the tokens of command-line tools you signed in to through the browser. Each row shows the token's name, its **Access** (**Read only**, **Read and write** or **Full access**), the end of its key, its expiry date and when it was last used. **Delete** ends its access immediately.

To create one, click **Create token**:

1. Creating a token requires two-factor authentication to be set up ("Set up two-factor authentication before creating an API token.") and a recent confirmation of your identity (**Confirm it's you**; valid for 10 minutes).
2. Enter a **Token name** that identifies the script or integration. It must differ from your other active tokens.
3. Choose the **Access** the script or integration needs; **Read and write** is preselected. See [Access levels]({{"api/#access-levels"|absolute_url}}).

   | **Access** | The form says |
   |---|---|
   | **Read only** | "Reads everything you can read. Changes nothing." |
   | **Read and write** | "Also creates, changes and deletes sessions, subjects, procedures and other records, as a contributor. Not a project or lab resource itself." |
   | **Full access** | "Also changes, deletes and publishes projects and lab resources, and changes who has access, where you are a manager or owner. Choose it only for a script or tool you trust with that." |

4. Click **Create token**.

![A new read-only token (Analysis scripts), shown once after it is created: its name and access level, the token with Copy token, and Done. The token itself is replaced by dots in this picture.]({{site.baseurl}}/assets/images/screenshots/user-profile-token-created.png){: width="681" }
{: .screenshot }
*A new read-only token (Analysis scripts), shown once after it is created: its name and access level, the token with Copy token, and Done. The token itself is replaced by dots in this picture.*

{: .important }
> The token is shown only once, right after you create it: "Copy this token now. You will not be able to see it again after leaving this page." Use **Copy token** and keep it in a safe place; if you lose it, delete it and create a new one.

You can hold up to 10 personal tokens. Each one works until its expiry date, one year after it was created.

### Connected apps
{: .no_toc}

**Connected apps** lists the "AI apps and other apps that you approved by signing in to BrainSTEM". Each row shows the app, its **Access** and when it was connected and last used. An app renews its own access while it is in use and does not count toward the token limit; one left unused for too long is marked **Sign-in lapsed** and has to be connected again from the app. **Disconnect** ends its access immediately; you can reconnect it later.

**Connect with MCP** shows the **MCP server address** with **Copy address**. Add it to your AI application and sign in. The application only reads, unless you allow more when you sign in (see [What a connection may do]({{"api/mcp/#what-a-connection-may-do"|absolute_url}})). See [MCP server]({{"api/mcp/#connecting"|absolute_url}}) and the tutorial [MCP Server and Agent Skills]({{"tutorials/mcp-server/"|absolute_url}}).

**Revoke all access**, at the foot of **Active connections**, deletes every token and disconnects every app at once.

Command-line tools can also sign in through a device flow: the tool shows an 8-character code that you approve in the browser within 15 minutes. The approval page, **Connect a tool to BrainSTEM**, asks for the same **Access** choice as the **Create token** form; **Approve** creates the token and **Deny** creates nothing.

## Two-factor authentication

**Security & access** → **Two-factor authentication** lists your active methods (authenticator app, email) and backup tokens. See [Two-factor authentication]({{"webinterface/two-factor-authentication/"|absolute_url}}).

## Change password

**Change password** asks for your current password, then a new password twice. If you have a two-factor method, a code is required first. A live checklist shows the rules: at least 8 characters with three of uppercase letters, lowercase letters, digits and symbols; not too similar to your personal information; not a commonly used password; and not one of your last 10 passwords.

## Active sessions

**Security & access** → **Active sessions** lists where you are signed in: **Device**, **Location**, **IP Address**, **Login Time**, **Last Activity** and **Session Type** (**Persistent** when you ticked **Keep me signed in**, otherwise **Temporary**). The current session is marked **CURRENT**. **Log out** ends a single session; **Log out of all other devices** ends every session but the current one.

![Active Sessions: the current session and a second one on another device with its Log out button, and Log out of all other devices at the top.]({{site.baseurl}}/assets/images/screenshots/user-profile-sessions.png){: width="1440" }
{: .screenshot }
*Active Sessions: the current session and a second one on another device with its Log out button, and Log out of all other devices at the top.*

### Session lifetime and lockout

| Rule | System default |
|------|----------------|
| Session without **Keep me signed in** | Lasts 12 hours |
| Session with **Keep me signed in** | Lasts 30 days from your last activity, and ends at the latest 365 days after sign-in |
| Failed sign-in attempts | After five failed attempts, sign-in for that account from that address is blocked for one hour |
| Sensitive actions, such as creating an API token | Ask you to confirm your identity again if your last confirmation is more than 10 minutes old |

Your institution's security policy can shorten the session lifetimes, see [Organisation policies]({{"webinterface/two-factor-authentication/#organisation-policies-and-session-lifetimes"|absolute_url}}).

## AI assistant settings

When the AI assistant is enabled, **Profile & Settings** → **AI assistant settings** shows your usage of the shared allowance and lets you add your own provider key. See [AI assistant]({{"webinterface/ai-assistant/"|absolute_url}}).

## Related

- [Two-factor authentication]({{"webinterface/two-factor-authentication/"|absolute_url}}): setting up the methods that tokens and your institution may require
- [Permissions]({{"datamodel/permissions/"|absolute_url}}): what Member, Contributor, Manager and Owner mean on your project memberships
- [Manage Groups]({{"tutorials/managing-groups/"|absolute_url}}): invitations, requests and group roles
- [API]({{"api/"|absolute_url}}): using a personal access token
- [Atlases and coordinates]({{"webinterface/atlases-and-coordinates/"|absolute_url}}): where the **Atlas preference** is used
- [AI assistant]({{"webinterface/ai-assistant/#settings-page"|absolute_url}}): the **AI assistant settings** page
