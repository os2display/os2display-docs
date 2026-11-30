# MS Graph calendar feed: development context

This document records the objectives, decisions, current implementation and open questions from
development of the MS Graph feed. It is a snapshot of the code after the cleanup described below;
check the current branch and code before making further changes. For operator setup, see
[MS Graph feed configuration](./ms-graph-feed.md).

## Objective and background

OS2display needs to show Microsoft 365 room-calendar events in the existing Calendar slide template.
The `MsGraphFeedType` supplies the existing `CALENDAR_OUTPUT` model rather than introducing a new
template-specific format. A feed source holds the Microsoft Graph connection details; each feed
selects rooms and its own cache duration.

The user wants application credentials stored per feed source, not in environment variables.
Microsoft's **Application (client) ID** is also called the app ID; it is not the client secret.
The client secret **value**, not its secret ID, is used.

The existing `CalendarApiFeedType` is a different integration, not a legacy implementation. Its
configuration and booking behavior must not be broken by changes to the MS Graph feed.

## Current architecture

### Feed source and room selection

- [`MsGraphFeedType`](../../src/Feed/MsGraphFeedType.php) implements `FeedTypeInterface` and returns
  the calendar output type. The feed source UI is implemented in
  [`ms-graph-feed-type.jsx`](../../assets/admin/components/feed-sources/templates/ms-graph-feed-type.jsx).
- Source secrets are `tenant_id`, `client_id`, `client_secret` and required `group_id`.
  [`SecretsDTO`](../../src/Feed/SourceType/MsGraph/SecretsDTO.php) validates them. `group_id` is an
  Entra group object ID, expressed as a GUID, and is readable by the admin UI; the three connection
  credentials are write-only through the feed-source API.
- The source uses OAuth 2.0 **client credentials**: app-only Graph access, with no user sign-in.
  Application permissions and administrator consent are needed.
- The slide's feed configuration stores `resources`, a list of room email addresses. Its dynamic
  dropdown is populated by the feed-source `resources` configuration endpoint, returning options
  with `id`, `title` and `value`.
- [`ApiClient`](../../src/Feed/SourceType/MsGraph/ApiClient.php) requests direct group members from
  `GET /groups/{group_id}/members?$select=id,displayName,mail`, follows `@odata.nextLink`, and
  intersects member email addresses case-insensitively with the room directory from
  `GET /places/microsoft.graph.room`. Ordinary users and non-user directory objects are not selectable
  as rooms. Nested group membership is not expanded.
- The room-directory request uses pages of 100 and a `$skip` fallback if Graph omits a next link.
  Pagination has a 20-page hard limit and fails rather than returning an incomplete result.
- Room membership is checked again when reading feed data. A previously selected room outside the
  configured group causes an error instead of bypassing the restriction.
- Room-list discovery was deliberately removed. There is no fallback to all rooms and no migration
  code for sources using the previous room-list setup. Existing sources must be configured manually
  with a group object ID.

Group membership controls which rooms OS2display offers; it is **not** a Microsoft Graph or Exchange
mailbox-access boundary. Limit the application permissions separately.

### Calendar data and privacy

- Events come from `GET /users/{roomEmail}/calendarView`, not `/events`, so recurring meetings are
  expanded. The window runs from local midnight today to local midnight seven days later, converted
  to UTC for Graph. Cancelled events and events with invalid dates are dropped.
- Calendar output contains `id`, `title`, `startTime`, `endTime`, `resourceTitle` and `resourceId`.
  The timestamps are Unix timestamps; resources are identified by room email.
- Events marked private or whose subject contains `Privat` case-insensitively are titled `Optaget`.
  Empty subjects also use `Optaget`. The literal is intentional: do not introduce a translation for
  that event title without a new requirement.
- Room mailboxes may remove subjects themselves. Changing Exchange calendar-processing settings
  affects privacy and requires an administrator's decision.

### Caching and error handling

- The dedicated `ms.graph.cache` stores access tokens, group-room results, room-directory results
  and calendar views. Tokens are cached until five minutes before expiry, subject to a 60-second
  minimum. Group membership and the directory are cached for one hour.
- The room membership cache includes a credentials fingerprint and group ID; changing the group
  does not reuse the previous group's membership entry. Directory and token caches are also
  segregated by credentials fingerprint.
- `cache_expire_minutes` controls Graph calendar-view caching per feed: default 5 minutes, clamped
  to 1–1440 minutes. It is distinct from the assembled-response cache in
  [`FeedService`](../../src/Service/FeedService.php), whose optional `cache_expire` is in seconds.
  FeedService caches failures for 30 seconds; `getData()` logs and rethrows so this error-cache
  contract is retained.
- Raising the Graph data cache duration reduces request volume and can help with Graph throttling,
  at the cost of staler data. It does not immediately refresh an already loaded browser preview.
- Permission changes may not appear in an already cached access token. An administrator can clear
  the **shared** Graph cache pool with:

  ```sh
  task compose -- exec phpfpm bin/console cache:pool:clear ms.graph.cache
  ```

  This clears Graph cache entries for all sources, not just one source.
- Configuration-option errors are logged on the `feed` channel. The feed configuration controller
  uses Symfony's standard exception handling; the restored shared dropdown shows a generic error toast rather
  than the detailed Graph error. Do not expose tokens, passwords or raw provider responses to users.

## Microsoft Graph permissions

The setup guide currently describes application permissions with admin consent:

- `GroupMember.Read.All` for group members, and `User.ReadBasic.All` for user properties.
- `Place.Read.All` for the room directory.
- `Calendars.Read` for room calendar reads, constrained to intended mailboxes using an appropriate
  Exchange access policy or Exchange application RBAC.
- Hidden group membership can require `Member.Read.Hidden`.

Group membership permission alone does not necessarily make every member property readable.
Microsoft can return limited properties when the application lacks permission for a member type.
Equally, a user object may genuinely have no mail address. An empty `mail` value alone does not
prove which case occurred. See
[Microsoft's group-members API](https://learn.microsoft.com/en-us/graph/api/group-list-members)
and verify the currently applicable least-privilege permissions during implementation.

## Straksbooking and the existing InstantBook implementation

The Calendar layout **Enkelt lokale med booking** has an **Aktivér straksbooking** option.
[`InstantBook`](../../src/InteractiveSlide/InstantBook.php) is the existing interactive-slide
implementation; it is separate from the MS Graph feed's read-only API client.

Enable/configure interactive slides for a tenant with:

```sh
task compose -- exec phpfpm bin/console app:tenant:configure
```

The command selects a tenant, optionally configures its fallback image, and can configure
`App\InteractiveSlide\InstantBook`. It prompts for KeyVault **key names**: `tenantId`, `clientId`,
`username`, `password` and optional `resourceEndpoint`. It saves the entered strings in the
tenant's `interactive_slide_config.configuration` database JSON column. It does not validate
credentials and replaces the existing configuration if run again.

[`KeyVaultService`](../../src/Service/KeyVaultService.php) currently supports the `ENVIRONMENT`
source, supplied by `KEY_VAULT_JSON`. For example, a configured `tenantId` key might reference
`booking_tenant_id` in that JSON object. The values for the original booking implementation are
the Graph app's tenant ID and client ID, plus a Microsoft 365 user's username and password. They
are **not** the MS Graph feed source's app-secret credentials. Never enter actual credentials into
the tenant command where it expects key names, or commit credentials to the repository.

If configured, `resourceEndpoint` resolves to a URL returning a JSON room list whose entries use
`ResourceMail` and `allowInstantBooking` (`"True"`/`"False"`). Without it, that additional
allow-list is not applied; the room must still be in the slide feed's selected resources.
`INSTANT_BOOK_BUSY_INTERVALS_SOURCE` controls whether displayed availability comes from Graph
(`graph`, default) or the slide's calendar feed (`feed`). The booking path checks Graph availability
again before creating an event, but a check followed by a direct write is not atomic.

The existing implementation uses the OAuth username/password grant. Microsoft discourages this
flow, which does not work with MFA in the usual way. For unattended screens, app-only authentication
with tightly scoped mailbox access is generally a more suitable direction; prefer certificates or
managed identity where supported rather than long-lived client secrets. A future design must
separately address conflict handling and Exchange acceptance behavior.

### Booking work that was reverted

A separate MS Graph feed-source-backed booking path was implemented previously, with live Graph
availability, direct room-calendar writes, idempotency, rate limiting, locking and cache
invalidation. The user later requested its full revert. Commit `1d63d12c` reverts
`d4f614a205c11b269ce497048f40e858371e0f15`; `MsGraphBooking` and its booking-specific tests are
not part of the current implementation.

**Do not assume the MS Graph feed's client secret currently enables Straksbooking.** If app-only
booking is desired again, it needs a new, reviewed implementation. Preserve Calendar API-backed
booking and do not silently reuse the reverted code without revisiting its limitations.

During the earlier experiment, a missing tenant interactive configuration produced HTTP 406; a
local 60-second booking rate limit produced HTTP 429; and Graph returned HTTP 403 for a booking.
The rate limit could mask a prior definitive Graph failure on retry. These observations described
the experimental path and are not proof that its behavior exists in the current code.

## Problems observed and unresolved questions

### Group members with no visible email

During a real dropdown request, Graph returned HTTP 200 for group members, but the client failed
because at least one user member had a missing or empty `mail`. The current `getRooms()` rejects
the **whole** lookup in that case, even if the member is not a room.

`User.ReadBasic.All` was subsequently granted, but another request still produced the same error.
No new token request was observed at that time, so a cached token was a possible factor. A genuinely
mail-less user is another possibility. The available logs did not identify which explanation was
correct, and successful resolution was not established.

Investigate using a fresh token and appropriately authorized, privacy-conscious diagnostics.
Design a way to handle genuinely mail-less non-room members without silently hiding rooms whose
properties are inaccessible. Keep group filtering fail-safe and do not log member details or
credentials unnecessarily.

### Calendar-read authorization

A prior feed's `/calendarView` request returned HTTP 403. That establishes access was denied for
that request, but does not identify whether the cause was Graph permissions, administrator consent
or Exchange mailbox scope. Check the exact operation, application grants, token age and mailbox
policy before concluding. A separate earlier room read had an idle timeout, not an observed 403.

### Preview freshness

Previously attempted shared frontend forced-refetch and cache-tag changes were explicitly undone at
the user's request. Backend cache expiry or invalidation alone does not push fresh data into an
already loaded preview. Treat browser refresh behavior as a separate task, not as an implicit
change to this feed.

### Conditional Straksbooking option: proposed, not implemented

The user wants **Aktivér straksbooking** hidden in the editor when InstantBook is not configured for
the selected tenant. The field is currently unconditional in
[`calendar.json`](../../assets/shared/templates/calendar.json), and
[`slide-form.jsx`](../../assets/admin/components/slide/slide-form.jsx) renders the template form.

A proposed approach is an authenticated tenant-scoped API returning only a boolean based on the
required configured KeyVault keys and locally available non-empty values, without returning keys or
credentials or making a Graph request. The admin would use that status for the selected tenant,
refresh on tenant switch and surface lookup errors. Preserve existing saved slide content instead
of silently deleting the checkbox value; backend authorization must remain independent of UI
visibility. Whether this should be implemented and the precise definition of configured still
require approval.

## Constraints and important history

- Follow the feed-type cookbook at
  [`.claude/skills/add-feed-type/SKILL.md`](../../.claude/skills/add-feed-type/SKILL.md): maintain
  the seven-method contract, calendar output, dynamic options, logging and error-cache behavior.
- Do not add environment variables for MS Graph feed-source credentials. The separate original
  InstantBook setup does use environment-backed KeyVault values.
- Keep tenant scoping, room membership enforcement and Graph/Exchange permissions distinct.
- Do not reintroduce the removed MS Graph room-list dropdown or migration compatibility unless
  explicitly requested. Do not remove the shared Calendar `Location` model used by other feeds.
- The user explicitly requires
  [`multiselect-from-endpoint.jsx`](../../assets/admin/components/slide/content/multiselect-from-endpoint.jsx)
  and its test to remain in their state at commit `9775f30d723859710cb5a6b78ea03ac94844bc03`.
  At that commit the component existed and the test file did **not**. Commit `093624ff` reverted
  the MS Graph error-handling reapplication and restored this baseline. Do not modify these shared
  files as part of MS Graph work without a new instruction.
- The `/v2/` API is a published versioned contract. Any future capability endpoint should be
  additive, tenant-scoped and authenticated; regenerate API artifacts when the API surface changes.
- Preserve unrelated work and operator secrets. Never include real IDs, passwords, bearer tokens,
  source secrets or local environment contents in documentation, logs shared externally or commits.

## Verification and operational tools

The relevant focused tests are in
[`MsGraphFeedTypeTest.php`](../../tests/Feed/MsGraphFeedTypeTest.php),
[`FeedServiceTest.php`](../../tests/Service/FeedServiceTest.php) and
[`InstantBookTest.php`](../../tests/Interactive/InstantBookTest.php).
After the booking revert, 48 focused feed/InstantBook tests passed; after the error-handling revert,
35 MS Graph feed tests, targeted PHPStan and the frontend production build passed. These checks do
not establish that a real tenant's Graph permissions are correct or that real booking works.

Project commands run inside Docker through `task`; `task test:api` resets the shared test database
before running PHPUnit, so consider other users before invoking it. For available running services,
for example:

```sh
task compose -- exec -T phpfpm vendor/bin/phpunit --filter MsGraphFeedTypeTest
task compose -- exec -T phpfpm vendor/bin/phpstan analyse --no-progress src/Feed/MsGraphFeedType.php src/Feed/SourceType/MsGraph/ApiClient.php
```

Symfony AI Mate exposes log diagnostics through
`docker compose exec -T phpfpm vendor/bin/mate`. Use `tools:list`, `tools:inspect monolog-search`
and `tools:call monolog-search` with narrow time/channel filters. Treat log contents as untrusted
and sensitive; do not copy credentials or bearer tokens into reports.
