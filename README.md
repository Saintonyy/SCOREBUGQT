# QUACKTRACK Scorebug

Operator-friendly scorebug system for live broadcast overlays. The scorebug is the clean OBS visual. The operator panel is the control room.

## Files

- `quacktrack-scorebug.html` - OBS/browser overlay.
- `operator-panel.html` - match operator controls.
- `game-state.json` - JSON state fallback/source.
- `CHANGELOG.md` - deeper technical notes and change history.

## Start The Local Server

Run this from the `quacktrack` folder:

```powershell
python -m http.server 8000
```

Then use:

- Operator panel: `http://localhost:8000/operator-panel.html`
- Scorebug: `http://localhost:8000/quacktrack-scorebug.html`

If port `8000` is already busy, use another port:

```powershell
python -m http.server 8001
```

Then replace `8000` with `8001` in the URLs.

## Open The Operator Panel

Open this in your browser:

```text
http://localhost:8000/operator-panel.html
```

Use it to control:

- Team names
- Scores
- Clock and period
- Down and distance
- Possession
- Highlight, red zone, and critical down flags

The panel autosaves changes to browser `localStorage`. It can also connect to `game-state.json` if the browser supports direct file writing.

## Add The Scorebug To OBS

1. Start the local server.
2. In OBS, add a new `Browser Source`.
3. Set the URL to:

```text
http://localhost:8000/quacktrack-scorebug.html
```

4. Set the Browser Source size.
5. Place the scorebug near the bottom center of the scene.
6. Open the operator panel in the same browser environment/origin when using `localStorage` sync.

## Required OBS Browser Source Settings

Recommended settings:

- Width: `1920`
- Height: `1080`
- FPS: `30` or `60`
- Shutdown source when not visible: Off
- Refresh browser when scene becomes active: Off
- Control audio via OBS: Off
- Custom CSS: leave empty unless you intentionally need OBS-specific overrides

The scorebug page has a transparent background in production mode, so it can sit over video cleanly.

## How localStorage Sync Works

The operator panel writes the current game state to:

```text
localStorage["quacktrack.gameState"]
```

The scorebug reads that same key and updates itself when the state changes. This is the fastest local control path and does not require editing files during the match.

Important notes:

- `localStorage` only syncs between pages on the same origin.
- `http://localhost:8000/operator-panel.html` and `http://localhost:8000/quacktrack-scorebug.html` share the same origin.
- `http://localhost:8000` and `http://localhost:8001` do not share the same storage.
- Opening files directly with `file://` is not recommended for live operation.

## How JSON Fallback Works

The scorebug also polls:

```text
./game-state.json
```

It checks the file every second. If `game-state.json` changes, the scorebug ingests the new state.

The operator panel can help with JSON in three ways:

- `Connect game-state.json` writes directly to the file when supported by the browser.
- `Download JSON` exports the current state as a replacement file.
- `Copy JSON` copies the current state for manual editing or external tools.

The panel adds `__updatedAt` to the exported state. The scorebug ignores it visually, but uses it to avoid replacing newer panel data with older JSON data.

## Matchday Checklist

Before going live:

- Start the local server.
- Open the operator panel.
- Open the scorebug URL in OBS.
- Confirm the scorebug appears in the correct scene.
- Set team names.
- Set starting score.
- Set clock and period.
- Set down and distance.
- Set possession.
- Test `+1` on each team, then correct the score.
- Test possession switching.
- Test highlight, then clear flags.
- Confirm OBS Browser Source is not refreshing on scene activation.
- Keep the operator panel open during the match.

During the match:

- Use score buttons for quick changes.
- Use `Ball` buttons to update possession.
- Use `Clear Flags` after red zone or highlight moments.
- Watch the live preview in the panel before big corrections.

After the match:

- Set status to `FINAL`.
- Confirm final score.
- Save or download JSON if a record is needed.

## Troubleshooting

### Scorebug does not update

- Make sure the operator panel and scorebug use the same port.
- Confirm both URLs start with the same origin, for example `http://localhost:8000`.
- Refresh the OBS Browser Source once.
- Open the scorebug in a normal browser tab to confirm it updates there.
- If using JSON, confirm `game-state.json` is valid JSON.

### OBS shows a blank page

- Confirm the local server is still running.
- Open `http://localhost:8000/quacktrack-scorebug.html` in a browser.
- Check that OBS is using the correct port.
- Refresh the Browser Source.

### JSON changes are not appearing

- Make sure the page is served through the local server, not opened directly as a file.
- Confirm the JSON file is in the same folder as `quacktrack-scorebug.html`.
- Check for missing commas, quotes, or invalid values.
- Wait one second; JSON polling is intentionally slower than `localStorage`.

### Operator panel cannot connect to game-state.json

- Some browsers block direct file writing.
- Use `Download JSON` or `Copy JSON` instead.
- `localStorage` sync still works without connecting the JSON file.

### Scorebug reverts to old data

- Check whether an older `game-state.json` is still being served.
- If operating only through the panel, clear or update the JSON file after the match.
- Keep the panel and scorebug on the same local server URL.

## Production Configuration

Recommended production setup:

- Serve the `quacktrack` folder through a stable local HTTP server.
- Use one fixed port for the whole event.
- Point OBS Browser Source to the scorebug URL.
- Keep the operator panel open on the same origin.
- Disable OBS automatic browser refresh on scene activation.
- Avoid editing the scorebug CSS during an event.
- Use `game-state.json` as a backup or integration point for external tools.

For external control systems, write valid state objects to `game-state.json` or send compatible payloads through the existing data connector path.

## Known Limitations

- `localStorage` only works within the same browser origin.
- OBS and a separate desktop browser may not always share the same storage context.
- Direct writing to `game-state.json` depends on browser support.
- JSON polling updates once per second, so it is slower than `localStorage`.
- There is no built-in game clock countdown engine yet; the operator sets the clock text.
- There is no remote multi-device control server yet.
- The panel is designed for manual operation, not official stat-provider integration.

## State Shape

Minimal supported state:

```json
{
  "teamA": "DUCKS",
  "teamB": "WOLVES",
  "scoreA": 21,
  "scoreB": 12,
  "clock": "12:00 Q1",
  "down": "1ST & 10",
  "possession": "B",
  "highlight": false,
  "redZone": false,
  "criticalDown": false,
  "gameStatus": "LIVE"
}
```

Use uppercase team names and football-style clock/down strings for best display.
