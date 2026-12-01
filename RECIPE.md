# Claude Context

A sidebar section titled "Context" with one row per agent, showing how full its Claude context window is: the agent's title, a percentage, a **compact** button, a thin progress bar and the space name with `used / window` tokens. (`preview.png` is an illustration with sample data.)

![Claude Context](preview.png)

## What you see

- Background `chrome`, a 1px top border (`border`), base text 13px.
- Header, 41px (16px left, 10px right, 14px top, 5px bottom padding): "Context" at 11.5px medium in `dim`; at the right a 26px button, radius 6, with a 14px chevron (down when open, right when minimized).
- A scrolling list, 8px side padding, 2px between rows. Each row (padding 8/6, radius 8, 5px gaps):
  - 18px line: title (truncated, `foreground`), percentage (11px), compact tag (18px high, radius 5, 10.5px semibold on `raised`).
  - A 3px bar, radius 2, on a `border` track.
  - 11px `dim`: space name, then `·` and `used / window` such as `36.4k / 200.0k`.
- Bar color: `done` under 60%, `blocked` from 60%, `working` from 85%. The percentage takes the same color from 60%; below that it is `dim`.
- With no matching session the row says "no data" and the bar is empty. Errors appear under the list at 11px in `working`.

## How it behaves

- **idle** and **done** agents with a matching session: compact is enabled (`muted`, hover highlight).
- **working** and **blocked** agents, or no data: compact is `dim` and does nothing. Agent status changes nothing else in the row.
- The focused agent's row has the `selected` background; rows highlight on hover. Clicking a row focuses its pane.
- Clicking compact types `/compact` and Enter into that agent without also focusing it. The tag becomes a braille spinner with "compacting", on a tinted `blocked` background, and the bar turns `blocked`. It ends when the session's token count changes, or after 180s.
- The chevron shrinks the mod's own layout block to 42px (header only). Clicking again restores the saved size. It is hidden when the mod is not a layout block.
- Data refreshes every 4s; the spinner advances every 250ms.

## Built from

- A personal layout block: `{ "id": "claude-context", "type": "block", "size": { "weight": 1 }, "min": 42, "content": { "mod": "claude-context" } }`. No props, no keys.
- `mods/claude-context/`: `main.js`, `mod.json` (`"place": "none"`), `ctx.py`, `common.py`. Uses the shipped chevron icons in `mods/workspace-chrome/`.
- `herdr`: `agents`, `terminals`, `exec`, `hc`, `theme`, `appHome`, `checking`, `run`, `layout`, `shared`, `setShared`. Commands: `pane.focus`, `layout.resize`. Shared key: `claude-context.size`.
- **Runs programs:** `python3 ctx.py` every 4s, and `hc keys <agent> / c o m p a c t enter` on compact.
- **Reads files outside its folder:** `<profile>/sessions/*.json` and the last 3MB of `<profile>/projects/*/<sessionId>.jsonl` (conversation transcripts), plus `~/.claude/state/herdr-accounts.json` if present. The profile is `~/.claude` unless that file lists more. It makes no network requests and writes none of these files.
- Tokens used: input plus cache tokens of the last non-sidechain assistant `usage`, or `postTokens` of a newer `compact_boundary`. Title: the transcript's `ai-title`. Only sessions whose process is alive count.

## Watch out

- Use `hc keys` to compact. `hc send` wraps text as a message from another terminal, so Claude Code does not run it as a slash command.
- Agents are matched to sessions by title, then by working directory. Agents sharing both can't be told apart.
- The window is assumed to be 200k, or 1M when usage passes 200k or the model name has `[1m]`.
- It depends on Claude Code's local file formats, which may change. Needs `python3`. Agents that aren't Claude Code show "no data".
- The layout block needs `"min": 42`, or minimizing stops at the block's minimum. Shipped layouts are read-only: clone one first.
- If the folder is renamed, update `MOD` and the `mods/claude-context/` path in `main.js`.

## Done when

- `herdr-app check` passes on `mods/claude-context`.
- A running Claude agent shows a percentage and token counts after one response.
- Clicking its row focuses its pane.
- With the agent idle, compact runs `/compact` in it and the spinner ends when the token count changes.
- The chevron leaves only the header, and a second click restores the height.
