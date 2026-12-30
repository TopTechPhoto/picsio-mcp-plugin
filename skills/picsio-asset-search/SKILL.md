---
name: picsio-asset-search
description: "Find files, folders and their metadata in a Pics.io digital asset library using the Pics.io MCP tools, and make changes there when asked. Use whenever someone asks to find, locate, list, count or pull assets — photos, videos, logos, PDFs, product shots, brand files — or asks what is in a collection, folder, campaign or lightboard, or asks about an asset's keywords, rating, flag, color label, size or upload date. Also use for phrasings like 'do we have a photo of X', 'where are the approved logos', 'show me the hero images from the spring campaign'; for requests to upload, tag, rename, move or trash assets or edit their metadata; or any request naming Pics.io or a DAM library."
---

# Searching a Pics.io library

Pics.io is a digital asset management (DAM) system. The library is a tree of
**collections** (folders) holding **assets** (files). The read tools below are
always available. Write tools are listed only when the user granted write
access; see [Making changes](#making-changes).

## Tools

| Tool | What it does |
| --- | --- |
| `picsio_search_collections` | Find collections by name, path or description, or list the children of one. Returns `id`, `name`, `description`, `path`, `has_child`, `archived` and asset counts. |
| `picsio_search_assets` | Search assets by free text plus filters: type, keywords, faces, assignees, flag, rating, color label, file size, date ranges, collections. Text queries also return matching transcript segments. |
| `picsio_get_asset` | Full metadata for one asset: title, keywords, description, collections, dimensions, transcript status, preview link. |
| `picsio_get_asset_transcript` | Timed, speaker-labelled transcript segments of one video or audio asset. |
| `picsio_get_asset_preview` | A short-lived preview link for one asset. Unsupported files are rejected with an explanation. |
| `picsio_show_previews` | Shows up to 24 assets as a visual preview card in the chat. |
| `picsio_list_keywords` | Keywords with ids, paths and usage counts. |
| `picsio_list_custom_fields` | The library's custom field schema. |
| `picsio_get_metadata_completeness` | How complete metadata is across the library or one collection. |

## The one rule that matters: collections first

Free-text search over a large library is noisy. A collection id is a precise
filter. So for anything that names a **topic, campaign, client, brand, event,
product line or team**, do this:

1. `picsio_search_collections` with that name → pick the matching collection(s).
2. `picsio_search_assets` with `collection_ids: [...]` plus any other filters.

Skip step 1 only when the user names a specific file, or when the query is
genuinely library-wide ("every video uploaded last week").

```
User: "Find the hero shots from the autumn campaign."

picsio_search_collections { query: "autumn campaign" }
  → 68f1…a2  Campaigns / Autumn 2025
  → 68f1…b7  Campaigns / Autumn 2025 / Social cutdowns

picsio_search_assets {
  collection_ids: ["68f1…a2"], query: "hero",
  type: "images", sort_by: "score"
}
```

`collection_ids` searches sub-collections too. Pass `recursive: false` to stay
in one level.

## Picking filters

Translate the user's words into filters instead of stuffing everything into
`query` — filters are exact, free text is fuzzy.

| They say | Use |
| --- | --- |
| "photos", "videos", "PDFs", "raw files" | `type` |
| ".jpg", "PNG files" | `file_extension` or `mime_type` |
| "our best", "5-star", "at least 4 stars" | `rating` + `rating_operator` |
| "approved", "rejected", "flagged" | `flag` |
| "the red ones", a color-coded workflow stage | `color` |
| "tagged X", "keyworded X" | `keywords` (ids) — or put the word in `query`, see below |
| "photos of Anna", "shots with the CEO" | `faces` (ids) |
| "uploaded since June", "changed this week" | `created_after` / `updated_after` |
| "big files", "under 2 MB" | `file_size_min` / `file_size_max` |
| "in the text of the PDF", "the slide that mentions X" | `content` (OCR / document text) |
| "deleted", "archived" | `trashed`, `include_archived` |

`keywords`, `faces`, `assignees` and `created_by` take **ids, not names**. If
you only have a keyword's name, look up its id with `picsio_list_keywords`. For
the rest, put the name in `query` or narrow by collection instead — do not invent ids.

Defaults worth knowing: `recursive` is true, `sort_order` is `desc`,
`*_match` is `oneOf`, `limit` caps at 100.

The full parameter list lives in
[`reference/search-filters.md`](reference/search-filters.md) — read it when a
request needs a filter not in the table above.

## Narrow, then widen

Start specific. If a search comes back empty, loosen one thing at a time and
say what you loosened:

1. Drop the rarest filter (rating, color, flag) before dropping the collection.
2. Broaden the collection (parent instead of child, or `recursive: true`).
3. Shorten `query` to one distinctive word.
4. Try `search_in: ["content"]` for text living inside documents.
5. Only then consider `include_archived: true` or `trashed: true`, and say so.

If it is still empty after that, report that the library has nothing matching.
Never present a near-miss as the answer.

## Reporting results

- Lead with the count and where they came from: *"7 assets in Campaigns /
  Autumn 2025."*
- List name, type, and the metadata the user actually asked about — rating,
  keywords, upload date. Don't dump every field.
- When the user wants to see assets, call `picsio_show_previews` with their ids.
  If no card appears, give the preview links as plain links.
- Call `picsio_get_asset` only for the handful of assets you are discussing in
  depth. Don't fan out over every search hit.
- For more results, pass `next_cursor` back as `cursor` with the same filters
  while `has_more` is true.
- Quote speech only from transcript text (`matches[].text`, or
  `picsio_get_asset_transcript`), never from `description`, which is an AI summary.
- Say plainly when results are ambiguous — two plausible collections, a query
  that matched on filename noise — and ask which one they meant.

## Making changes

If the write tool you need isn't listed, write access is off for this user. Say
so and point to the Pics.io web app. Otherwise:

- Change only what the user asked for, on assets you have identified by id. If
  the target is unclear, ask first.
- Use the single-asset tools for one asset and the `bulk` tools for several.
  Don't loop a single-asset tool to avoid a confirmation.
- Keywords must already exist. Look up the id with `picsio_list_keywords`, and
  custom field titles with `picsio_list_custom_fields`.
- Moving an asset removes it from all its other collections and moves the file in
  the connected storage. Say so before you do it.
- When a tool returns `approval_url`, give the user that link and say that
  nothing has changed yet. Never report the change as done.
- No tool changes ratings, flags or color labels on existing assets, restores
  from trash, deletes permanently, or shares. Point to the web app for those.

| Tool | What it does |
| --- | --- |
| `picsio_update_asset_text` | Change the title or description of one asset. |
| `picsio_add_asset_keywords` | Attach one existing keyword to one asset. New keywords are not created. |
| `picsio_remove_asset_keywords` | Remove one keyword, and its child keywords, from one asset. |
| `picsio_update_asset_custom_fields` | Change one custom field on one asset. |
| `picsio_rename_asset` | Rename one file. The extension stays. |
| `picsio_move_asset` | Move one asset into one collection. It leaves every other collection. |
| `picsio_create_collection` | Create one collection. |
| `picsio_update_collection` | Rename one collection or change its description. |
| `picsio_upload_asset` | Upload one file from an HTTPS URL, or from base64 up to 1 MB. Needs confirmation when it would start AI processing. |
| `picsio_trash_assets` | Move 1 to 100 assets to the trash. There is no permanent delete. |
| `picsio_bulk_set_title` | Set the same title on 1 to 100 assets. |
| `picsio_bulk_set_description` | Set the same description on 1 to 100 assets. |
| `picsio_bulk_add_keywords` | Attach one existing keyword to 1 to 100 assets. |
| `picsio_bulk_remove_keywords` | Remove one keyword, and its child keywords, from 1 to 100 assets. |
| `picsio_bulk_update_custom_fields` | Change one custom field on 1 to 100 assets. |
| `picsio_bulk_move_assets` | Move 1 to 100 assets into one collection. |

## Boundaries

- Results are scoped to the signed-in user's permissions. "Not found" can mean
  "not visible to you" — phrase it that way when it matters.
- Preview URLs come from the tool. Never construct one by hand.
- For *how Pics.io works* rather than *what is in the library* — pricing,
  setup, keywording features, sharing, integrations — use the
  **picsio-help-docs** skill instead.
