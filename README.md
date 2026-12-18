# claude-statusline

The status line for Claude Code: a single `bash` script that reads the harness's JSON payload on stdin and renders one line at the bottom of the session.

```
~/Work/DMXL/dmon-studio-com  main | DeepSeek V4 Pro  xhigh | 2/5: Custom SVG wordmark    142.3k ██████ 71%
```

Three groups on the left split by a grey pipe, one usage group pushed to the right edge. What each segment means and why it looks the way it does is in [docs/design.md](docs/design.md); what the harness actually hands the script, and what it does with what comes back, is in [docs/payload-contract.md](docs/payload-contract.md).

## Layout

| Group | Shows |
|---|---|
| where | working directory, git branch |
| what answers | model, reasoning effort (colour coded by level) |
| what is worked | `N/M` and a phase title, parsed from a plan doc, led by a glyph saying whether that phase is finished, pending or in flight |
| usage | context tokens, a six cell usage bar, used percentage |

Groups with nothing in them disappear along with their divider, so a non-repo directory with no plan file renders `/tmp | Opus 5   8.2k █████ 12%`.

## Overflow

`COLUMNS` is a budget, not a hint. When the content will not fit, the line sheds it a rung at a time, cheapest loss first, and stops the moment it fits:

| Rung | Effect |
|---|---|
| 1 | working directory collapses to its last folder |
| 2 | phase drops the title, keeping the glyph and `3/5` |
| 3 | working directory drops |
| 4 | usage bar becomes a single separator in the percentage's own colour |
| 5 | phase number drops |
| 6 | effort drops |
| 7 | token count drops, taking that separator with it |
| 8 | branch drops |

The model name and the used percentage are the last two things standing. A separator disappears whenever either of the things it separates does, so a shed segment never leaves a dangling pipe behind.

The order is the `for rung in ...` list in the script, and reordering that list is the whole edit. Below the last rung, where even the model and the percentage do not fit, the script gives up and the harness truncates the line as it always did.

Without this the script simply emitted an over-long line and let the harness cut the tail, which always ate the usage group first: `~/Work/DMXL/dmon-studio-com  main | DeepSeek V4 Pro  xhigh | 3/5: Responsive static composition  122.8k █████…`

## Install

The script is the deliverable; there is no build step. Point Claude Code at it in `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "bash /path/to/claude-statusline/statusline-command.sh",
  "refreshInterval": 1
}
```

`refreshInterval` is what makes the bar track a plan file edit within a second. Without it the command only re-runs on a handful of state changes and each new assistant message.

It is also what the phase group's five second acknowledgement needs (see [The plan doc](#the-plan-doc)). The harness runs no timer of its own, so with no `refreshInterval` the first form holds until the next spawn happens for some other reason. The bar still never names the wrong phase, it just lingers on the finished one.

This machine currently wires it through a symlink at `~/.claude/statusline-command.sh` instead, so `settings.json` keeps its original path. See [docs/design.md](docs/design.md) for why that indirection is the weaker of the two options.

## Configuration

Everything tunable is a constant at the top of the script, plus these environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `CLAUDE_STATUSLINE_PLAN` | `PLAN.md` | plan doc filename to look for |
| `CLAUDE_STATUSLINE_MARGIN` | `4` | columns left free at the right edge |
| `CLAUDE_STATUSLINE_GIT` | `/opt/homebrew/bin/git` | git binary, pinned away from any slow auth wrapper on PATH |
| `CLAUDE_STATUSLINE_FLASH` | `5` | seconds a finished phase is acknowledged before the bar moves to the next one. `0` skips the acknowledgement entirely |
| `CLAUDE_STATUSLINE_STATE` | `$TMPDIR/claude-statusline-<session id>` | where the acknowledgement clock and the last context reading are kept |
| `CLAUDE_STATUSLINE_NOW` | `$EPOCHSECONDS` | override the clock, for tests |
| `COLUMNS` | set by the harness | terminal width, used for right alignment |

Colours live in the `C_*` block at the top of the script, one line each.

## The usage group

The bar shows the share of the full model window in use. It divides `total_input_tokens` by `context_window_size` and rounds to the nearest whole percent. For example, 376.2k tokens in a 1M window shows 38%. Claude Code can report 54% for the same reading when its automatic compaction window is 691.5k. The bar uses that supplied `used_percentage` only as a fallback when the window size is missing or invalid. Automatic compaction still runs on its own schedule.

That makes one payload impossible to take at face value. `used_percentage` is `null` until the first assistant message, and the group is absent for as long as that holds. Once it is a number the harness has found a message to read usage off, and `total_input_tokens` cannot then honestly be zero, since a window holding a message holds thousands of tokens. Zero there means the message carried an all-zero usage object, and the gauge reads a flat 0% until some later message arrives to correct it.

That is not hypothetical. A proxy translating another provider's API into the Messages API emits exactly that shape for any turn whose upstream reported no usage, and the bar empties and refills a turn later. Claude Code discards such a usage in its own `/context` report for the same reason; the status line payload is not given that guard, so the script applies it:

| Payload | Read as | Shown |
|---|---|---|
| `used_percentage` a number, tokens above zero | a reading | that reading, and it is remembered |
| `used_percentage` a number, tokens zero | a message with no usage on it | the last reading remembered, or nothing if there is none |
| `used_percentage` null | no reading yet | nothing, and what was remembered is dropped |

The last row is why a null is handled separately from a zero rather than folded into it. After a `/clear` the window really is empty, and standing in what it held beforehand would be worse than showing nothing.

The reading is kept in the same per-session state file as the acknowledgement clock, and the two are written together, so a render that moves both still costs one write.

## The plan doc

The phase group parses the first plan doc it finds, trying `$cwd/PLAN.md`, `$cwd/docs/PLAN.md`, then the same two at the repo root. The filename is matched case-insensitively, so a lowercase `plan.md`, as the DMXL convention names it, resolves just like `PLAN.md`. Markers, all at column 0:

| Marker | Meaning |
|---|---|
| `- [x]` | done |
| `- [/]`, `- [~]` | in progress, this is the phase the bar names |
| `- [-]` | cancelled, counted but never current |
| `- [ ]` | pending |

Both numbers come from the plan's own `Phase N` labels when it has any, so a plan numbered 0 to 5 reads `3/5`. The word `Phase` is not printed: beside a title, a bare fraction reads as one without spending the columns.

If a checklist item starts with `**title**`, optionally after `Phase N:`, only the text between the first pair of bold markers counts as the title. Both `- [ ] **Setup**: install tools` and `[ ] **Setup** install tools` give `Setup`. The colon is optional, and a checkbox followed directly by a bold title can omit the list bullet.

The 32 character limit applies to the parsed title, not the whole checklist item. Longer titles leave just the phase number and any status glyph. Shorter titles can still be dropped if the line does not fit.

### Which phase gets named

A `[/]` settles it, and that phase is named on its own:

```
2/5: Rendering
```

Without one there are two useful things to say and no room for both, so the group says them in turn. For five seconds it acknowledges the phase just finished, then it settles on the one coming up:

```
✓ 2/5: Extraction        for five seconds
→ 3/5: Rendering         from then on
```

A glyph rather than a word carries the state, which keeps the fraction on the line in both forms. That matters twice: `3 of 5` is worth knowing exactly when you are being told what is next, and the [overflow ladder](#overflow) needs something to collapse to when the title has to go.

The finished phase is the last `[x]` reached before the first pending line, in execution order. A `[-]` is never acknowledged, since cancelling a phase is not finishing it.

Two plans have only one thing to say and so never alternate. Nothing finished yet gives `→ 1/5: Scaffold` at any moment, and nothing left pending gives `✓ 5/5: Ship`.

### The five seconds

The script is stateless and runs only when the harness spawns it, so it keeps one line in `$TMPDIR`: a fingerprint of what is being displayed and the epoch it was first seen. A render whose fingerprint matches inherits that clock, one whose fingerprint differs resets it.

The acknowledgement is therefore derived from the plan's state rather than animated over the top of it, which is what makes the plan changing part way through a non-event:

| Edit the plan mid acknowledgement | What happens |
|---|---|
| tick a further box | the fingerprint changes, so the acknowledgement restarts on the newly finished phase |
| mark the pending phase `[/]` | it leaves the pair altogether and renders that phase at once, with no glyph |
| untick the finished phase | there is nothing to acknowledge, so it shows the pending phase |
| edit prose below the checklist | the fingerprint is unchanged, so nothing restarts |

That last row is why the clock is a fingerprint rather than the plan file's mtime, which would restart the acknowledgement on any edit to the file, including notes nowhere near the checkboxes.

The file is keyed by session id, because two sessions open on the same repo share the plan doc and a clock keyed on the doc alone would have each restarting the other. A stale file from a previous boot fails the fingerprint and resets, and a timestamp in the future gives a negative age, which resets too.

The clock is `$EPOCHSECONDS`, which is bash 5. With no clock the group settles on the pending phase and never acknowledges anything, which is also what `CLAUDE_STATUSLINE_FLASH=0` does and what a state file that cannot be written falls back to.

## Tests

```zsh
./test/render-cases.sh          # render every case
./test/render-cases.sh --check  # assert widths and exit non-zero on drift
```

When `/bin/bash` is older than 4, as it is on macOS, `--check` runs the whole matrix on it first and then on the default `bash`, and fails if either does. The harness spawns `bash` through its own PATH, so which one a session gets is not under this script's control: sessions started by one launcher on the author's machine got 3.2 and the rest got 5.x. `CLAUDE_STATUSLINE_TEST_BASH` pins a single interpreter instead. The script has to stay valid bash 3.2, and on 3.2 there is no `$EPOCHSECONDS`, so the phase group never shows its acknowledgement form there.

The suite covers every optional field, all five effort levels, the usage thresholds, the no-git and no-plan paths, malformed stdin, and right-alignment under both a UTF-8 locale and `LC_ALL=C`. Both glyph forms of the phase group get their own width cases in both locales, since a glyph is one column and three bytes and a form that let one into its measured copy would run two columns long with nothing about the line looking wrong.

A plan titled in Chinese gets a sweep of its own, from the natural width down to the floor. It is the case a character count gets wrong rather than a glyph: eight ideographs are eight characters and sixteen columns, and a script that measures them as eight runs the line eight columns long, whereupon the harness truncates the usage percentage. The suite counts printed columns throughout, not characters, so it agrees with the terminal rather than with a buggy script.

The acknowledgement clock is asserted as a sequence rather than as single renders, because what the group shows depends on what it showed before. The sequence walks a plan through ticking a box, ticking another one part way through the five seconds, editing prose below the checklist, marking a phase `[/]`, unticking, a clock that moves backwards, a missing state file and a corrupt one. `CLAUDE_STATUSLINE_NOW` and `CLAUDE_STATUSLINE_STATE` are what make that deterministic; the whole suite runs on a frozen clock.

The context cache is a sequence too, for the same reason: a zeroed reading means different things depending on whether anything believable came before it. The sequence walks a real reading, a zeroed one held over it, recovery, a genuinely small window that must not be mistaken for a zeroed one, a null that empties the group and drops what was held, a foreign state file and an unwritable one.

The overflow ladder is checked by sweeping every column width from the natural width down to the floor, asserting three things at once: the line is exactly `COLUMNS` minus the margin wide the whole way down, nothing that has been shed ever comes back, and the widths at which things vanish run in the ladder's own order. Sweeping rather than pinning a rendering at a fixed width is deliberate, since the fixture lives under `mktemp` and its path length differs between machines.

## Licence

MIT. See [LICENSE](LICENSE).
