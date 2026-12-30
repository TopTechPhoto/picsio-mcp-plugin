# Pics.io

[Pics.io](https://pics.io) is a digital asset management (DAM) system. A library
is a tree of **collections** (folders) containing **assets** (files) with rich
metadata: keywords, faces, star ratings, flags, color labels, custom fields,
descriptions and extracted document text.

This extension connects to the Pics.io MCP server at `https://mcp.pics.io/mcp`.
It reads by default. Write tools are listed only when the user granted write
access. If they are missing, say so and point the user at the Pics.io web app.

## Tools

| Tool | Purpose |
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

Write tools, one asset or collection at a time:

| Tool | Purpose |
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

Write tools that need confirmation:

| Tool | Purpose |
| --- | --- |
| `picsio_trash_assets` | Move 1 to 100 assets to the trash. There is no permanent delete. |
| `picsio_bulk_set_title` | Set the same title on 1 to 100 assets. |
| `picsio_bulk_set_description` | Set the same description on 1 to 100 assets. |
| `picsio_bulk_add_keywords` | Attach one existing keyword to 1 to 100 assets. |
| `picsio_bulk_remove_keywords` | Remove one keyword, and its child keywords, from 1 to 100 assets. |
| `picsio_bulk_update_custom_fields` | Change one custom field on 1 to 100 assets. |
| `picsio_bulk_move_assets` | Move 1 to 100 assets into one collection. |

These return a Pics.io confirmation link. Nothing changes until the same person
opens the link and confirms. It works once and expires after 10 minutes.

## How to search well

**Collections first.** For anything naming a topic, campaign, client, brand,
event or product line, call `picsio_search_collections` to get a collection id,
then pass it to `picsio_search_assets` as `collection_ids`. A collection id is
an exact filter; free text over a whole library is noisy.

**Use filters, not a longer query.** Map the user's words onto parameters:
`type` for photos/videos/PDFs, `rating` + `rating_operator` for "our best",
`flag` for approved/rejected, `color` for color-coded workflow stages,
`created_after` / `updated_after` for dates, `file_size_min` / `file_size_max`
for size, `content` for text inside PDFs and documents.

**Ids, not names.** `keywords`, `faces`, `assignees` and `created_by` take ids.
`picsio_list_keywords` finds keyword ids. For the others, with only a name in
hand, put it in `query` — free text already covers keywords
and faces — or narrow by collection. Never invent an id.

**Defaults:** `recursive` true, `sort_order` desc, `*_match` `oneOf`,
`limit` max 100. While `has_more` is true, page with `cursor` set to
`next_cursor`.

**On empty results**, loosen one filter at a time — rarest filter first, then
the collection, then shorten the query — and say what you loosened. Report an
empty library honestly rather than offering a near-miss.

## Reporting

Lead with the count and the collection it came from. List name, type, and the
metadata actually asked about. To show visual assets, call `picsio_show_previews`. Results
are scoped to the signed-in user's permissions, so "not found" can mean "not
visible to you" — say so when it matters.

## Making changes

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

## Documentation

Product questions ("how do I set up AI keywording?") are answered by the Help
Center at <https://help.pics.io/en/>, not by these tools. Search
`site:help.pics.io`, then fetch and read the article before answering.
API reference: <https://api.pics.io>.
