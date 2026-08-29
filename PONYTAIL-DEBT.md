# Ponytail debt ledger

Generated 2026-08-29 by `/ponytail-debt`. One row per `ponytail:` comment marker.
28 raw grep hits; 9 excluded as prose (SKILL.md convention text, docs/examples
demonstrating the marker, captured model output in benchmark results).

Convention: `ponytail: <ceiling>, <upgrade path>`. Rows tagged `no-trigger`
name no revisit condition — those are the silent-rot candidates.

## .opencode/plugins/ponytail.mjs

- `:86` — mode switch applies from the next message, not the current one. ceiling: one-turn lag. upgrade: synchronous store if same-turn switching ever matters.

## hooks/ponytail-config.js

- `:45` — statusline path embedded only if it matches a safe-charset allowlist. ceiling: no shell escaping; unsafe paths fall back to manual setup. upgrade: full per-shell escaper if a real need appears.
- `:72` — CLAUDE_CONFIG_DIR override note. `no-trigger` (explanation, no ceiling named).
- `:79` — review is never a valid default (#377). `no-trigger` (design invariant, low rot risk).
- `:129` — same #377 invariant at writeDefaultMode. `no-trigger` (design invariant).

## hooks/ponytail-activate.js

- `:78` — same debt as ponytail-config.js:45, at the call site: unsafe path → wire statusline up by hand. upgrade: inherits config.js:45's escaper trigger.

## hooks/ponytail-runtime.js

- `:8` — Copilot detected by sniffing `.vscode/agent-plugins` in CLAUDE_PLUGIN_ROOT (#528). ceiling: layout sniffing breaks silently if VS Code moves agent-plugins. upgrade: drop the sniff once Copilot sets COPILOT_PLUGIN_DATA (or any explicit marker env) itself.

## hooks/ponytail-mode-tracker.js

- `:67` — Qoder gets one folded JSON per invocation (mode-switch confirmation merged into ruleset header). `no-trigger` (host constraint).
- `:106` — same folding at the injection site. `no-trigger` (host constraint).

## pi-extension/index.js

- `:52` — review session-only (#377). `no-trigger` (invariant).
- `:74` — hide indicator, keep ruleset active (#324). `no-trigger` (feature note).
- `:77` — try/catch guards pi-web theme proxy before initTheme. `no-trigger`.

## ponytail-mcp/instructions.js

- `:15` — serves lite/full/ultra only; off/review excluded. ceiling: deliberate surface limit. `no-trigger`.

## benchmarks

- `agentic/tasks.py:394` — full-string-anchored regex rejects newline injection. `no-trigger` (justification, no upgrade path).
- `correctness.js:23` — unfenced response treated as one code block. ceiling: mixed prose+code unfenced answers parse as one block and false-fail. upgrade: heuristic code-span extraction if unfenced false-fails show up in results.
- `correctness.js:50` — python/python3 probed once at load. ceiling: no re-detection mid-run. `no-trigger`.
- `robustness-audit.js:11` — same probe pattern, mirrors correctness.js. `no-trigger`.

## scripts/uninstall.js

- `:33` — statusline splitter handles `&&`/`;` only. ceiling: piped statuslines unsupported. upgrade: explicit won't-fix ("on their own") — stated, not silent.
- `:55` — malformed settings.json → leave intact, warn. ceiling: no repair attempt. `no-trigger`.

---

**19 markers, 13 with no trigger.**

Rot-risk headline: most markers here are *why* annotations rather than the
`ceiling, upgrade path` form SKILL.md prescribes — 6 of 19 name a revisit
condition. The two genuine silent-rot candidates (`hooks/ponytail-runtime.js:8`,
`benchmarks/correctness.js:23`) were given explicit ceilings and upgrade
triggers on 2026-08-29; the remaining `no-trigger` rows are invariants and
host constraints with low rot risk.
