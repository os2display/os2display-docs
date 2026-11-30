# Microsoft 365 administrator guide: OS2display Graph calendar feed

This guide is for the Microsoft Entra ID and Exchange Online administrators who prepare an
application for OS2display's **MS Graph kalender** feed. 

The feed reads room calendars for display. It uses application authentication.


The selection group determines which rooms editors can select, **not** which mailboxes the app is
authorized to read. Group and room-directory read permissions also expose directory information
beyond that group; Exchange mailbox scoping does not narrow those directory permissions.

## 1. Prepare room selection

1. Choose or create an Entra group containing the room mailboxes to expose in OS2display. Keep the
   group dedicated to these rooms where practical.
2. Add the room mailbox objects as **direct members**. Nested group members are not expanded.
3. Check that the rooms appear in the Microsoft Graph room directory and that their member `mail`
   values match the room directory email addresses. Confirm each user member has a nonempty `mail`:
   a single user member without a readable mail value causes the whole room lookup to fail.
4. Record the group's **Object ID** (a GUID) from Entra ID. This is not the group name or email.

The group can be empty, but then OS2display offers no rooms.

## 2. Register the application

1. In the [Microsoft Entra admin center](https://entra.microsoft.com/), open **Identity → Applications
   → App registrations → New registration**.
2. Give it a recognizable name, such as `OS2display calendar feed`. For a deployment within your
   organization, select **Accounts in this organizational directory only**. No redirect URI is
   needed for this feed.
3. Record the **Directory (tenant) ID** and **Application (client) ID** on the Overview page.
4. Under **Certificates & secrets → Client secrets**, create a secret. Record the **Value** securely
   when it is created; it is not the **Secret ID** and cannot be viewed again later.
5. Record the expiry date and assign an owner for rotation. This feed currently supports a client
   secret, not certificate or managed-identity authentication.

Do not enable public-client flows or create a user/password for this feed. Protect the secret like
a password; never send it in ordinary email, tickets, source code or logs.

## 3. Grant Microsoft Graph permissions

In the app registration, open **API permissions → Add a permission → Microsoft Graph → Application
permissions**, and add:

| Application permission | Why |
| --- | --- |
| `GroupMember.Read.All` | Read the configured group's direct membership. |
| `User.ReadBasic.All` | Read user members' basic properties, including `mail` and `displayName`. |
| `Place.Read.All` | Read the room directory. |

Choose **Grant admin consent** and verify that consent is granted. These are **application**, not
delegated, permissions. The feed does not require `Calendars.ReadWrite` or other write permissions.

For calendar access, use **one** of the following Exchange approaches. Coordinate with your
Exchange administrator before granting a tenant-wide calendar permission:

- **Recommended: Exchange Online Application RBAC.** Grant the scoped Exchange role
  `Application Calendars.Read` as described below. Do **not** also grant an unscoped Microsoft Graph
  application `Calendars.Read` permission in Entra for this app: the two grants are additive, so
  the Entra grant can bypass the RBAC scope.
- **Existing application access policy:** If your organization uses the older Exchange application
  access policies, grant the Microsoft Graph application permission `Calendars.Read`, grant admin
  consent, and restrict it with an Exchange `RestrictAccess` policy covering the approved rooms.
  Microsoft recommends Application RBAC for new configurations. Follow the
  [Microsoft guidance](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
  and verify the actual effective access; do not assume that a selection group is a security policy.

Other existing Graph grants or Exchange role assignments may also broaden access. Review all
effective grants, not just the permissions listed above.

## 4. Scope mailbox access with Exchange Application RBAC

The following is an example, not a command to run without adapting it. It requires the Exchange
Online PowerShell module and suitable Exchange and Entra administrative roles. See Microsoft's
[Application RBAC prerequisites and instructions](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac).

Decide how to identify **only** the approved room mailboxes. For example, an organization may
reserve an unused Exchange custom attribute for this purpose. The example assumes that
`CustomAttribute1` is already set to `OS2displayRoom` on precisely those room mailboxes. Do not
overwrite an attribute used by another system. An appropriately managed administrative unit is
another supported scope.

In **Enterprise applications → your application → Properties**, obtain the **Object ID of the
enterprise application's service principal**. It is different from the Object ID on the app
registration. Use that service principal object ID and the application/client ID below:

```powershell
Connect-ExchangeOnline

$appId = '<application-client-id>'
$servicePrincipalId = '<enterprise-application-object-id>'

# Inspect the proposed scope before assigning access.
Get-Recipient -Filter "CustomAttribute1 -eq 'OS2displayRoom'" |
    Format-Table Name, RecipientTypeDetails, PrimarySmtpAddress

New-ManagementScope -Name "OS2display room calendars" `
    -RecipientRestrictionFilter "CustomAttribute1 -eq 'OS2displayRoom'"
New-ServicePrincipal -AppId $appId -ObjectId $servicePrincipalId `
    -DisplayName "OS2display calendar feed"
New-ManagementRoleAssignment -App $servicePrincipalId `
    -Role "Application Calendars.Read" `
    -CustomResourceScope "OS2display room calendars"
```

Check for an existing Exchange service-principal pointer or scope before creating duplicates.
Maintain the scope as rooms are added or removed; the selection group and Exchange scope must both
include each intended room.

Test an approved room and an unrelated mailbox:

```powershell
Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource 'room@example.com'
Test-ServicePrincipalAuthorization -Identity $servicePrincipalId -Resource 'outside@example.com'
```

For `Application Calendars.Read`, expect `InScope` to be `True` for the room and `False` for the
unrelated mailbox. **This cmdlet does not include permissions granted separately in Entra.** Inspect
those grants and test actual Graph calendar reads with this app: an allowed room must succeed and
an unrelated mailbox must be denied. Do not log access tokens, secrets or calendar content.
Microsoft documents that Exchange authorization changes can take 30 minutes to two hours to
propagate, even though the test cmdlet bypasses that cache.

## 5. Decide what can appear on screens

The feed reads event subjects and times. It substitutes `Optaget` for events marked `private`,
subjects containing `Privat` (case-insensitive), and empty subjects. This is not a general
data-loss-prevention or privacy guarantee; decide whether room-calendar subjects are appropriate
for the intended screens.

Exchange room mailboxes may remove subjects during calendar processing. If the organization
explicitly approves showing actual subjects, review the existing settings before changing them.
For example, the following affects how **future** invitations are processed for the specified room:

```powershell
Get-CalendarProcessing -Identity 'room@example.com' |
    Format-List DeleteSubject, AddOrganizerToSubject
Set-CalendarProcessing -Identity 'room@example.com' `
    -DeleteSubject $false -AddOrganizerToSubject $false
```

The feed does not separately display the organizer. Existing events may need separate handling;
validate the result with a test meeting rather than assuming old events are changed.

## 6. Hand over and verify

Give the OS2display administrator these four values through an approved secure channel:

| OS2display feed-source field | Value |
| --- | --- |
| Directory (tenant) ID | Entra directory tenant ID |
| Application (client) ID | Application ID from the app registration |
| Client Secret | Secret **value** |
| M365 Group object ID | Object ID of the room selection group |

The OS2display administrator creates an **MS Graph kalender** feed source, saves those values,
selects the desired room(s) on a calendar slide, and checks that a known test meeting appears.
Room selection and calendar access must both succeed. Test at least one approved room and confirm
an unrelated mailbox is denied as described above.

Group/room discovery is cached for up to one hour, calendar data for five minutes by default, and
tokens until shortly before expiry. Exchange authorization propagation may take longer. Coordinate
cache clearing with the OS2display operator if necessary; see the
[feed configuration guide](./ms-graph-feed.md).

Rotate the secret before it expires: create a replacement, securely provide its value to the
OS2display administrator, update the feed source, verify it works, then revoke the old secret.
If a secret is exposed, revoke it promptly and follow the organization's incident procedure.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Token request fails with `invalid_client` | Client ID, secret **value**, expiry and tenant ID. |
| No rooms or room selection fails | Group object ID, direct membership, group/user/Places permissions and consent; check every user member's `mail` and room-directory membership. An empty group is valid but yields no rooms. |
| Rooms appear but events fail with HTTP 403 | Calendar grant, effective Exchange scope, other policies and propagation. Verify an actual room calendar request. |
| Meetings show `Optaget` | Check private sensitivity, the subject and room calendar-processing settings. |
| Changes do not appear immediately | Check OS2display's token, membership and calendar caches and Exchange authorization propagation. |
| HTTP 429 | Graph is throttling requests; the OS2display operator can increase the feed cache duration. |

Ask the OS2display operator to check the `feed` logs for the failing operation. Do not share
credentials, access tokens, raw responses or meeting data in troubleshooting tickets.

## Microsoft references

- [List group members](https://learn.microsoft.com/en-us/graph/api/group-list-members?view=graph-rest-1.0)
- [List places](https://learn.microsoft.com/en-us/graph/api/place-list?view=graph-rest-1.0)
- [List calendarView](https://learn.microsoft.com/en-us/graph/api/user-list-calendarview?view=graph-rest-1.0)
- [Exchange Online Application RBAC](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
