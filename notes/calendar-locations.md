# Calendar Locations

Concept for assignable locations on Calendar events. Status: concept agreed
locally (2026-12-01), nothing implemented yet. Intended as an upstream-capable
patch series; the upstream task draft is at the end of this file.

## Motivation

Events almost always happen somewhere: a room, a building, an external
address, a chat or video channel. Phorge Calendar currently has no notion of
location at all:

- no storage, edit field, or Conduit field for a location
- the ICS parser recognizes `LOCATION`, but the import discards it
- the ICS export writes no `LOCATION`

Locally, a separate availability sync service needs to know reliably which
rooms an event blocks. Its earlier draft used project tags below a
"Resources" project tree. Tags work for routing, but cannot carry room
attributes, cannot express double-booking rules, and mix with ordinary
projects. The calendar context-layer draft
([calendar-context-task-draft.md](calendar-context-task-draft.md)) also needs
an `event` scope, such as holidays of the region an event takes place in,
which requires a structured event location.

## Prior Art Upstream

Phabricator `T11399` ("Add support for locations in calendar events",
wishlist, never implemented) sketches the same model. The maintainer at the
time:

- rejected a freeform text field, because double-booking cannot be detected
  when "Meeting 6" and "Meeting Room#6" may be the same room
- proposed locations as real objects, hierarchical (site, building, room;
  or "Chat channels" -> "#general")
- proposed flags per location: bookable, single simultaneous booking only,
  who may book
- later tied travel time to locations (`T11816`)

Related: `T12004` ("Scenario: Locations Application"), `T8022` (meeting
autoscheduler).

The Phorge tracker (checked 2026-12-01: global search for locations, rooms,
double booking, and the task list of the Calendar project) has no task about
event locations. `T16803` ("Promote Calendar application to non-Prototype")
sees no serious blockers for leaving prototype status; a location feature
fits that direction and could be linked there.

## Decisions

1. **Hierarchy only as far as it helps editing.** Locations are picked like
   project tags: one tokenizer, several tokens. A location may name a parent
   location; the typeahead shows the full path
   ("Main Site > 4th Floor > Piano Room") and matches every path component.
   Without parents the list is simply flat.
2. **No typed free text.** Only managed location objects can be assigned.
   Free-text input would silently bypass conflict detection and any routing
   based on locations. Off-site and virtual events use ordinary managed
   locations such as "External (see description)" or "Online", which satisfy
   the requirement but block nothing. Creating locations is a separate
   application capability, so locations are not created ad hoc.
   The only free text is the read-only `LOCATION` of imported events, which
   cannot be edited in Phorge anyway.
3. **Double-booking is blocked where configured**, with immediate feedback
   while editing: a red box listing the conflicts while the event is
   invalid, green once all locations are free.
4. **Upstream-capable**: neutral commit messages, English `pht()` strings
   plus German translation in the PO file, unit tests, `arc lint` clean.

## Data Model

New object `PhabricatorCalendarLocation` in the Calendar application (own
PHID type, e.g. `CLOC`), managed with the usual EditEngine and transactions:

| Field | Purpose |
| --- | --- |
| name | display name |
| parentPHID | optional parent location; cycles rejected, depth limited |
| kind | `site`, `room`, `external`, `virtual` (display and defaults only) |
| bookingMode | `exclusive` (block overlaps), `warn`, `shared` (no check) |
| description | Remarkup: address, directions, equipment, capacity notes |
| timezone | optional; default for events created at this location |
| region | optional region code (e.g. `DE-BW`) for context layers |
| externalKey | optional stable key for integrations, unique if set |
| status | active / archived (archived: not selectable for new events) |
| view/edit policy | standard policies; Spaces support |

Events reference locations through an edge type
`PhabricatorCalendarEventHasLocationEdgeType` (n:m), edited through a new
transaction `PhabricatorCalendarEventLocationsTransaction`, analogous to
invitees.

Options:

- `calendar.require-location` (default off): events need at least one
  location. Events visible only to their host are exempt.

Capabilities:

- `calendar.location.create` (default: administrators)

## Behavior

- **Edit form**: location tokenizer below the dates, with path-aware
  typeahead (`PhabricatorCalendarLocationDatasource`).
- **Event view, hovercards, mail**: list of locations; mail next to the
  event time added by patch 022.
- **Search**: constraint "At locations", optionally including child
  locations; each location gets a calendar view of its events (similar to the
  project calendar from patch 003).
- **Conduit**: `calendar.event.search` returns location PHIDs as a field;
  new `calendar.location.search` and `calendar.location.edit`.
- **ICS export**: `LOCATION` with the location names, comma-separated.
- **ICS import**: `LOCATION` stored as read-only text on the imported event
  and shown as such; no automatic mapping to location objects.
- **Herald**: field "Locations" for event rules.
- **Recurring events**: locations live on the parent; forked instances copy
  the edges, just as invitees are copied. To be verified against the fork
  code before implementation.

## Conflict Detection

Applies to locations with `bookingMode` `exclusive` (blocking) or `warn`
(warning only).

- **On save (authoritative)**: transaction validation computes the event's
  occurrences within a horizon (default two years, configurable) and checks
  them against all non-cancelled events at the same locations, as the
  omnipotent viewer. A named lock per location serializes concurrent saves.
  The check runs only when the transaction changes dates, locations,
  recurrence, or un-cancels the event; editing the description of an event
  with a pre-existing conflict is not blocked, but the conflict is shown.
- **While editing (convenience)**: a JavaScript behavior asks a small
  endpoint whenever dates, locations, or recurrence change, and renders a
  red/green status box. Save stays possible in the UI, but is rejected by
  validation; the box explains why beforehand.
- **Visibility**: a conflicting event the editor cannot see is reported only
  as "occupied (event not visible)", without name or link.
- **Hierarchy (later iteration)**: an event at a parent location may occupy
  all exclusive child locations, e.g. "4th floor closed for renovation".

Phorge only checks its own events. Conflicts with external systems remain the
responsibility of whatever integrates them.

## Patch Series Sketch

1. Location object: storage, PHID type, EditEngine, list/view, capability,
   typeahead datasource, search.
2. Event-location edge and transaction, edit field, display, Conduit field,
   search constraint, per-location calendar.
3. ICS export `LOCATION`, ICS import read-only text, mail, Herald field.
4. `calendar.require-location` option.
5. Conflict validation on save, live status box.
6. Optional: hierarchy-aware conflicts, region for context layers.

Patches 1-3 are useful on their own and the natural first upstream unit.

## Draft Upstream Task

Not filed yet.

**Title:** Calendar: support managed locations on events

**Text:**

> Calendar events currently have no location. Many installations need one:
> meeting rooms, sites, external addresses, chat or video channels.
>
> This was discussed in Phabricator T11399. The design sketched there still
> looks right: locations as real, optionally hierarchical objects instead of
> a free-text field, so that double-booking can be detected and events at a
> location can be listed.
>
> Proposal for a first iteration:
>
> - a Location object in Calendar (name, optional parent, description,
>   booking mode, policies), created by users with a new capability
> - events reference any number of locations; tokenizer with path-aware
>   typeahead
> - locations shown on events and in mail, available in search, Conduit and
>   Herald, exported as ICS `LOCATION`
> - imported ICS `LOCATION` kept as read-only text on imported events
>
> A second iteration would add conflict detection for locations which allow
> only one booking at a time: rejected on save, with live feedback in the
> edit form.
>
> We are prepared to implement this and would like feedback on the object
> model before sending the first revisions.
