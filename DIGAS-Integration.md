# DIGAS Integration

This page describes the public operational behavior of **DIGAS / XML integration** in Autocaster.

DIGAS integration allows Autocaster to monitor XML-based external data and react to changes through configurable actions, events, and related workflows.

## Purpose

DIGAS integration is intended for workflows where external XML content should influence live operation.

Typical use cases include:

- triggering Autocam actions
- publishing editorial events
- sending TriCaster macros
- updating DataLink values
- exposing dashboard information
- loading shows
- retrieving thumbnails

## XML Sources

Autocaster supports **two configurable XML sources**:

- source `A`
- source `B`

This allows a deployment to keep more than one XML input path available.

## XML Capture and Optional Archives

Autocaster now consumes incoming XML files for both sources. There is no separate legacy-mode switch.

Configure these fields under **Tricaster & API → DIGAS**:

- **XML file path A / B**: the incoming XML filename.
- **Archive folder A / B**: optional SAV destination, configured separately for each source.
- An empty archive folder disables SAV copies for that source. Local capture and source removal still happen.
- A configured but unavailable archive folder is an error. It never silently disables archiving.

The selected show's XML source determines which input is consumed. If that source has no input path,
the existing fallback to the other configured input remains; the effective input's archive setting is used.

For each complete, stable XML, Autocaster writes and verifies an immutable local copy and receipt. The
source keeps its original name: **Autocaster never renames a newly received source XML**. If a SAV folder
is configured, it writes the archive **directly under its final filename**, then reads it back and verifies
its SHA-256 content fingerprint. It creates no SAV temporary file, and does not rename or delete a SAV file.
With no SAV folder, it only creates the internal copy. Atomic local persistence still uses local temporary
filenames; no temporary working filename is created in the source directory or the SAV folder.
An existing SAV folder is used directly: intake does not request directory creation on every copy.
Only an `ENOENT` when creating the final file triggers creation of a missing SAV path. An access-denied
error on the file is preserved and never triggers a directory-creation fallback.

After the required copies are verified, Autocaster compares the source's identity, size, timestamps and
content fingerprint to the captured version. If a replacement or in-place update is detected, it preserves
the current source for a subsequent intake pass and processes the already captured snapshot. If the
source is unchanged, it deletes the original filename, then processes the local copy. A refused deletion
keeps the source and verified copies pending; it never falls back to renaming the source.

**Concurrency limit:** these comparisons and the final pathname deletion are separate operations. A
producer that replaces or rewrites the XML in the interval after the final comparison can still race the
deletion. This workflow reduces that interval but does not provide atomic compare-and-delete. Validate
Digas's file publication behavior on the actual installation; strict exclusion requires producer-side
coordination or an agreed locking/publication protocol.

Archives use the original basename, a hyphen, and the source XML's **last modification time**, converted
to **Europe/Zurich**, with three-digit milliseconds. The time uses a 24-hour clock. For example:

`Feed-A-27-10-2026_14-30-25-123.xml`

Source B uses its own original basename, such as `Feed-B`. Receipt identifiers and fingerprints remain
in local diagnostics and are not appended to new archive filenames. Previously assigned archive paths
are retained when upgrading/retrying a receipt, so existing archives are not renamed or duplicated.

If the final filename already exists, Autocaster verifies its content: identical bytes are reused, while
different bytes report a collision and preserve the source. An unrelated archive is never overwritten.
Because writes go directly to the final filename, a partial file may be visible while copying. On a failed
write the source remains pending. A retry can repair only the partial archive created by that receipt,
after checking the open file's recorded identity; a replaced file or unverifiable identity requires review.

Autocaster does **not** purge SAV archives. Retention remains the responsibility of the installation's
external archive policy. Stop any previous PowerShell **copy** loop when switching to this workflow;
keep a separately managed **purge** task enabled according to the site's retention policy.

## Windows Service Accounts and Shared Folders

The account configured in the Windows service's **Properties → Log On** tab performs filesystem access.
A successful Explorer test under an administrator's personal session does not establish the service's
permissions. Check both the share permissions and the file/directory ACLs, including inheritance on XML
files created by Digas.

Required operations are:

| Location | Required access |
| --- | --- |
| Incoming XML | Read and delete the source XML; traverse the source directory |
| Configured `sav` folder | Create, write and read archive files for verification |
| Missing `sav` folder | Directory creation, only if the configured folder must be created |
| Local data directory | Write and maintain the local queue, receipts and snapshots |

The source XML and SAV archive are not renamed in the current workflow. Do not assume a permission
label such as **RW** includes deletion: confirm the actual delete rights on the incoming file and/or
its parent directory. A file can also remain readable while the producer's open-file sharing mode
prevents deletion.

If access is granted through membership in a new directory-service group, the running service may retain
its earlier logon context. Have IT confirm the change, then coordinate a new logon or **service restart**
before validating a new deposit. Check a fresh diagnostic generated after that restart.

Use a disposable test file under the same service account for access tests; also inspect the ACLs and
open handles on the actual Digas-created XML. Do not rename or delete an active production input as a
manual permission probe. Two server names can be aliases for one share; confirm this with IT rather
than assuming that different hostnames imply different storage or access rights.

## Local Queue and Recovery

Local receipts and XML copies are stored under `data/digas-inbox`, beside the API installation (including
the packaged Windows executable). Do not remove that directory while Autocaster is running.

- Intake runs independently of macros, thumbnails and other processing.
- Filesystem notifications are supplemented by a 100 ms poll. Stability checks compare bytes and file
  metadata. A dependency-free completeness guard checks UTF-8/UTF-16 decoding, a single closed root,
  matching tags, and closed comments, CDATA and processing instructions. It is not a full XML syntax or
  schema validator; attribute values, namespaces and entities are not validated or resolved. DTDs are
  refused with a diagnostic, leaving the source file preserved. Copies retain the original bytes.
- Source B has ten total local slots. Completed history rotates to make room; pending, processing or
  interrupted files are never overwritten. When all slots are occupied, intake reports saturation and
  leaves the next public source file untouched.
- Source A keeps up to ten previous completed receipts plus the latest receipt, and allows up to
  100 total receipts before reporting saturation. SAV archives are independent of local history rotation.
- An absent public XML is normal: diagnostics show **Waiting for XML**, while the normal UI status stays
  compact. A missing/unavailable parent folder is an error.
- The first XML initializes the baseline without firing actions. On restart with no public XML, the latest
  completed local copy restores the baseline without executing it, so the next live change can trigger normally.
- Identical XML and repeated matching values retain the existing trigger suppression rules. Each acquired
  deposit is still captured and optionally archived.
- Unfinished acquisition/archive operations are retried. A saved correction to an unverified archive
  destination applies to the pending receipt as well.
- Archive/deletion retries reuse the same immutable snapshot and filename, with a one-second delay
  after failures. Repeated equivalent errors are logged at most once per 30 seconds. A newer source
  version can still be captured while an older snapshot waits for SAV access; local queue limits apply.
- XML that was ready or processing at an application restart is held for review. **On-air commands are not
  automatically replayed.** Receipts from a previous run that finish recovery are also held for review.
- Current receipts use version 2. Recovery can finish their SAV copies from local bytes, but never deletes
  the public source on behalf of a receipt from a previous run. Normal intake can capture a current XML
  as a new receipt. Receipts from older versions remain readable: any old uniquely renamed working
  file may finish recovery, without renaming or deleting the public source filename on its behalf.
- Changes to the show, effective source or trigger mappings prevent queued XML from running in the wrong
  context. A DIGAS-triggered show load completes the current receipt and cancels remaining old-context work.

Interrupted receipts are deliberately retained. Export diagnostics and review the associated local XML and
logs before clearing a receipt; there is no automatic replay button. To release a reviewed receipt's slot,
stop Autocaster, preserve a copy of its entire receipt directory outside `data/digas-inbox`, then remove that
receipt directory and restart. This discards its pending execution; it does not re-run commands or delete SAV.

## Diagnostics and Production Check

There are no path status lights or folder-test endpoints. Access, rename, copy and deletion errors are
reported by normal intake and included in downloadable diagnostics. XML validation/viewing and
diagnostic export are read-only with respect to input and archive files.

Normal DIGAS status shows the indicator without a waiting message or historical review summary.
Known safety holds after a restart or a show/source/mapping change remain in the diagnostics only.
They do not turn an otherwise healthy input red or refresh an error row with a new timestamp on every
status poll. Their receipts and original messages remain in the queue and diagnostics; no receipt is
acknowledged, discarded or replayed by this display change. Active acquisition failures take priority.
Failed macros, unknown interruptions and recovery-integrity problems remain errors. The diagnostics export also includes the active input's `reviewWarning`, when present.

This update uses the existing Node.js runtime and installed application dependencies. No additional XML
libraries, Internet access or npm installation are needed when applying the update to an existing install.

Enable **Detailed DIGAS logging** when investigating an issue. This setting is saved and takes effect
immediately, without restarting or re-arming the trigger baseline. `DIGAS_DEBUG=1` also forces detailed
logging on. Errors and processing summaries are logged even with detailed logging disabled.

**Download DIGAS diagnostics** exports a JSON report containing the platform/runtime, relevant DIGAS paths,
queue counts, receipt states, up to 200 recent intake events and at most the last 2,000 DIGAS lines from
the current application log. It excludes the rest of the system configuration. No full XML payload is embedded by the intake tracer; XML bytes remain in the
local files and SAV archives. The report can be downloaded remotely through the web UI. Older log
lines are excluded from the JSON export; the 2,000-line limit does not cap the application log on disk
or the total formatted JSON line count, which also includes receipt and runtime metadata.
`sourceHandling: "copy-then-delete"` identifies the current workflow; version 2 receipts include the captured
file identity and the source disposition (`removed`, `missing`, `changed` or `review`). A receipt's `localPath`
always names its immutable copy, not the mutable incoming filename.
`archiveHandling: "direct-final-name"` and `archiveTimestamp: "source-modified-time"` identify the current
SAV behavior. `archiveWritePending` indicates an unfinished direct copy; `archiveVerified` is set only
after a successful read-back check.

**Validate XML A/B** and **View A/B** fall back to the latest available local copy when the public source
has already been consumed. These controls do not browse the SAV folder. For a particular archive,
check its receipt: `archivePath`, `archiveVerified: true`, `sourceDisposition: "removed"` and the
processing outcome confirm the copy/read-back/delete sequence. Verification proves the archived bytes
matched the local copy at that time; it is not a permanent check of later file presence or content.
The service performs verification with its own account, independently of the browser user's Windows
file-share access. Review reports before sharing them publicly: paths and log excerpts can contain
site-specific information.

For a short production validation:

1. Preserve the current executable/build and configuration. Confirm the SAV paths and permissions.
2. Stop any old PowerShell copy loop, leaving separately managed archive retention enabled.
3. Install/start the new build and enable detailed DIGAS logging.
4. Let several real Digas deposits arrive. Check source removal, exact archived/local bytes, archive names,
   expected triggers and the normal waiting status between deposits.
5. Download diagnostics for offline review, particularly if an archive write/publication or source deletion is refused.
6. Disable detailed logging after validation. If rollback is needed, stop Autocaster, preserve pending receipt
   directories and restore the previous build; coordinate re-enabling the copy script with IT.

Automated local tests cover the application lifecycle, detected concurrent updates and simulated
failures. The copy/read-back/delete sequence was also validated on a Windows/SMB deployment on
2026-10-27. Each installation must still validate its own permissions, producer sharing modes and
behavior during the final check/delete interval. Removing source renaming does not establish permission
to delete: Windows/SMB can refuse that operation as well. A version overwritten before local capture
cannot be recovered.

Use a non-live input for initial validation and collect a diagnostic report for support.

## Show-Level XML Source Selection

Each show can select which DIGAS XML source it uses:

- `A`
- `B`

This makes it possible for different productions or editorial setups to rely on different XML feeds without changing the whole system configuration.

## Change Detection Behavior

Autocaster reacts to DIGAS input based on XML change detection.

Operationally, this means:

- XML-driven actions are triggered when relevant content changes
- the system is designed to avoid repeatedly firing the same action without meaningful XML change

This behavior helps reduce duplicate or noisy triggering.

## DIGAS Slot Types

Autocaster supports several DIGAS-driven slot families.

These include:

- 2 action slots
- 8 event slots
- 16 macro slots
- 4 timed macro slots
- 8 DataLink slots
- 8 dashboard info slots
- 4 show-load slots
- 1 thumbnail configuration block

Each slot can target an XML item position or relation such as:

- `past`
- `present`
- `future`
- `past_but_not_present`
- `future_but_not_present`
- `present_but_not_past`
- `present_but_not_future`

## Action Slots

Action slots allow XML content to trigger direct Autocam actions such as:

- `START`
- `STOP`
- `PAUSE`
- `RESUME`
- `FREEZE`

These are used when DIGAS content should directly affect the Autocam runtime state.

## Event Slots

Event slots allow XML content to publish events instead of directly changing Autocam state.

These events are useful when the XML source should drive:

- special scenarios
- editorial workflow transitions
- event-based logic instead of immediate runtime commands

## Macro Slots

Macro slots allow DIGAS-detected content to trigger TriCaster macros.

This is useful for workflows where XML content should cause a TriCaster-side action without directly changing the Autocam mode.

## Timed Macro Slots

Timed macro slots allow DIGAS content to trigger a macro-in and macro-out style workflow with configurable timers.

This is useful when XML content should open or close a TriCaster-side state after a controlled delay.

## DataLink Slots

DataLink slots allow DIGAS content to update TriCaster DataLink values.

This can be useful for:

- exposing external metadata to TriCaster
- driving templates or graphics
- synchronizing simple values into a production workflow

## Dashboard Info Slots

Dashboard info slots are used to expose compact DIGAS-driven information in the UI.

These values can appear in the dashboard so operators can monitor external XML context during live operation.

## Show-Load Slots

Autocaster can use DIGAS content to load a show when the configured conditions match.

Operationally, this is useful when XML content should select the active show automatically.

Important note:

- show loading is still subject to runtime safety rules
- if live mode blocks show loading, the load request may be refused

## Thumbnail Mode

Autocaster can also use DIGAS content to retrieve or build thumbnail-related behavior.

This is intended for workflows where XML content identifies a visual asset that should be displayed or forwarded.

Depending on configuration, thumbnail logic may include:

- extracting an identifier from XML content
- building an image URL
- sending the image toward a TriCaster-related workflow
- using a fixed or predictable filename strategy

## Matching Logic

DIGAS slots rely on XML matching rules.

Operationally, this typically involves:

- detecting a target tag
- optionally requiring the value to contain a specific token or string

This makes it possible to:

- trigger only on relevant XML items
- filter multiple values coming from the same XML source
- isolate the right item for a macro, event, show load, or thumbnail

## Live DIGAS Enable / Disable

Autocaster supports live DIGAS enable/disable behavior.

This means operators can:

- temporarily disable DIGAS-driven reactions
- re-enable DIGAS without rebuilding the whole configuration

DIGAS live state can be controlled:

- from the Dashboard
- through the Trigger In API using `DIGAS_ENABLE`

## Typical Operational Workflow

A common DIGAS workflow looks like this:

1. configure XML source `A` and/or `B`
2. define the slot mappings
3. choose the XML source for the show and configure optional archive folders
4. verify local copy, optional SAV verification and source removal, then XML change detection
5. confirm the expected actions or events happen
6. monitor the Dashboard for DIGAS state and related info

## Recommended Validation Checklist

When validating DIGAS integration, check:

- the XML source path is correct
- the XML source is accessible
- the selected show uses the correct source (`A` or `B`)
- the target tag is correct
- any optional value filter is correct
- the mapped slot type is the intended one
- expected live actions happen only when relevant changes occur
- dashboard DIGAS information is coherent

## Common DIGAS Use Cases

Typical DIGAS-driven workflows include:

- trigger `START` or `PAUSE` from external editorial state
- publish external events into special scenarios
- send a TriCaster macro based on XML content
- update a DataLink key for graphics or automation
- surface XML-derived info on the dashboard
- load a show based on XML metadata
- display a thumbnail related to the current content

## Common Problems

Frequent DIGAS issues include:

- wrong XML path
- XML content not changing as expected
- wrong tag selection
- wrong value filter
- DIGAS disabled live
- show configured to use the wrong XML source
- show load refused because runtime mode blocks it
- thumbnail retrieval path or URL mismatch

## Operational Recommendations

To keep DIGAS integration reliable:

- document which XML source each show uses
- document the meaning of each configured slot
- validate XML matching rules with real sample data
- test all critical actions before live use
- avoid relying on ambiguous XML values
- review dashboard diagnostics when DIGAS behavior looks wrong

## Related Pages

To continue, see:

- [Trigger In API](https://github.com/nicolemachino/autocaster-support/wiki/Trigger-In-API)
- [Dashboard and Diagnostics](https://github.com/nicolemachino/autocaster-support/wiki/Dashboard-and-Diagnostics)
- [Troubleshooting](https://github.com/nicolemachino/autocaster-support/wiki/Troubleshooting)
