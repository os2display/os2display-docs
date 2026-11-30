# MS Graph Feed (MsGraphFeedType)

`App\Feed\MsGraphFeedType` shows meetings from Microsoft 365 room (resource) mailboxes on calendar
slides. It outputs the shared **calendar** output model (`FeedOutputModels::CALENDAR_OUTPUT`), so it
can be used with the calendar template.

The feed type needs **no environment variables** — everything is per tenant and stored encrypted in
the feed source's secrets.

## Entra application and permissions

The feed authenticates with the OAuth2 *client credentials* flow, as the application itself with no
signed-in user. It requires `tenant_id`, `client_id` and `client_secret` in the feed source, plus
the Graph permissions below. These must be **application permissions** with admin consent:

| Permission | Needed for |
| --- | --- |
| `GroupMember.Read.All` | Reading the configured group's direct members. |
| `User.ReadBasic.All` | Reading user members' `mail` and `displayName`. |
| `Place.Read.All` | Reading the room directory and confirming group members are actual rooms. |
| `Member.Read.Hidden` | Additionally required only when the configured group has hidden membership. |

Calendar access requires one of these Exchange authorization approaches:

- **Recommended for new setups:** the scoped Exchange Application RBAC role `Application
  Calendars.Read`.
- **For existing application access policies:** the Microsoft Graph application permission
  `Calendars.Read`, restricted to the approved room mailboxes by an Exchange access policy.

Do not grant unscoped Entra `Calendars.Read` when using Exchange Application RBAC; Entra and Exchange
grants are additive, so an unscoped Entra grant can bypass the Exchange scope.

For app registration, consent, Exchange scoping, and instructions for safely handling the
credentials, see the [Microsoft 365 administrator guide](./ms-graph-microsoft-admin.md).

Room mailboxes may remove meeting subjects during calendar processing. The feed displays `Optaget`
when the subject is missing. For the optional subject setting and its privacy implications, see the
[administrator guide](./ms-graph-microsoft-admin.md).

### Room selection through an M365 group

Enter the group's **object ID**, not its name or email address, in the feed source's
**M365 Group object ID** text field, for example `5391f5f7-111d-4452-a1b8-393b85399721`.
The ID is required and must be a GUID.

The app requests `GET /groups/{group_id}/members?$select=id,displayName,mail` and follows
`@odata.nextLink` through all pages. Only direct members are considered; nested groups are not expanded.
Members are matched by email address, case-insensitively, against `/places/microsoft.graph.room`.
Only actual room mailboxes belonging to the group are offered in the slide's room dropdown.
Ordinary users and other directory objects are excluded. An empty group produces an empty dropdown,
not a fallback to all rooms. Missing member email properties cause a configuration error; check
member-property read permissions. Hidden group membership additionally requires `Member.Read.Hidden`.

Group membership controls selection, not calendar permissions. Exchange access restrictions must
still allow reading the selected room mailboxes.

## Setting up the feed source

1. Admin → "Datakilder" → create a feed source of type **MS Graph kalender**.
2. Fill in Directory (tenant) ID, Application (client) ID, Client Secret and **M365 Group object ID**, and save.
3. On the slide, select rooms from the configured group's room members.

Secrets stored on the feed source:

```json
{
  "tenant_id": "11111111-2222-3333-4444-555555555555",
  "client_id": "66666666-7777-8888-9999-000000000000",
  "client_secret": "the secret value",
  "group_id": "5391f5f7-111d-4452-a1b8-393b85399721"
}
```

Only `group_id` is readable through the API; the three credentials are write-only.

## Per-feed configuration

When an editor creates a calendar slide on this feed source they get:

| Key                    | Input                       | Meaning                                                                               |
| ---------------------- | --------------------------- | ------------------------------------------------------------------------------------- |
| `resources`            | `multiselect-from-endpoint` | The rooms to show. Only actual rooms that are direct members of the configured group. **Required.** |
| `cache_expire_minutes` | number                      | How long Graph data may be reused. 1–1440 minutes, default 5.                         |

## Data window

`getData()` returns the events from **midnight today through midnight seven days later** — today plus
the following six calendar days — computed in the application time zone and queried from Graph as
UTC. Cancelled events are dropped and recurring meetings are expanded (the Graph `calendarView`
endpoint is used, not `events`).

Output (calendar output model):

```json
[
  {
    "id": "01HZX0P8Y1N5V4S3Q2R1T0W9ZA",
    "title": "Projektmøde",
    "startTime": 1719820800,
    "endTime": 1719824400,
    "resourceTitle": "Mødelokale 1",
    "resourceId": "room1@example.com"
  }
]
```

`startTime`/`endTime` are Unix timestamps; `resourceTitle` is the room's display name, or its email
address when Graph returns no display name. Group or room-directory lookup failures fail the feed
rather than bypassing group validation. Saved selections outside the configured group must be
reselected.

## Caching

Microsoft Graph throttles per app and per mailbox, and a wall of screens polls the same feed, so
everything is cached in the dedicated `ms.graph.cache` pool:

| Cached                 | TTL                                                    |
| ---------------------- | ------------------------------------------------------ |
| Access token           | `expires_in` minus 5 minutes (≈55 minutes)             |
| Group room membership and room directory | 1 hour |
| Calendar view per room | `cache_expire_minutes` of the feed (default 5 minutes) |

Cache keys include a fingerprint of the credentials, so rotating the client secret immediately
invalidates the cached token and data.
Group-room cache keys also contain the group ID, so changing it immediately uses a different
membership cache entry. Membership changes within the same group can take up to one hour to appear.

An operator can clear the Graph cache pool if needed, affecting **all** Graph feed sources:

```sh
task compose -- exec phpfpm bin/console cache:pool:clear ms.graph.cache
```

On top of this, `FeedService` caches the assembled feed response per feed (default 5 minutes, or the
feed's `cache_expire` in seconds if set) and caches an empty result for 30 seconds when the feed
fails — so a Graph outage does not hammer the API.

## Troubleshooting

The room directory uses explicit pages of 100 and `$skip` when Graph omits `@odata.nextLink`.
Group-member discovery follows `@odata.nextLink`; it does not use room-directory offset pagination.

Failures are logged on the `feed` channel. If group members or rooms cannot be loaded in the admin,
the standard error toast displays a generic error; check the `feed` log for details.
Raw Microsoft responses and credentials are not exposed in the toast. Lookup exceptions are handled
by Symfony's standard exception handler rather than a custom HTTP 502 response;
successful lookups still return the usual array of options, including an empty array when no
rooms are available.

| Symptom                                              | Likely cause                                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Dropdowns are empty after saving the feed source     | Wrong credentials, missing admin consent, or `Place.Read.All` not granted.            |
| `token request was rejected … invalid_client`        | Wrong client secret, or the secret has expired.                                       |
| Rooms list fine but a feed returns no events         | Exchange calendar access is missing, or its scope excludes that room mailbox. |
| All events are titled "Optaget"                      | The room mailbox removes subjects during calendar processing; see the administrator guide. |
| HTTP 429 from Graph                                  | Raise `cache_expire_minutes` on the feeds.                                            |
