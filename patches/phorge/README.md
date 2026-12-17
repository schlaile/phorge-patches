# Phorge Patches

Curated patch series against the `phorge` repository.

Recommendation:

- keep patches small and thematic
- use filenames with sequence and topic, for example `001-files-share-link.patch`

## Current Series Notes

### `004-avoid-deprecated-xml-entity-loader-call-on-php-8.patch`

This patch applies the same narrow PHP 8 bootstrap guard in the Phorge server
startup path:

- `libxml_disable_entity_loader()` was a valid legacy hardening step on older
  PHP versions
- on PHP 8+, the function is deprecated and no longer needed for the intended
  protection

The change gates the call behind `PHP_VERSION_ID < 80000`, which preserves
legacy behavior while avoiding a deprecated no-op on modern runtimes.

Verification:

- syntax check of `support/startup/PhabricatorStartup.php`
- a full bootstrap smoke test was not possible in-place because this local
  `phorge` tree expects a sibling repository named `arcanist/`

### `005-replace-deprecated-utf8-encode-in-stripe-php.patch`

This patch fixes a PHP 8.2+ deprecation in the bundled `stripe-php` library.

The affected code path historically did this:

- detect whether a string is already UTF-8
- if not, call `utf8_encode($value)`

On modern PHP versions, `utf8_encode()` is deprecated. In this specific legacy
Stripe helper, the old behavior is semantically equivalent to converting from
ISO-8859-1 to UTF-8.

Why this replacement is appropriate here:

- it preserves the old intended conversion model of `utf8_encode()`
- it avoids the PHP 8.2+ deprecation
- it establishes the intended conversion target and source encodings clearly

Verification:

- syntax check of `externals/stripe-php/lib/Stripe/ApiRequestor.php`
- direct reproducer before/after with `error_reporting=E_ALL`:
  `Stripe_ApiRequestor::utf8(\"\\xE4\")`
- before: emitted a deprecation and returned `ä`
- after: returns `ä` without the deprecation

### `006-use-utf-8-conversion-helper-in-stripe-php.patch`

This follow-up patch keeps the PHP 8 fix above but aligns the implementation
with the existing project convention for encoding conversions.

Phorge and Arcanist already provide and use:

- `phutil_utf8_convert($string, 'UTF-8', $from_encoding)`

This helper wraps `mb_convert_encoding()` with project-level checks and error
handling, and it is already used elsewhere in current code.

Why this follow-up exists:

- the first deprecation fix established the correct conversion semantics
- this second patch replaces the raw `mb_convert_encoding()` call with the
  established project helper
- this makes the vendor fix look less ad hoc and more consistent with the rest
  of the codebase

Verification:

- syntax check of `externals/stripe-php/lib/Stripe/ApiRequestor.php`
- direct reproducer with `scripts/__init_script__.php` loaded first, so the
  helper function is available
- output remains `ä` and no PHP 8.2+ deprecation is emitted

### `007-fix-fresh-storage-upgrade-with-legacy-database-patches.patch`

This patch fixes a fresh-install storage regression introduced by the newer
`.db` autopatch mechanism.

There were two separate issues:

- some historical application databases still have legacy SQL patches, but no
  longer had any database-creation patch at all: `chatlog`, `releeph`, and
  `phragment`
- `pastebin` did have a new `.db` patch, but it was marked dead, so the first
  legacy `pastebin` schema patch could run before the database existed

On top of that, the storage upgrade loop could continue scanning later patches
after applying one patch, instead of restarting from the beginning with the new
dependency state. This allowed later patches to leapfrog newly-unblocked
earlier patches during a fresh upgrade.

The patch therefore:

- adds missing `.db` autopatches for `chatlog`, `releeph`, and `phragment`
- makes the first legacy SQL patch for each of these databases, plus
  `pastebin`, explicitly depend on the matching `.db` patch
- treats `00.pastebin.0.db` as a real dependency in the legacy chain instead of
  a dead patch
- restarts patch selection after each successful patch application so
  dependencies are re-evaluated immediately

Verification:

- `bin/storage destroy --force`
- `php -d error_reporting=E_ALL ./bin/storage upgrade --force`
- result: fresh storage upgrade completed successfully, including schema
  adjustments and table analysis

### `008-avoid-null-array-key-in-phabricatorpolicyfilter.patch`

This patch avoids using a `null` viewer PHID as a cache key in
`PhabricatorPolicyFilter`.

On PHP 8.5, using `null` as an array offset is deprecated. The filter already
stores custom policies per viewer, and anonymous viewers can safely share the
same empty-string cache key, matching the normalization already used by `idx()`.

The change:

- normalizes the viewer PHID to `''` when absent
- uses that normalized key consistently when storing and reading cached custom
  policies

Verification:

- syntax check of `src/applications/policy/filter/PhabricatorPolicyFilter.php`
- code inspection of the anonymous-viewer path in `loadCustomPolicies()` and
  `checkCustomPolicy()`

### `009-avoid-null-array-keys-for-anonymous-viewers.patch`

This patch adds a few more small PHP 8.5 guards for anonymous viewers.

In these code paths, an anonymous viewer can not meaningfully be:

- a merchant member
- a project member for policy matching
- an already-answering user in Ponder

The change therefore avoids using `null` viewer PHIDs as array keys in:

- `PhortuneMerchant::hasAutomaticCapability()`
- `PhabricatorProjectsBasePolicyRule::willApplyRules()`
- `PonderAddAnswerView::render()`

Verification:

- syntax check of the three touched files
- code inspection of the anonymous-viewer branches

### `010-avoid-null-array-key-in-slowvoteembedview.patch`

This patch avoids using an anonymous viewer PHID as an array key in
`SlowvoteEmbedView`.

When response visibility is based on whether the viewer has voted, an anonymous
viewer can not have a vote and should simply see `false` here.

Verification:

- syntax check of `src/applications/slowvote/view/SlowvoteEmbedView.php`
- code inspection of the anonymous-viewer branch in `areResultsVisible()`

### `011-avoid-null-viewer-phids-in-query-paths.patch`

This patch avoids carrying anonymous viewer PHIDs into query-side lookups in:

- `DifferentialRevisionQuery`
- `PhabricatorSlowvoteQuery`

For anonymous viewers, these paths can not produce viewer-owned flags or viewer
choices anyway, so the correct behavior is simply:

- skip the owner-specific query
- attach empty viewer-specific results

This avoids both null array keys and unnecessary database work.

Verification:

- syntax check of both touched query classes
- code inspection of the anonymous-viewer branches in the query postprocessing

### `012-guard-null-viewer-phids-in-viewer-specific-search-paths.patch`

This patch consolidates the repeated PHP 8.5 null-viewer fixes across
viewer-specific search engines, search controllers, and related query paths.

The common pattern is the same throughout:

- anonymous viewers do not have a user PHID
- viewer-scoped builtins, filters, lookups, and attachments should therefore
  not build parameters from `null`
- on PHP 8.5, these old paths otherwise drift into deprecated `null` array key
  and `array(null)` behavior

The patch covers:

- builtin query handlers in Audit, Differential, Dashboard, Conduit,
  Harbormaster, MetaMTA, Legalpad, and Phurl
- viewer-scoped search filters in Calendar, Feed, People, and Phortune
- central search configuration and saved-query paths
- related viewer-specific attachment and policy helpers in Legalpad and
  Subscriptions

Verification:

- generated directly from `git diff 5e375dc36a^..1a1967bc9f` in `phorge`
- file list of the curated patch compared against the same commit range with no
  missing or extra files
- syntax check previously performed while landing the individual source commits

### `013-guard-remaining-viewer-specific-builtin-searches.patch`

This patch finishes the same PHP 8.5 builtin-query guard pattern for the
remaining search engines which:

- only advertise certain builtins to logged-in users
- but could still build viewer-specific query parameters from a null PHID when
  reached directly

The affected engines are:

- Conpherence
- Files
- Fund
- Herald
- Maniphest
- OAuth Server
- Owners
- Paste
- Pholio
- Ponder
- Projects
- Slowvote

Verification:

- syntax check of all twelve touched search engine classes
- code inspection of the viewer-specific builtin branches

### `014-guard-remaining-authored-builtin-searches.patch`

This small follow-up closes the same authored-builtin guard pattern in the two
remaining search engines which still built author filters from the current
viewer PHID:

- Countdown
- Macro

Verification:

- syntax check of both touched search engine classes
- code inspection of the authored builtin branches

### `015-avoid-null-viewer-key-in-conpherence-menu-item.patch`

This patch fixes a small PHP 8.5 null-key edge in the Conpherence profile menu
item.

Anonymous viewers can not be participants in a room, so the menu item should
not probe the participant map with a null viewer PHID before checking unread
state.

Verification:

- syntax check of `search/menuitem/PhabricatorConpherenceProfileMenuItem.php`
- code inspection of the anonymous-viewer path in `newMenuItemViewList()`

### `016-avoid-null-string-arguments-in-calendar-parser.patch`

This patch fixes a small cluster of PHP 8 string-argument deprecations in the
Calendar parser and ICS import/export code.

The affected paths historically relied on old PHP behavior where `null` was
implicitly coerced to `''` when passed to string functions like:

- `preg_match()`
- `explode()`
- `strlen()`
- `ltrim()`
- `base64_decode()`

On PHP 8, these calls emit deprecations instead. In these parser boundaries,
casting to string preserves the old effective behavior: invalid or missing
input still flows into the existing validation and exception paths, but
without raising runtime deprecations first.

The patch covers:

- `PhutilCalendarAbsoluteDateTime`
- `PhutilCalendarDuration`
- `PhutilCalendarRecurrenceRule`
- `PhutilICSParser`
- `PhutilICSWriter`

Verification:

- syntax check of all five touched files
- direct bootstrap reproducer with `error_reporting=E_ALL` for:
  - `PhutilCalendarAbsoluteDateTime::newFromISO8601(null)`
  - `PhutilCalendarDuration::newFromISO8601(null)`
  - `PhutilCalendarRecurrenceRule::newFromRRULE(null)`
- result: all three now reach their normal exception paths without PHP 8
  deprecation noise

### `017-avoid-null-string-arguments-in-calendar-import-paths.patch`

This follow-up patch fixes the same PHP 8 string-argument deprecation pattern
in a few remaining Calendar import and lookup paths.

The affected code still passed possibly-null values into string functions like:

- `strtolower()`
- `substr()`
- `preg_match()`
- `strlen()`

On older PHP this implicitly behaved like `null -> ''`. On PHP 8, it emits
deprecations. These casts keep the historical behavior in place while leaving
the later validation and control flow unchanged.

The patch covers:

- `CalendarTimeUtil`
- `PhabricatorCalendarEventPHIDType`
- `PhabricatorCalendarImportEngine`

Verification:

- syntax check of all three touched files
- targeted `rector` dry-run on the same files after the patch
- result: only a separate unused-catch cleanup remains; no further strict
  string-argument fixes are suggested on these files

### `018-fix-storage-upgrade-dependency-for-maniphest-duplicate-migration.patch`

This patch fixes a long-jump storage upgrade failure around the historical
Maniphest duplicate-migration patch and later worker rebuild patches.

The first observed failure was in:

- `resources/sql/autopatches/20170528.maniphestdupes.php`

That historical PHP patch uses current application query code while upgrading
old data. On modern Phorge, this code path can schedule worker tasks. Current
worker tasks write the nullable `containerPHID` column, but this column only
arrives later in the schema history via:

- `resources/sql/autopatches/20210122.queuecontainer.01.sql`

On an upgrade from an older Phabricator schema, the result is a crash like:

- `Unknown column 'containerPHID' in 'field list'`

An earlier attempt to solve this with a direct dependency from the 2017 patch
to the 2021 schema patch turned out to be wrong. Because `20170528` already
has later default-phase successors, that dependency creates an implicit cycle
in the default patch chain and allows the upgrade loop to jump ahead to
worker-phase rebuild patches instead.

The corrective change therefore takes a different shape:

- `20170528.maniphestdupes.php` now creates `containerPHID` on the worker task
  tables if the column is still missing
- the `20210122.queuecontainer.01.sql` patch key is kept, but it is routed to a
  PHP patch implementation which performs the same column additions idempotently
  instead of crashing when the columns already exist

Why this shape was chosen:

- it keeps the historical patch ordering intact
- it fixes the first failing 2017 migration and the later 2019 worker rebuild
  patches with the same early schema guard
- it avoids relying on database-specific `ADD COLUMN IF NOT EXISTS` syntax in
  historical storage patches

Verification:

- syntax check of:
  `resources/sql/autopatches/20170528.maniphestdupes.php`,
  `resources/sql/patches/20210122.queuecontainer.php`,
  `src/infrastructure/storage/patch/PhabricatorBuiltinPatchList.php`
- patch graph inspection confirms:
  `20170528.maniphestdupes.php` is back on its original dependency chain
- patch graph inspection confirms:
  `20210122.queuecontainer.01.sql` still keeps its original key and default
  phase, but now executes through the idempotent PHP wrapper

### `019-make-phriction-document-actions-layout-configurable.patch`

This patch makes the Phriction document action layout configurable instead of
hard-coding one side in the older dropdown-versus-curtain design tradeoff.

Background:

- Phriction originally used a compact dropdown for document actions
- later, it was changed to a permanently visible curtain so actions were not
  hidden in a menu
- both approaches have real tradeoffs: the curtain keeps actions visible, but
  it can waste a large amount of space on index-like or nearly empty wiki
  pages where the document hierarchy is more important than the page body

The patch adds a small application config option:

- `phriction.document-actions = curtain|dropdown`

with the current behavior (`curtain`) kept as the default.

This keeps existing installs unchanged while allowing administrators to switch
Phriction back to a compact header dropdown if that better fits their wiki
content and navigation patterns.

Verification:

- `arc liberate --` to regenerate `src/__phutil_library_map__.php`
- `bin/config list` confirms that `phriction.document-actions` is registered
- syntax check of `src/applications/phriction/config/PhabricatorPhrictionConfigOptions.php`
- syntax check of `src/applications/phriction/controller/PhrictionDocumentController.php`

### `020-make-logged-out-home-behavior-configurable.patch`

This patch makes the behavior of the home URI for logged-out visitors
configurable.

Background:

- the modern Home controller explicitly supports logged-out viewers
- this is useful for public installs where anonymous users should land on a
  public dashboard
- private installs often want the older behavior instead, where visiting `/`
  while logged out takes the user directly to the login screen

The patch adds:

- `home.logged-out-mode = home|login`

with the current behavior (`home`) kept as the default.

When set to `login`, the Home controller redirects logged-out visitors to
`/auth/start/` and preserves the original target as `next`, so they return to
the requested home URI after login.

Verification:

- `arc liberate --` to regenerate `src/__phutil_library_map__.php`
- `bin/config list` confirms that `home.logged-out-mode` is registered
- syntax check of `src/applications/home/config/PhabricatorHomeConfigOptions.php`
- syntax check of `src/applications/home/controller/PhabricatorHomeMenuItemController.php`

### `021-leave-click-space-for-overlapping-calendar-events.patch`

This patch addresses a small but user-visible limitation in the calendar day
view.

Today, overlapping events are rendered as adjacent columns. However, the last
column in a cluster expands all the way to the right edge of the day grid. This
means users can no longer click the underlying time slot to create another
event which overlaps the existing one.

The patch leaves a small amount of click-through space to the right of the last
event in each overlap cluster:

- existing overlapping events still render side by side
- no new visible button or interaction mode is introduced
- users regain the ability to create another event directly from the day view
  even when a time range is already occupied

Verification:

- syntax check of `webroot/rsrc/js/application/calendar/behavior-day-view.js`
- code inspection of the overlap-cluster width calculation in the day-view
  renderer

### `022-add-event-time-to-calendar-transaction-mails.patch`

This patch adds an explicit `WHEN` section to normal calendar transaction
mails.

Background:

- reminder mails already include the event start time explicitly
- normal event transaction mails include transaction content, a detail link,
  and an ICS attachment
- but they do not currently include the event date and time in the mail body
  itself

This can make invite, update, and confirmation mails unnecessarily confusing,
especially for recipients who only skim the message body.

The patch adds a small `WHEN` section using the existing event date rendering
logic before the detail link and ICS attachment.

Verification:

- syntax check of `src/applications/calendar/editor/PhabricatorCalendarEventEditor.php`
- code inspection of the calendar transaction mail body builder

### `023-hide-undeliverable-recipients-from-mail-hints.patch`

This patch makes the visible `To:` and `Cc:` recipient hints in mail bodies
match the recipients who can actually receive the message.

Before this change, the hint block was rendered from the raw recipient PHID
lists, before mail delivery filtering had removed disabled, invalid, or other
undeliverable recipients. As a result, installs could show disabled former
users in the visible `Cc:` summary even though the mail engine would not send
them the message.

The patch keeps the existing raw PHID headers intact for reply handling and
diagnostics, but renders the human-facing recipient hints from the final
filtered `To` and `Cc` maps instead.

Verification:

- syntax check of `src/applications/metamta/replyhandler/PhabricatorMailTarget.php`
- code inspection of the mail target path to confirm that `getToMap()` and
  `getCCMap()` are populated after recipient expansion, user loading, and
  recipient filtering in `PhabricatorMailReplyHandler::getMailTargets()`

### `024-strip-german-reply-headers-from-incoming-mail.patch`

This patch strips German reply headers when mail replies are turned into
comments.

Background:

- `PhabricatorMetaMTAEmailBodyParser` only recognizes the English
  "On <date>, <user> wrote:" header (plus Outlook English/Danish and a French
  GMail form)
- German mail clients write "Am <date> schrieb <user>:" (Evolution,
  Thunderbird, Apple Mail, GMail) or "-----Ursprüngliche Nachricht-----"
  (Outlook), so the whole quoted mail ended up in the comment

The patch adds both forms. To avoid stripping prose such as "Am Montag
schrieb ich dir ...", the header must end with a colon on the "schrieb" line or
the line after it, and "schrieb" must follow "Am" within one line break.

Verification:

- `arc unit src/applications/metamta/parser/__tests__/PhabricatorMetaMTAEmailBodyParserTestCase.php`
- new cases (single-line and wrapped Evolution header, Thunderbird/Apple Mail,
  quoted header, Outlook, false positive) fail without the parser change

### `025-skip-empty-author-strings-in-rebuild-identities.patch`

`bin/repository rebuild-identities` aborted on commits without an author
string (never fully imported commits from old installs): it tried to create an
identity with an empty name, which MySQL/MariaDB with `STRICT_ALL_TABLES`
rejects (`Column 'identityNameRaw' cannot be null`). The committer path already
skipped empty strings; the patch handles the author the same way and uses
`phutil_nonempty_string()` for both checks (no `strlen(null)` deprecation on
PHP 8.1+).

Verification:

- `bin/repository rebuild-identities --all-repositories` on our migrated
  install (57,000 commits) completes instead of aborting in `rLIBPH`

### `026-add-config-versions-conduit-method.patch`

Adds the Conduit method `config.versions`: the library versions of the
Config console (commit, date, upstream branchpoint per loaded library,
extensions included) plus the PHP version. Guarded by a new Config
capability "Can Query Library Versions" (administrators by default), so a
bot (here: the White Queen, to check that a fix is deployed) can be allowed
without admin rights. The lookup moved unchanged into
`PhabricatorConfigLibraryVersions`; the console uses it as before.

Upstream candidate: yes (no local assumptions).

Verification (vorschau testenv): refused without the capability, full
list with it; console unchanged.

### `027` to `033`: fork commits of 28.11. to 04.12.2026

Exported from the `phorge` fork as they are there, but without the hunks in
`PhabricatorGermanTranslation.php`: the German strings live in
`translation/de/work/phorge-de-work.po` (synced in bc9fb9f) and the class is
generated from it.

- `027-link-fulltext-results-to-matching-part.patch`: new
  `PhabricatorPHIDType::getFulltextResultURI()`, so a type can link global
  search results to the matching part of a long object. Default null keeps
  the handle URI. Upstream candidate: yes.
- `028-keep-function-keys-from-turning-into-file-links.patch`: plain object
  references get their own ID pattern; files use it to leave F1 to F24 as
  text, `{F3}` still embeds. With unit test. Upstream candidate: yes.
- `029-separate-inline-comment-done-state.patch`: the state of an inline
  comment gets its own key "Done (inline comment)" (English: "Done"), so a
  translation can name the button "Done" and the state differently
  (German: "Fertig" / "Erledigt"). Upstream candidate: yes.
- `030-close-display-only-dialog-on-outside-click.patch`: a click beside a
  dialog without input fields closes it, like escape. Includes the celerity
  map. Upstream candidate: maybe (behaviour change).
- `031-add-user-mood-pictures.patch`: pictures for a fixed set of moods per
  user (often a bot), "Edit Mood Pictures" next to the profile picture,
  `PhabricatorUserMoodImage::loadImageURIs()` falls back to the profile
  picture. New table via autopatch `20261201.user.moodimage.sql`. Local
  (used by the agent threads).
- `032-show-mood-picture-in-hovercards.patch`: a hovercard spec may name a
  mood; the user card then shows that picture. Needs 031. Local.
- `033-preview-images-in-referenced-file-lists.patch`: thumbnails in the
  "Referenced Files" curtain panel and a preview grid in "View All Files".
  Upstream candidate: yes.

Verification: the series applies with `git am` on fork commit 7210a3bc7e;
the result equals eb777f95eb except for the German class.

### `034-let-administrators-change-real-name.patch`

A user's profile is editable only by the user, so a typo in the real name
made while creating the account could not be fixed by an administrator
(only the username could be changed). Adds "Change Real Name" on the
"Manage" page next to "Change Username", administrators only, with a new
modular transaction `user.realname` (account history, MFA like renames,
checks `user.require-real-name` and the column length). Other profile
fields stay user-only. German strings are in the PO.

Upstream candidate: yes (no local assumptions).

Verification (develop, throwaway clone): non-administrator rejected,
administrator asked for MFA, empty name rejected with
`user.require-real-name`, 129 characters rejected, 128 accepted; library
map and i18n unit tests pass.

### `035-expose-user-blurb-in-user-search.patch`

`user.search` returned username, real name and roles, but not the profile
blurb ("what this person does"). Clients that pick people by their duties
(here: a bot assigning unowned tasks to whoever fits) need it. Adds the
blurb as `fields.blurb` (string, may be empty); it is visible on the
profile to the same viewers already. One profile load per user returned.

Upstream candidate: yes (no local assumptions).

Verification (local test instance): `user.search` lists `blurb` for users
with and without a blurb.

### `036`–`038`: author pictures in notification mail

HTML notification mail shows the picture of whoever wrote, so one sees at a
glance who it is from.

- `036-support-inline-mail-attachments.patch`: mail attachments may carry a
  content ID and are then shown by the HTML body as `cid:<ID>` (inline
  images). They travel only with an HTML body. The PHPMailer mailers
  (sendmail, SMTP) send them as `multipart/alternative` (text,
  `multipart/related` (HTML, images)), inside `multipart/mixed` when there
  are ordinary attachments too; the bundled PHPMailer gains
  `AddStringEmbeddedImage()` and these message types. Other mailers report
  `supportsInlineAttachments() = false`: the body then points at the
  attachment's fallback URI. An attachment may send an existing file
  (`setSourceFile()`, like a profile picture) instead of a copy; the mail
  does not own it, so mail garbage collection (90 days) never destroys
  profile pictures. Unit test `testInlineAttachments`.
  Upstream candidate: yes.
- `037-show-author-picture-in-html-mail.patch`: the transaction editor puts
  the author's picture (profile picture, else the generated default) left
  of the mail header and of each further comment header, 32 px, embedded
  via 036. Needs 036. Upstream candidate: yes.
- `038-show-author-mood-picture-in-html-mail.patch`: a transaction may name
  a mood of its author (`getMailMood()`, modular transaction types too);
  mail then shows the picture for that mood (031) and names the mood in the
  picture's title. Needs 031, 037. Local. The agent threads' review
  transaction returns the review's mood.

Verification (local test instance `agt`): comment mail on a task rendered
through the sendmail adapter has the expected MIME tree and the profile
picture as an inline part; a review with mood "thinking" embeds the mood
picture; with a mailer lacking inline support the `<img>` points at the file
URI and no image part is sent. Unit tests for metamta, transactions, people
and maniphest pass (40).

### `039-show-mail-author-pictures-at-50px.patch`

Author pictures in mail (037/038) are shown at 50px instead of 32px, and
mail embeds a new 100px square thumbnail transform `mailavatar` instead of
the 400px profile picture (sharp on high density screens, a few hundred
bytes instead of tens of KB). The variant is made once and reused; builtin
pictures go as they are. German name of the transform is in the PO.
Needs 037. Upstream candidate: together with 037.

Verification (local test instance `agt`): comment mail embeds a 100×100
PNG (485 bytes) shown at 50px; a second mail reuses the same file (one
`mailavatar` transform row). Unit tests for metamta, transactions, people,
files and i18n pass (65).

### `040-show-mail-author-pictures-at-75px.patch`

Author pictures in mail are shown at 75px instead of 50px: at 50px the
mood pictures (detailed artwork) were hard to make out, larger would let
the picture dominate the mail. The embedded variant stays at 100px. Needs
039. Upstream candidate: together with 037.

Verification: test mails with the Red and White Queen pictures (profile
and each mood) and AI Jane sent at 75px for review in a mail client.

### `041-calendar-header-ignores-disabled-saved-date.patch`

Saved calendar queries keep "Occurs After"/"Occurs Before" as disabled date
values that still carry the date the query was saved on. The query range
ignores them correctly, but the month and day view header and crumbs read the
raw value: a saved month view query created in 2015 showed "August 2015"
above the grid of the current month, and the day view crumb linked to that
month. The displayed date now comes from the year/month/day the view renders.
Not fixed upstream (checked against we.phorge.it master 12.12.2026).
Upstream candidate.

Verification: header and crumbs of month and day view rendered against the
production database in a throwaway copy, with and without year/month/day in
the URL; before "August 2015" / "Fri, August 28th", after "December 2026" /
"Sat, December 12th", explicit URLs unchanged.

### `042-maniphest-mood-picture-when-closing.patch`

Builds on 038: closing a task carries a mood of the author for the new status,
so mail shows the matching mood picture (the default closed status "happy",
duplicates "pleased", "wontfix" "grumpy", "invalid" "surprised", "spite"
"angry"; reopening and other changes none). A status can set it with the new
optional `mood` key in `maniphest.statuses`, validated against the mood keys.
Merging as a duplicate in the UI gets the mood of the duplicate status.
Upstream candidate together with 037/038.

Verification: validation of a known and an unknown `mood` value; on develop
against the production status config, the mood per status and of a status
transaction open → resolved ("happy") and resolved → open (none).

### `043-facepalm-mood-for-duplicates.patch`

Builds on 042: a new mood "facepalm" ("That already existed.") that users can
upload a picture for; tasks closed as duplicates carry it instead of
"pleased". German strings in the PO. Upstream candidate together with 042.

Verification: on develop against the production status config, the duplicate
status yields "facepalm" and the mood name resolves.

### `044-conduit-edit-chooses-mood.patch`

A pseudo-transaction `{"type": "mood", "value": "<mood>"}` in any `*.edit`
Conduit call sets the author's mood for the whole edit. It is stored as
transaction metadata (`mail.mood`) on every transaction of the edit and wins
over the mood of the transaction type (042: status when closing). An unknown
mood is rejected. Bots (the review queens) let their model choose the picture
for what they write. Upstream candidate together with 037/038/042.

Verification: on develop, extraction from a raw Conduit list (mood taken
out, others kept, unknown mood rejected) and getMailMood() of a status and
a comment transaction with and without the metadata.

### `045-discarding-mood-for-wontfix.patch`

Builds on 042/043: a new mood "discarding" ("Out with it.", German
"Wegwerfen" / "Weg damit.") that users can upload a picture for; tasks
closed as "wontfix" carry it instead of "grumpy". German strings in the PO.

Verification: on develop against the production status config, "wontfix"
yields "discarding" and the German mood name resolves.

### `046-mood-editor-stay-and-preview-sizes.patch`

The mood picture editor (038) returned to the profile after saving; it now
reloads itself with a notice ("Done" leads back to the profile). Hovering a
picture shows it at the sizes it is used at: 50px, 75px (mail) and large
(200px; the stored picture is the 400px profile transform). New CSS resource
`people-moods-css` (celerity map updated). German strings in the PO.

Verification: on develop, the preview markup rendered and the compiled CSS
served (variables resolved); the redirect and hover by Peter in the browser.

### `047-remarkup-table-editor.patch`

Edit "| a | b |" tables in a grid dialog instead of as text. With the cursor
in a table, the toolbar's table button is highlighted ("Edit Table") and
opens a grid: insert, move and delete rows and columns, toggle the header
row, Tab/Enter/Ctrl+Enter/Escape. Applying replaces just the table block,
padded so the columns line up; a "|" in a cell outside a link becomes "/"
(the dialog warns). Inserted as typing, so undo works. Without a table at
the cursor the button opens the dialog for a new table (or for the
selection, split by lines and tabs). New JS `phabricator-remarkup-table-editor`
and CSS `phabricator-remarkup-table-editor-css` (celerity map updated); the
dialog is above the fullscreen editor (z-index.css). German strings in the
PO. Upstream candidate.

Verification: in a local testenv instance with headless Chromium, English
and German: highlight on/off by cursor, editing an existing table (link
cells kept, "|" warning, Tab adds a row, Ctrl+Enter), browser undo restores
the text, new table as its own block mid-paragraph, Escape in fullscreen
mode, every row/column action, header toggle, and a 31-row, 9-column table
from the wiki; parse/format round trips of three wiki tables under Node.
The table button is hidden on phones and tablets ("nodevice", as before).

### `048-phrequent-time-log-and-search.patch`

Tracked time was only a total per user in the "Time Spent" curtain panel.
Now the durations there link to the time log filtered to the object (and
user), plus a "View Time Log" link. The Phrequent search moves to search
fields (users, objects, ended, start date range; old saved queries keep
working) and shows a summary above the results: net time per user and
month, with totals. New Conduit method `phrequent.search` (user, object,
note, start, end, net duration without preempted time; the time blocks have
no PHID, so `phid` is null). Also fixes paging past running blocks when
ordering by end date. German strings in the PO (with four mood strings from
042/044 whose English had changed, and a duplicate "Delete Column" entry
from 047 removed). Upstream candidate.

Verification: in a local testenv instance with seeded users, tasks and
time blocks (one preempted by another task, one still running): curtain
totals match the summary, filters and paging over Conduit (including past
a running block), an old saved query with numeric "ended"/"order", push/pop
still working, screenshots in English and German; unit tests for
Phrequent, search engines, Conduit methods and `PhorgeI18nTestCase` green.

### `049-conpherence-participant-panels.patch`

Applications could not show anything in a Conpherence room besides the
messages and participants without changing Conpherence. New
`ConpherenceParticipantPanelExtension`: a panel below the participant list
(also in the updates the open page loads), with its own header; an
extension can limit itself to some rooms (`isPanelEnabled`) and returns
null to show nothing. CSS for a separator and panel entries of their own
(`panel-entry` with picture, title and a grey details line, `panel-empty`),
so panels do not inherit the floats of the participant entries. First
user: the presence of agent sessions from phorge-agentthread (T1646).
Group headers (`panel-group`, `panel-group-title`) for panels that group their entries. Group headers can carry a subtitle (`panel-group-subtitle`) and stay on one line with an ellipsis. Upstream candidate. Four commits (hook, styles, groups, subtitles).

Verification: local testenv instance with phorge-agentthread 0.2.27, a
room with three participants: no panel before any presence, the panel with
sessions, thread and representative after pings, both in the view and over
`/conpherence/participant/<id>/`.

### `050-conduit-epoch-edit-fields.patch`

`calendar.event.edit` (and `countdown.edit`) fataled as soon as a date was
set: `PhabricatorEpochEditField` takes an integer epoch over Conduit, but the
Calendar and Countdown transactions expect an `AphrontFormDateControlValue`
(`Call to a member function isValid() on int`). New
`PhabricatorEpochEditType` wraps raw epochs (optional and disabled for null
when the field allows null); web form values pass through unchanged.
Upstream candidate. Found by AI Jane for T1670 (follow-ups as calendar
events).

Verification: on develop in a copy of the checkout, the edit type yields a
valid date value with the same epoch, and a disabled one for null.

### `051-calendar-remind-open-invitations.patch`

Calendar reminders (15 minutes before an event starts) went only to
invitees who accepted. An event someone else scheduled for a user, such as
a follow-up an agent set up (T1670), produced no reminder until the user
accepted it. Invitees who have not answered yet are reminded as well;
declined and uninvited users still get nothing. New
`PhabricatorCalendarEventInvitee::isInvited()`. Upstream candidate, maybe
behind an option, since large events with many open invitations would now
send more reminders.

Verification: `php -l`; first reminders observed on develop.

### `052-editor-extension-setobject.patch`

D27205 removed `PhabricatorEditorExtension::setObject()` and one of its two
callers; `validateTransactionsWithExtensions()` still called it, so every
editor extension that validates transactions fataled. Drop the leftover
call (the object is passed to `validateTransactions()` anyway). Upstream
bug, report/submit. Needed by the confidential task protection in
phorge-agentthread (T1671).

Verification: on develop in a copy, an extension's validation error
reaches the editor (`PhabricatorApplicationTransactionValidationException`).
