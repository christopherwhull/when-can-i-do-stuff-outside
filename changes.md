# Changes — When Can I Do Stuff Outside?

## Session: 2026-12-06

### Moon Phase: Min & Max sliders
- Replaced single Moon Phase slider with two sliders: **Moon ≥** (minimum illumination) and **Moon ≤** (maximum illumination)
- Sliders clamp each other (min can't exceed max)
- Moon filter only activates when range is not the full 0–100% span
- Detail table shows range as `0–100%` when active
- Default: 0% (New Moon) min, 100% (Full Moon) max — effectively "off" by default
- Daylight checkbox hides/shows both moon rows together

### Headline copy: Daylight-only mode
- When "Daylight hours only" is checked, all three headline states now read:
  - *"It's daytime & comfortable right now"*
  - *"Daytime & Comfortable today around 2pm"*
  - *"No daytime & comfortable hours in the next 10 days"*

### Layout: Sidebar + full-width forecast
- Removed 580px max-width body constraint
- Controls moved into a 260px fixed left sidebar
- Output panel takes remaining width with `flex: 1`
- Current conditions panel fixed 240px; Forecast takes the rest
- `width: 100%` on `.out-table` and `#out` to fill the right panel

### Layout: Current stacked above Forecast
- Changed two-panel side-by-side grid to a single-column flex stack
- Current conditions hero box sits above the day strips
- Day strips get the full output panel width
- Header row ("Current" / "Forecast" labels) hidden

### Orange shading for acceptable hours
- Changed acceptable (dry/comfortable) hour cell background from green (`#052e16`) to dark orange (`#431a04`)
- Border changed from green (`#15803d`) to bright orange (`#ea580c`)
- Hero "comfortable now" box updated to match orange border

### Scroll to Noon
- Each day strip now scrolls to center on the **Noon** cell on render
- Replaced previous scroll-to-current-hour behavior

### Run bounding boxes
- Consecutive acceptable hours grouped in a **white-bordered** box
- Consecutive unacceptable hours grouped in a **dark-bordered** box
- Cells collected into runs before rendering; each run wrapped in `.run-ok` or `.run-bad`
- Noon scroll updated to account for run wrapper offset

### Acceptable periods in strip header
- Each day's header row (`strip-lbl`) shows acceptable time windows right-aligned in orange
- Format: `10am–2pm, 5pm–7pm`
- Uses `margin-left: auto` to push to the right edge

### Acceptable periods: bigger + full am/pm
- Window label font size increased to `0.95rem`, weight `700`
- Format changed from `10a–2p` to `10am–2pm`

### Acceptable periods in Results Box
- All day windows now also appear in the Current hero box below the conditions detail table
- Each day listed with its windows in orange, e.g. `Today   10am–2pm`

### Always say Noon
- All time-formatting functions and the cell label use `"Noon"` instead of `"12pm"` or `"12p"`
- Noon scroll finder updated to match `"Noon"` text

### Location autocomplete
- As the user types, suggestions appear from Open-Meteo's free geocoding API (no API key)
- Debounced 250ms; triggers after 2 characters
- Arrow keys navigate list; Enter or click selects and immediately runs the check
- Selecting a suggestion uses the exact lat/lon — no second geocode fetch
- Dropdown closes on outside click or Escape

### GitHub link in sidebar
- Sidebar is now `flex-direction: column`
- GitHub repo link with Octocat icon pinned to the bottom via `margin-top: auto`

### ICS calendar events (clickable time windows)
- Acceptable time windows in the Results Box are now clickable links
- Clicking a window downloads a `.ics` file with a 15-minute VALARM reminder
- Event body includes: forecast conditions (humidity, temperature, feels-like, wind, precipitation chance, sky), forecast fetch time, sunrise/sunset, moon phase, moonrise/moonset, Open-Meteo credit, app link, project link
- Rain vs. snow detection using WMO weather codes + temperature fallback (< 32°F)

### Phone mode (≤700px)
- Body switches to vertical stack (controls top, forecast below)
- Six sliders arranged in a **2-column grid** as Row 1
- Daylight checkbox and Sky dropdown sit below the grid as full-width rows
- Subtitle hidden to save vertical space
- Sidebar GitHub link hidden on phone
- Forecast takes full width below controls
