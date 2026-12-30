---
title: Recipes
description: Common tasks with the VerseDB API, from searching the catalog to syncing a collection.
order: 3
---

**Search and paginate the catalog.** All list endpoints (`/series`, `/issues`, `/creators`, `/characters`, ...) accept `?q=` for search, `limit` (per page), and `page`. Walk `meta.last_page` to paginate. Detail endpoints are `/{id}` (e.g. `/api/v1/series/123`).

**Names in other languages.** Catalog entities carry `name_i18n` (one name per language, keyed by BCP 47 tag, such as `{"ja": {"value": "集英社", "source": "manual", "reading": "しゅうえいしゃ"}}`), `aliases_i18n` (alternative names per language) and `original_locale` (the language the entity is from); a character adds `real_name_i18n`, an issue has `name_i18n` alone and a variant `variant_name_i18n`. `name` and the flat `aliases` stay as stored, a series' `original_name` and `original_language` read from `name_i18n` and `original_locale`, and `Accept-Language` changes nothing. `?languages=ja,ko` keeps only those languages in the maps; on `/series` and `/issues`, `languages` is the series-language filter instead, and the maps come back whole.

**A review's language.** Review entries in `GET /api/v1/user/activity` (requires the `read:user` scope) carry `language`, the language the review is written in as a BCP 47 primary subtag (`en`, `es`, `ja`). It is `und` when the language could not be told or the review has no text, and `null` until VerseDB has detected it. Review text comes back as the member wrote it, never translated, so use `language` to decide whether to translate it yourself.

**Barcode lookup** (requires the `lookup:barcode` scope). `GET /api/v1/lookup/upc/{upc}` resolves a scanned barcode to a full issue. A `200` is a unique match; `404` means no match; `409` means several issues share that pre-1995 barcode, so pick from the returned `matches` array. `GET /api/v1/lookup/isbn/{isbn}` covers trades and hardcovers, and `GET /api/v1/lookup/code/{code}` takes a Lunar or Universal distributor code (`0126IM0451`, `DC10251016`) with the same `200`/`404`/`409` answers.

**Cover photo lookup.** `POST /api/v1/lookup/cover` takes a photo of a comic cover as a multipart `image` (JPEG, PNG, GIF, BMP or WebP, up to 5 MB) and matches it by image against every cover in the catalog. `clear_match: true` comes with the `issue_id`, and the `variant_id` when the photo settles which of the issue's covers it is; `clear_match: false` lists up to five `candidates` it could be, best first. Each candidate carries the issue as the issues list returns it with `include=series`. Only the image is compared, so nothing is read off a slab label. It has its own limit: 5 a minute and 100 a day, 15 and 500 on PRO, 15 and 2,000 on Developers Business and 30 and 10,000 on Developers Scale (see [Rate Limits](rate-limits.md)), and `503` means matching is unavailable, not that nothing matched.

**Market data** (VerseDB Developers plans only, [see plans](https://developers.versedb.com/#plans)). `GET /api/v1/issues/{issue_id}/market` returns an issue's market figures: an `estimate` (low, mid and high value with its trend), `prices_by_grade` for raw copies by condition band and for CGC, CBCS, PSA and PGX slabs (fair market value, the 30-day value, trend, the most recent sale's price and date, 30, 60 and 365-day averages and the census population at that grade), `values_by_variant`, the graded `census` and a year of `price_history`. `GET /api/v1/variants/{variant_id}/market` returns the same values by grade for one variant, keyed by the `variant_id` a barcode lookup returns. Individual sale records and listings are not included. Any other token gets `403`, and an issue with market data turned off answers `200` with `market_enabled: false` and empty figures.

**Variant covers.** `GET /api/v1/issues/{issue}/variants` lists an issue's variant covers and `GET /api/v1/issues/{issue}/variants/{variant}` returns one. Beside the name, type, ratio and price, a variant carries `print_run` (how many copies were printed, null when no source states it), `cover_letter` (the letter the cover is listed under, such as `B`, null where covers are not lettered) and `shops`, the comic shops a retailer exclusive was made for, each as `id`, `name` and `slug`. It also carries its own codes, each null when the catalog has none: `upc`, `isbn`, `sku`, `lunar_code`, `universal_code` and `diamond_code`, and `printing`, which printing the edition is (2 for a second printing, null when no source states it). `comic_events` lists the conventions a convention exclusive was made for, each with `id`, `name`, `slug`, `type`, `label`, `print_run` and `notes`. An event's `issue_variants` carry `print_run` and `cover_letter` without `shops`, the codes or `comic_events`.

**Collected editions.** `GET /api/v1/issues/{issue}` carries `collects`, the issues a trade paperback, hardcover or omnibus collects in its order, and `collected_in`, the editions that reprint this issue, oldest release first. Each entry is an issue as the issues list returns it, with its series, up to 500 a side.

**Sync a collection** (requires the `write:collection` scope). `POST /api/v1/issues/{issue}/collection` adds a copy (condition, grading, price paid), `PATCH` updates it, and `DELETE` removes it. With the `read:user` scope, `GET /api/v1/issues/{issue}/collection/check` tells you whether an issue is already owned, and `GET /api/v1/user/collections` pages through everything. This is the flow [ComicTagger](https://github.com/comictagger/comictagger)-style tools use: scan barcode → look up issue → add to collection. Send a `variant_id` to save the copy as one of the issue's variant covers. A copy comes back with `cover_kind`: `catalog` for one of those variants, with the variant itself in `variant`; `custom` for a copy marked as a variant that names none of the issue's variant covers; `main` for the issue's own cover. To retry an add safely, send an `Idempotency-Key` header holding a UUID: for 14 days a repeat with the same key returns the copy the first request added instead of adding another.

**Let a member connect your site** (no token to paste). Send the member to `https://versedb.com/connect` with an HTTPS `redirect_uri`, a `state` and a PKCE `code_challenge` (S256); they approve on versedb.com and come back with a single-use `code`, which your server exchanges at `POST /api/v1/connect/token` for a one-year token with `read:public` and `read:showcase`. The steps are under [Connect to VerseDB](connect.md).

**Manage lists** (requires the `write:list` scope). `POST /api/v1/lists` creates a list, `POST /api/v1/lists/{list}/items` adds entries, `PUT .../items/reorder` reorders them. Browse public lists with `GET /api/v1/lists` or the platform-curated `GET /api/v1/lists/system`.

## Custom fields on copies

Create your fields in Collection Settings on versedb.com or in the VerseDB app. The API lists the definitions and reads or fills values on copies. It does not create fields.

With a token holding `read:user`, call `GET /api/v1/user/collection-fields` to get each field's ID, name, type, position and, for a choice field, its choices. Store field and choice IDs in your integration. Names can change without changing a copy's `updated_at`, so refresh the definitions when you need current names.

On an add or update of a copy, send `custom_fields` in the JSON body as a list of `{id, value}` entries. Use a token with `write:collection` or `write:lists`. This example sets a text field, a number and a checkbox.

```json
{
  "custom_fields": [
    {"id": 12, "value": "Birthday gift"},
    {"id": 13, "value": 25.5},
    {"id": 14, "value": true}
  ]
}
```

The list merges into the copy's saved values. A field left out keeps its value. `null` or blank text clears the named field. Sending `tags` replaces its list. A choice field accepts a choice ID or a name in any capitalization. The response gives you the name in `value` and the ID in `choice_id`. An archived choice can stay on a copy that already holds it, but cannot be newly assigned.

Setting a value needs PRO. Without PRO, that write returns HTTP 403 with `"error": "pro_required"`. Clearing a value or sending back the value already held does not need PRO. Invalid entries return HTTP 422 with an error on `custom_fields.N.id` or `custom_fields.N.value`, where `N` is the entry's position starting at zero.

A full copy response includes `custom_fields` only for a token with `read:user`. Each filled field has `id`, `name`, `type`, `value` and `choice_id`. The list is empty when the copy has no values. Tokens with only showcase or write access receive no custom field values. Keep private field values out of public collection displays.
