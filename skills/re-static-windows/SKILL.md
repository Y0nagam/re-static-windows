---
name: re-static-windows
description: Static reverse engineering of a Windows PE (exe/dll) with re-triage and the Ghidra MCP tools (mcp__ghidra__*). Use for any task that asks what a Windows program does, where a license/key/protection check is, or how a function works. Analysis only, never runs the target.
---
# Static RE of a Windows binary

Everything here is static. On a non-x86 host you cannot run the target anyway: never use wine/qemu,
never patch the original. Work on copies only.

## Step 1. Triage with the vetted helper (always first, never hand-parse PE headers)
```
export PATH=$HOME/.local/bin:$PATH
cd <workdir>
re-triage <dir>          # if you have an extracted folder: lists exe/dll by size
re-triage <file.exe>     # compact summary; full output in ./re/<file>/
```
It gives: hashes, `diec` verdict (language/compiler/packer), PE sections + entropy, imports, the language path, interesting strings.
Add `--deep` only if the task needs capa/floss (slow, minutes).
Archives: `7z x -o./extracted <file>` (rar/zip/7z). Password prompt = BLOCKED, do not guess.

## Step 2. Follow the language path re-triage printed
| Verdict | Do this | Ghidra needed? |
|---|---|---|
| .NET | read C# in `re/<file>/ilspy/`, `grep -rniE 'licen|serial|activat|trial|key' --include=*.cs` | No |
| Go | function names+addresses from re-triage (GoReSym). `main.*` and the app's own package are the code; Go inlines small funcs into `main.main` | Yes, decompile by address |
| PyInstaller | `pyinstxtractor.py`, then `pycdc` on the entry `.pyc` | No |
| Packed (UPX etc.) | report the packer first; UPX: `upx -d -o re/<file>/unpacked.exe <file>` (copy) | After unpack |
| Native C/C++/Delphi/Rust | Ghidra: strings -> xrefs -> decompile | Yes |

## Step 3. Ghidra MCP: exact usage (learned by testing)
1. `mcp__ghidra__import_binary {binary_path: "/abs/path/<file>"}` -> queued in background.
2. `mcp__ghidra__list_project_binaries {}` -> take the exact `name` (looks like `/App.exe-1341e3`) = `binary_name` for all other calls.
   Repeat (with `sleep 20` via Bash between tries) until `analysis_complete: true`. Typically 30-90 s.
3. `search_strings` errors with "String indexing is not complete" for ~30-60 s after load: sleep 20 and retry, max 5 tries.
4. **Decompile by ADDRESS, not by name**: `decompile_function {binary_name, name_or_address: "0x0049d360"}`.
   Name lookup fails for names with dots/namespaces (Go `main.main`, C++ `ns::f`).
   Get addresses from `search_symbols_by_name {query: "^main\\.", functions_only: true}`, re-triage output, or xrefs.
5. Big binaries (Qt/C++ apps): string indexing can take many minutes. Do NOT wait for it and do NOT use line numbers
   from strings.txt. Use `re/<file>/strings_va.txt` (virtual address + string, from `rabin2 -z`) or run
   `rabin2 -z <file> | grep -i <word>` yourself, then `list_xrefs` on that VA: xrefs work right after analysis.
   Strings -> code: `search_strings {query: "licen"}` -> `list_xrefs {name_or_address: "<string addr>"}`.
   In Go, string xrefs land in DATA (string headers), not code: then use the symbol route (4) instead.
6. `disassemble {address, count: 40}` when you need the exact branch instruction and its address.
7. Keep context small: one function per decompile call, no `include_full_code`, no listing all functions.
8. Optional for clarity: `rename_function`, `set_comment`. Never needed for the answer.

## Step 4. Write the answer with evidence
For every claim: file + function name + address + the 3-10 decompiled/disassembled lines it rests on.
- Where the check is, what is compared with what, where the input comes from (stdin/UI/file/registry/network).
- What happens on failure (exit code, message, branch address).
- Negative claims ("no network check", "no other check") need two independent checks (e.g. imports list + string search).
- Anything you could not see, say so. Derived conclusions are "unverified" until confirmed in a separate run.

## Control-flow reasoning (common small-model mistakes, do not repeat)
- A check usually has SEVERAL gates jumping to the same failure block. Before any conclusion, list ALL of them:
  `list_xrefs` on the failure block address (or every `jne/jz <fail>` in the function). Example: a key check with
  five gates (length, two separators, a checksum, an xor); a weak analysis sees only the last one and wrongly
  claims it "bypasses all of them".
- Flipping the LAST branch only affects inputs that already passed the earlier gates. Say exactly which inputs reach it.
- `jne fail` -> to never fail you NOP it (`90`*len). Making it `jmp` means ALWAYS fail. Inverting it means fail on valid input.
- Short jump `74 xx` -> `EB xx` keeps the displacement. `EB FE` is a jump to itself (infinite loop), never a "jmp to target".
- Before writing any branch claim, disassemble 15-20 instructions around it and quote them. Check the target label of each jump.
- If a claim depends on encoding details you did not verify, mark it "unverified", do not present it as fact.
- The Ghidra project is locked by the MCP server while it runs; nothing else may open it concurrently. Use `r2 -q -c "pd N @ addr"` for a quick second opinion.

## Huge functions (large startup functions cause repeated context compaction)
- Never read a big decompile in full. Save it to a file once, then `grep -n <var|string|call>` and `sed -n 'a,bp'` +-15 lines.
- Track one decision variable: find its writes (failure points) and its reads (where it is acted on). The reads are the convergence points.
- Map a decompiled line to an address via a nearby call or string (list_xrefs / disassemble), then disassemble 30 instructions there.
- Write findings into the report file as you go (addresses, bytes, conclusions), so a context compaction cannot lose them.

## Do not
- hand-write PE/pclntab parsers in python (re-triage, GoReSym and Ghidra already do it);
- run r2 `aaa` on whole Go/large binaries (slow, floods context);
- decompile dozens of functions "to understand everything": find the check first, then read only its callees.
