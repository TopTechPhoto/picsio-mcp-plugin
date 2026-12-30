# Connectors Directory submission — prepared values

Values to paste into the **remote MCP server** submission portal at
<https://claude.ai/admin-settings/directory/submissions/new>.

This is a **different submission** from the plugin one in
[`marketplace-submission.md`](./marketplace-submission.md). The connector
listing makes `https://mcp.pics.io/mcp` discoverable in
[claude.ai/directory](https://claude.ai/directory) across Claude.ai, Desktop,
mobile, Cowork and Claude Code. The plugin listing distributes this repository's
skills and commands. They're worth doing both, in either order.

Access needed: a Team or Enterprise organization and directory management
access — Owners and Primary owners have it by default.

Every submission is scanned and listed as a **community connector** by default.
Anthropic escalates listings it judges highly useful to **verified** review on
its own; there's nothing to apply for.

---

## Step 2 — Connection

| Field | Value |
| --- | --- |
| Server URL | `https://mcp.pics.io/mcp` |
| Transport | Streamable HTTP |
| How users reach the server | **Universal URL** — one endpoint for everyone |

## Step 3 — Tools

Syncs automatically from the live server. All 26 carry a `title`,
`readOnlyHint` and `destructiveHint`:

| Tool | Title | Annotation |
| --- | --- | --- |
| `picsio_show_previews` | Show Pics.io previews | `readOnlyHint: true` |
| `picsio_refresh_preview_urls` | Refresh Pics.io preview links | `readOnlyHint: true` |
| `picsio_search_collections` | Search Pics.io collections | `readOnlyHint: true` |
| `picsio_search_assets` | Search Pics.io assets | `readOnlyHint: true` |
| `picsio_get_asset` | Get Pics.io asset | `readOnlyHint: true` |
| `picsio_get_asset_transcript` | Get Pics.io asset transcript | `readOnlyHint: true` |
| `picsio_get_asset_preview` | Get Pics.io asset preview | `readOnlyHint: true` |
| `picsio_list_keywords` | List Pics.io keywords | `readOnlyHint: true` |
| `picsio_list_custom_fields` | List Pics.io custom fields | `readOnlyHint: true` |
| `picsio_get_metadata_completeness` | Get Pics.io metadata completeness | `readOnlyHint: true` |
| `picsio_update_asset_text` | Update Pics.io asset text | write, not destructive |
| `picsio_add_asset_keywords` | Add Pics.io asset keyword | write, not destructive |
| `picsio_remove_asset_keywords` | Remove Pics.io asset keyword | write, not destructive |
| `picsio_update_asset_custom_fields` | Update Pics.io custom field | write, not destructive |
| `picsio_create_collection` | Create Pics.io collection | write, not destructive |
| `picsio_update_collection` | Update Pics.io collection | write, not destructive |
| `picsio_rename_asset` | Rename Pics.io asset | write, not destructive |
| `picsio_move_asset` | Move Pics.io asset | write, not destructive |
| `picsio_upload_asset` | Upload a Pics.io file | write, not destructive |
| `picsio_trash_assets` | Trash Pics.io assets | `destructiveHint: true` |
| `picsio_bulk_set_title` | Set Pics.io asset titles | `destructiveHint: true` |
| `picsio_bulk_set_description` | Set Pics.io asset descriptions | `destructiveHint: true` |
| `picsio_bulk_add_keywords` | Add a Pics.io keyword | `destructiveHint: true` |
| `picsio_bulk_remove_keywords` | Remove a Pics.io keyword | `destructiveHint: true` |
| `picsio_bulk_update_custom_fields` | Update a Pics.io custom field | `destructiveHint: true` |
| `picsio_bulk_move_assets` | Move Pics.io assets | `destructiveHint: true` |

Read and write actions are separate tools, and no tool takes a freeform endpoint
path. Write tools are listed only for a token that includes write scopes, so sync
with an account that has write access to see all of them.

## Step 4 — Listing

**Server name** (≤100)

> Pics.io

**Tagline** (≤55) — 51 characters

> Search your team's approved photos, videos and docs

Alternates if the reviewer wants the brand in it: *"Search your Pics.io digital
asset library"* (41) or *"Find the approved file, not last year's version"* (47).

**Description** (≤2,000)

> Pics.io is a digital asset management system. This connector gives Claude
> access to your Pics.io library so answers come from the approved
> files your team actually ships, instead of a guess or a stale copy someone
> kept locally.
>
> Claude can browse and search your collection tree, then search assets across
> roughly 35 filters — free text, asset type, file extension, keywords, faces,
> assignees, uploader, star rating, flag state, color label, file size, upload
> and modification dates, and text extracted from documents and images by OCR —
> with sorting and paging. It can pull full metadata for a single asset and a
> safe preview URL for images, video thumbnails and PDFs.
>
> Typical use: finding the current approved logo pack before a deck goes out,
> checking whether a photo of something already exists before commissioning a
> shoot, auditing what a campaign collection actually contains, or locating the
> one PDF that mentions a specific phrase.
>
> Reading is the default. If your team turns on MCP Write and you allow it at
> sign-in, Claude can also upload files, edit titles, descriptions, keywords and
> custom fields, rename and move assets, and create or edit collections. Trash
> and bulk changes wait for your confirmation in Pics.io, and nothing is deleted
> permanently. Every result and change is limited by your own Pics.io
> permissions.
>
> Requires a Pics.io account. Sign-in happens through OAuth on the first tool
> call — nothing to paste, no key to store.

**Categories** (1–5, picked from the portal's list) — in order of preference:
Productivity, Design or Creative, Content or Marketing, File storage. Pick the
closest matches the portal actually offers.

| Field | Value |
| --- | --- |
| Documentation URL | `https://github.com/TopTechPhoto/picsio-mcp-plugin` — see the open item below |
| Privacy policy URL | `https://pics.io/privacy-policy` |
| Support contact | `admin@toptechphoto.com` |
| Icon | The PNG in the assets folder — see the open item below |
| URL slug | `picsio` — **permanent once published**, so agree on it before submitting |

## Step 5 — Use cases

**Primary use cases** — plain text, ASCII only, paste as-is:

```text
Pics.io is a digital asset management system. This connector gives Claude
access to a team's asset library, so answers resolve to specific
approved files instead of guesses.

1. Pull the approved assets for a deliverable.
   Example prompt: "I'm building the Q4 partner deck - find our current
   approved logo files and the hero photography from the autumn campaign."
   Claude locates the relevant collections first, then filters to flagged and
   high-rated assets, so nothing off-brand or superseded ends up in the work.

2. Answer "do we already have this?" before a shoot or a purchase.
   Example prompt: "Do we have any 5-star product photos of the blue colorway
   from the last year?"
   One pass over the library combining rating, collection and date filters -
   and an honest "no" when the library genuinely has nothing matching, which
   is the answer that saves the money.

3. Audit what a collection actually contains.
   Example prompt: "What's in Campaigns / Autumn 2025, and how much of it is
   video?"
   Claude walks the collection tree and breaks the results down by file type,
   rating and upload date. Useful before a handoff, a migration or a rights
   review.

4. Find a file by something other than its name.
   Example prompt: "Which PDF in the Sales collection mentions enterprise
   pricing?"
   Searches text extracted from documents and images by OCR, plus keywords,
   recognized faces, assignees and custom metadata - the things people
   actually remember about a file after they have forgotten what it was
   called.

5. Keep the assistant's answers grounded in the real library.
   Anything that would otherwise be answered from a half-remembered filename
   resolves to a specific asset id with a preview link, scoped to what the
   signed-in user is permitted to see.

All five only read. With write access, users can also ask Claude to tag, retitle,
move, upload or trash assets.
```

**What users need before connecting**

> A Pics.io account with access to the library they want to search. On a team
> plan an owner enables the connector once for the organization; members then
> connect individually through OAuth. No API key, no configuration.

Confirm before submitting whether MCP access is gated to particular Pics.io
plans — if it is, say which, here.

**Does the connector read data, write data, or both**

> Both. Reading is the default. Writing needs a current Micro, Small or
> Enterprise plan or an active trial, MCP Write turned on for the team, and the
> write boxes checked at sign-in.

## Step 6 — Company

| Field | Value |
| --- | --- |
| Company name | TopTechPhoto |
| Company website | `https://toptechphoto.com` |
| Primary contact | Pre-filled from the submitting account; `admin@toptechphoto.com` |

## Step 7 — Authentication

**OAuth with dynamic client registration.** Verified against the live server's
discovery documents:

| Property | Value |
| --- | --- |
| Issuer | `https://mcp.pics.io` |
| Registration endpoint | `https://mcp.pics.io/oauth/register` (DCR supported) |
| Authorization / token | `https://mcp.pics.io/oauth/authorize`, `https://mcp.pics.io/oauth/token` |
| PKCE | `S256` |
| Grants | `authorization_code`, `refresh_token` |
| Scopes | `assets_read`, `collections_read`, `keywords_read`, `customFields_read`, and optional `assets_write`, `collections_write`, `assets_delete` |
| Protected resource | `https://mcp.pics.io/mcp` |

Not a no-auth server, not a custom connection, and no Anthropic-held client
credentials needed. Authentication is required up front — the server answers an
unauthenticated `POST /mcp` with `401`, so this is not the "starts without auth,
individual tools prompt on demand" case.

## Step 8 — Data handling

| Question | Answer |
| --- | --- |
| Whose API is behind the server | **Our own first-party API.** `mcp.pics.io` is a thin wrapper over `api.pics.io`, both operated by TopTechPhoto. |
| Personal health data | No |
| Sponsored content | No |

## Step 9 — Test & launch

Reviewers need a **fully populated** test account — an empty library reads as a
broken connector. The demo account is `anthropic.example@pics.io`.

Fill in the two placeholders (`<PASSWORD>` and the plan name) before pasting,
and confirm the library really contains what the "What's in the account"
section promises. A reviewer who follows these steps and gets an empty result
set fails the submission, and the fix costs another round trip.

**Test setup instructions** — plain text, ASCII only, paste as-is:

```text
TEST ACCOUNT

  Email:    anthropic.example@pics.io
  Password: <PASSWORD>
  Plan:     <PLAN NAME - same feature set real users get>

A standalone Pics.io team with a populated demo library, maintained for this
review. Please tell us if anything in it looks stale or broken.


WHAT'S IN THE ACCOUNT

  - A nested collection tree several levels deep, so both collection search
    and child listing return something.
  - Assets carrying keywords, star ratings, flags, color labels and
    descriptions, so the metadata filters are exercisable.
  - At least one recognized face, for the people filters.
  - PDFs and Office documents with extractable text, for content/OCR search.
  - A mix of images and video, for the file-type filters and for previews.


STEP 1 - SIGN IN TO PICS.IO FIRST

  Go to https://pics.io/login and sign in with the credentials above.

  Do this before connecting. The OAuth consent screen is served by Pics.io,
  so a live session there turns the next step into a single click instead of
  a sign-in inside the popup. Either path works.


STEP 2 - ADD THE CONNECTOR

  In Claude: Settings > Connectors > Add custom connector.
  URL: https://mcp.pics.io/mcp

  Claude discovers the OAuth configuration automatically and registers itself
  through dynamic client registration. There is no client ID or secret to
  enter.


STEP 3 - CONNECT

  Click Connect. A browser window opens on pics.io with a consent screen
  listing the read scopes: assets_read, collections_read, keywords_read,
  customFields_read. If MCP Write is on for the team, it also offers three
  unchecked write choices. Check them to test the write tools. Approve it.

  You are returned to Claude, the connector shows as connected, and the
  read tools become available, plus the write tools if you allowed them.


STEP 4 - EXERCISE EACH TOOL

  Start a new chat and run these in order. Each step reuses the previous
  step's output, so no collection or asset id has to be known in advance.

  1. picsio_search_collections
     "List the top-level collections in my Pics.io library."
     Expect: several collections with ids, names and paths.

  2. picsio_search_collections (scoped)
     "Open the first one and show me what's inside it."
     Expect: that collection's direct children.

  3. picsio_search_assets
     "Find images in that collection, newest first, and show their ratings
      and keywords."
     Expect: assets with ids, names, file types, collections and preview
     URLs.

  4. picsio_search_assets (filters)
     "Now narrow that to 5-star images only."
     Expect: a smaller, correctly filtered set - or a clear statement that
     none match, which is also a correct result.

  5. picsio_search_assets (document text)
     "Search the whole library for PDFs whose text mentions 'pricing'."
     Expect: matches found through extracted document text and OCR, not
     through filenames.

  6. picsio_get_asset
     "Show me the full metadata for the first asset from step 3."
     Expect: keywords, description, collections, dimensions, preview URL.

  7. picsio_show_previews
     "Show me that asset."
     Expect: the asset in a preview card, or a plain preview link in clients
     that do not support cards.

  8. picsio_update_asset_text (only with write access)
     "Set the description of that asset to 'Reviewed'."
     Expect: the new description on that asset.

  9. picsio_trash_assets (only with write access)
     "Move that asset to the trash."
     Expect: a confirmation link. Nothing changes until you open it and
     confirm in Pics.io.


NOTES FOR THE REVIEWER

  - Without the write choices, no tool changes anything. With them, trash and
    bulk changes need a confirmation in Pics.io, and trashed assets can be
    restored there.
  - Every result is filtered by the signed-in user's own Pics.io permissions,
    so a "not found" can legitimately mean "not visible to this account".
  - To disconnect, remove the connector in Claude, or revoke access from
    Pics.io account settings.
  - Questions, or a test account that stops working: admin@toptechphoto.com
```

Before submitting, the portal asks you to confirm you've run every tool
yourself — do that through
[MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) or as a
custom connector in Claude, against this same account.

## Step 10 — Compliance

Seven acknowledgments, all required: directory guidelines, first-party API
usage, financial transactions, AI media generation, prompt injection,
conversation data collection, public documentation. Nothing here is a problem —
the connector works over our own API, moves no money, generates no AI
media, collects no conversation data, and its tool descriptions describe
behaviour without instructing Claude how to act.

---

## Open items before submitting

1. **Public documentation.** Required by the publish date; a help-center article
   or blog post is enough. The repository README is public and accurate, and can
   stand in, but a `help.pics.io` article titled something like "Connect Pics.io
   to Claude" is the better answer and is what users will look for. Docs can be
   shared privately with Anthropic during review if the article isn't live yet.
2. **Icon.** The PNG in the assets folder is 192×192 — fine for a plugin card, likely
   undersized for a directory listing. Export the square mark at 512×512 from
   the brand kit; see [`../assets/README.md`](../assets/README.md).
3. **Test account.** `anthropic.example@pics.io` — create and populate it per
   Step 9, and fill the password into the instructions. This is the most common
   reason a submission stalls.
4. **Slug.** `picsio` is permanent once published. Confirm it with whoever owns
   the brand before you submit.
5. **Plan gating.** Confirm whether MCP access depends on a Pics.io plan tier,
   and say so in Step 5 if it does.
6. **Exercise every tool** through MCP Inspector or a custom connector, against
   the test account, and keep the output — Step 9 asks you to confirm it and a
   generic error from any tool fails review.

## Escalation

`mcp-review@anthropic.com`. Status and reviewer feedback appear in the
[submissions dashboard](https://claude.ai/admin-settings/directory/submissions).
