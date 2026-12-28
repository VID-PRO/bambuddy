# WLED spool search (Filament search → LEDs at the storage location)

This extension connects the **Filament search** (Spool Inventory) with WLED:
while you search the inventory, matching spools light up on the WLED strips at
their storage location – like **BambuTagger-BuddySearch**, but without extra
ESP32/LED hardware, directly through existing WLED controllers.

The printer-status presets of the existing WLED integration stay intact: the
spool search only drives the WLED segments of the configured shelves.

## 1. Prepare WLED

Each shelf needs a **WLED controller** or a **fixed WLED segment** on a shared
controller:

- **Own controller per shelf:** use the default segment `0`; the shelf's LEDs
  start at LED 0.
- **Shared controller:** create one segment per shelf in WLED (e.g. segment 0 =
  shelf 1, segment 1 = shelf 2) and enter that segment ID in Bambuddy. Other
  segments (e.g. for printer status) are not changed. Two shelves cannot use the
  same controller and segment together.
- The segment must contain exactly as many LEDs as the shelf grid:
  `rows × columns × pixels per spool` (at most 300 LEDs per shelf).
- Wiring / LED order: **row by row in a zigzag from the top left** – row 1 left
  to right, row 2 right to left, row 3 left to right, and so on. A spool uses
  `pixels per spool` consecutive LEDs.
- WLED segment features such as grouping, spacing, reverse or mirroring are
  applied by WLED to the indices; Bambuddy assumes a 1:1 mapping.

Example with the default grid (4 rows × 5 columns × 2 pixels = 40 LEDs):

```text
Row 1:  spool(1,1) spool(1,2) spool(1,3) spool(1,4) spool(1,5)   → LEDs 0–9
Row 2:  spool(2,5) spool(2,4) spool(2,3) spool(2,2) spool(2,1)   → LEDs 10–19
Row 3:  spool(3,1) spool(3,2) spool(3,3) spool(3,4) spool(3,5)   → LEDs 20–29
Row 4:  spool(4,5) spool(4,4) spool(4,3) spool(4,2) spool(4,1)   → LEDs 30–39
```

So `Billy-01 Row 2 Col 5` maps to LEDs 10 and 11 (0-based), and
`Billy-01 Row 4 Col 1` maps to LEDs 38 and 39.

> **Note:** WLED must be reachable from Bambuddy over the network (IP address or
> resolvable hostname, `http://` or `https://`, no credentials in the URL).
> `.local` hostnames need working mDNS resolution and may not resolve in Docker.

## 2. Configure Bambuddy

1. Open **Settings → WLED → Spool search highlighting**.
2. Tick **Enable spool search highlighting**.
3. Check the **Location format** (default: `{shelf} Row {row} Col {col}`).
   The placeholders `{shelf}`, `{row}` and `{col}` must each appear exactly
   once; order, separators and literal text are free. Examples:
   - `{shelf} Row {row} Col {col}` → `Billy-01 Row 4 Col 1`
   - `{shelf}/{row}/{col}` → `Billy-01/4/1`
   - `Regal {shelf} Reihe {row} Spalte {col}` → `Regal Billy-01 Reihe 4 Spalte 1`
   - `{row}-{col}@{shelf}` → `4-1@Billy-01`

   Case and extra spaces in the storage location do not matter.
4. Set **Brightness**, **Highlight colour**, **Pulse** and optionally **Use
   spool colour**. With “Use spool colour”, each spool lights up in its own
   filament colour (`rgba` from Bambuddy); otherwise the highlight colour is
   used.
5. Add up to **4 shelves**: name (must match the shelf prefix in the location,
   e.g. `Billy-01`), WLED URL, WLED segment, rows, columns, pixels per spool.
   **Test connection** checks the URL; WLED reports its name, version and LED
   count back.
6. Click **Save**.

Spools need a matching **storage location** in the free-text field
`storage_location` (edit spool → storage location), e.g.
`Billy-01 Row 2 Col 5`. If the location is missing, does not match the format,
or the row/column is outside the shelf grid, the spool is not highlighted.

## 3. Behaviour during search

- As soon as text is entered in the **Filament** search box, the page sends
  the matching spools (including active filter chips) to Bambuddy.
- Matching spools light up on the LED strip of their shelf in the configured
  colour or their own colour. With pulse enabled, brightness fades between
  28 % and 100 % (1.6 s period), matching BuddySearch.
- When the search is cleared, returns no matches, or the page is left, the
  shelf segments are released again (`frz: false`) and the previously
  configured effect / printer status preset continues.
- If the WLED controller was off, Bambuddy switches it on for the highlight
  (`on: true`). It stays switched on after the search ends.
- Shelves without any match are not touched; other segments on the same
  controller stay untouched.
- An empty search (no search text) highlights nothing, even when filters are
  set.
- Searching works in both the built-in inventory and Spoolman mode: the page
  sends each match's storage location and colour itself, so no internal spool
  ID lookup is needed.

## 4. REST API

All endpoints live under `/api/v1/inventory/wled-search`.

| Method | Path | Permission | Description |
| --- | --- | --- | --- |
| GET | `/config` | `inventory:update` | Read the stored configuration |
| PUT | `/config` | `inventory:update` | Save the configuration and apply it immediately |
| POST | `/highlight` | `inventory:read` | Highlight matches; empty clears |
| POST | `/clear` | `inventory:read` | Clear the highlight and release segments |
| POST | `/test-connection` | `inventory:update` | Test WLED `/json/info` |

`POST /highlight` accepts either the spool data sent by the Filament page
(works in Spoolman mode too):

```json
{
  "spools": [
    {"id": 12, "storage_location": "Billy-01 Row 2 Col 5", "rgba": "FF0000FF"}
  ]
}
```

or internal spool IDs that Bambuddy looks up itself (e.g. for other tools):

```json
{"spool_ids": [12, 13]}
```

Empty lists (`{"spools": []}` or `{"spool_ids": []}`) clear the highlight.
Response:

```json
{
  "active": true,
  "matched_spools": 1,
  "located_spools": 1,
  "shelves": [{"name": "Billy-01", "count": 1}]
}
```

`spools` takes precedence when both fields are sent.

## 5. Limits and notes

- At most **4 shelves**, grid **12 × 12**, **1–8** pixels per spool and
  **300 LEDs** per shelf.
- WLED segment IDs: `0–31`.
- WLED receives at most 256 colours per request; larger shelves are split into
  several sequential requests automatically.
- If WLED is unreachable, Bambuddy retries with exponential backoff (2 s, 4 s,
  8 s … capped at 30 s) without blocking the Filament page and logs one warning,
  and repeats a pending `clear` once WLED answers again.
- Do not reuse a shared WLED segment for both printer status and a spool shelf:
  while a search is active, the spool highlight overwrites that segment.
- The configuration is stored as the `wled_spool_search_config` entry in
  Bambuddy's `settings` table and removed by the settings reset.

## 6. Implementation / files

- `backend/app/schemas/wled_spool_search.py` – configuration and API schemas,
  validation, location template compiling
- `backend/app/services/wled_spool_search.py` – location parser, grid and
  colour computation, pulse/frame generation, WLED control
  (`WLEDSpoolSearchManager`)
- `backend/app/api/routes/wled_spool_search.py` – REST endpoints
- `frontend/src/components/WLEDSpoolSearchSettings.tsx` +
  `frontend/src/utils/wledSpoolSearch.ts` – settings section on the WLED tab
- `frontend/src/pages/InventoryPage.tsx` – highlight during the Filament search
  (debounced, cleaned up when leaving the page)
- Tests:
  - `backend/tests/unit/services/test_wled_spool_search.py`
  - `backend/tests/integration/test_wled_spool_search_api.py`
  - `frontend/src/__tests__/components/WLEDSpoolSearchSettings.test.tsx`
  - `frontend/src/__tests__/pages/InventoryPageWledHighlight.test.tsx`
