# re-static-windows

A small, reusable **skill + triage helper** for static reverse engineering of Windows PE files,
designed to be driven by an LLM coding agent with a headless Ghidra exposed over MCP.

It was built while running a budget experiment: a **small quantized local model**
(`Cyber-Tiel-Coder-35B-A3B`) doing the mechanical RE grind under MCP tools, supervised by a
cloud model acting as an on-autopilot orchestrator. Everything here is the distilled, reusable
part of that work. Write-up: *Reverse Engineering on a Token Budget* (link in the post).

## What's in here

- **`skills/re-static-windows/SKILL.md`** the skill the agent loads before any RE task. It
  encodes the triage-first order, exact Ghidra-MCP usage, a "huge functions" discipline, and a
  "control-flow reasoning" checklist (the rules that keep a small model from fooling itself).
- **`tools/re-triage`** a deterministic first-pass script. Instead of letting the model
  hand-parse PE headers, it runs the boring part: hashes, `diec` verdict (compiler/packer),
  section entropy, imports, a language-specific next step (.NET / Go / PyInstaller / packed /
  native), and interesting strings with their virtual addresses. The model's first command on
  any binary is this helper.

## Requirements

`diec` (Detect It Easy), `rabin2`/radare2, `pefile`, and a headless Ghidra reachable through an
MCP server (e.g. `pyghidra-mcp`). Optional: `ilspycmd` (.NET), `GoReSym` (Go), `pyinstxtractor`
+ `pycdc` (Python), `capa`/`floss` for `--deep`.

## Use

Drop `skills/re-static-windows/` next to your agent's other skills so it auto-loads for RE
tasks, and put `tools/re-triage` on your `PATH`.

## Scope

Static analysis only. This is defensive and educational tooling for understanding your own
binaries and measuring how well a small local model performs at assisted RE. It ships no target,
no keys, and no bypass.

## License

MIT
