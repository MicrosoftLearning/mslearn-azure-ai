---
name: azdeploy-scripts
description: Author and update azdeploy.py deployment helper scripts for mslearn-azure-ai exercises. Covers the stdlib-only Python workflow, ASCII-only output, cross-shell execution, and client-dependent environment-file contract. Trigger phrases include "update azdeploy", "azdeploy.py", "azdeploy for X exercise", "azdeploy conventions", "add a menu option to azdeploy".
---

# azdeploy.py deployment scripts

Every exercise folder ships a single `azdeploy.py` helper that provisions the Azure resources the student needs. Students launch it with `python azdeploy.py` in every supported shell. Python is the deployment-script standard, not an optional port. Do not create shell-specific deployment scripts or recommend them in exercise instructions or client troubleshooting tips.

**Location convention:** `finished/<topic>/<exercise>/python/azdeploy.py`.

**When to use this skill**

- Creating a new exercise's `azdeploy.py` by copying from a reference exercise.
- Adding a menu option, changing resource names, or adjusting env-file output on an existing script.
- Auditing an existing script for convention drift.

**Reference implementations (gold standard)**

- [finished/amr/pub-sub/python/azdeploy.py](../../../finished/amr/pub-sub/python/azdeploy.py) - error handling, blocking create, retry-safe delete, warning suppression, and dual environment files for a client that reads `os.environ`.
- [finished/aks/configure-aks/python/azdeploy.py](../../../finished/aks/configure-aks/python/azdeploy.py) - cross-platform executable resolution, AKS deployment, and a single dotenv file for a client that calls `load_dotenv()`.

---

## Part 1 - Deployment conventions

Preserve the existing exercise flow, user-visible messages, and Azure CLI arguments unless the requested change requires otherwise.

1. **Header lines are load-bearing.** Preserve the editable variable block above the "DON'T CHANGE" divider: the `Change the values of these variables as needed.` banner, commented examples (`# rg = "<your-resource-group-name>"`, `# location = "<your-azure-region>"`), and **lowercase** `rg` and `location` module variables (not `RG`/`LOCATION`). Students edit this block before running the script.
   - **Promote variables students commonly need to change** into the header block, above the "DON'T CHANGE" divider. Rule of thumb: if students hit subscription/region-specific failures because of that value, it belongs at the top.
   - **AKS scripts specifically:** `AKS_VM_SIZE` lives in the header, not below the divider, because Standard_D2s VM generations vary by subscription and region. Preserve the exercise's selected default and include a comment listing fallback SKUs:
     ```python
     # If the Standard_D2s_v7 SKU is not available in your region, try using Standard_D2s_v5, or Standard_D2s_v6 instead.
     # AKS_VM_SIZE = "Standard_D2s_v7" # Keeping for production
     AKS_VM_SIZE = "Standard_D2s_v6"
     ```
2. **Preserve existing patterns.** When updating an existing script, only touch:
   - Resource names and derived variables below the editable header.
   - Service-specific create/configure/status functions.
   - Menu items and descriptions.
   - Status-check logic for the new services.
3. **Established conventions:**
   - Check if a resource exists (`provisioningState` probe) before creating it.
   - Prefix error messages with `Error: `.
   - Pass state as function arguments.
   - Generate unique resource names using a SHA1 hash of the Azure user object id (first 8 hex chars).
   - Check `az` authentication at script startup; exit with `Please run: az login` if not authenticated.
   - **ASCII-only output.** No check marks, warning symbols, Unicode arrows, box-drawing, or emoji. They render inconsistently across PowerShell hosts and terminals. Use words: `Created`, `Not created`, `Ready`, `WARNING:`, `->`.
4. **Suppress noise but surface real errors.**
   - Capture probe/query output with `capture_output=True` so expected "not found" responses do not print a stack trace. Surface unexpected authentication, permission, and CLI failures rather than treating them as missing resources.
   - Wrap action commands in `run_quiet(description, argv)`: stay quiet on success and print the exit code plus captured output on failure.
   - **Set the CLI env var once, not the flag on every command.** Add this line right after the imports (before any subprocess call): `os.environ.setdefault("AZURE_CORE_ONLY_SHOW_ERRORS", "true")`. Subprocesses inherit this setting on every supported OS/shell. Do not add a per-command warning-suppression flag; real errors must still be surfaced.
5. **Handle create failures and retries robustly without changing the exercise flow.**
    - Prefer a blocking create so the script can detect and explain terminal failures inline. For a long-running deployment, structure the exercise so students leave the deployment terminal running and complete code or other work in VS Code while it provisions.
    - Read the exercise instructions before changing whether a create command blocks. Preserve `--no-wait` only when the exercise genuinely requires the deployment command to return control to the same terminal before provisioning finishes. If practical, reorder independent exercise work before removing or adding `--no-wait`.
   - Before creating, inspect the existing `provisioningState`: `Succeeded` → already exists, return; `Failed`/`Canceled` → delete the stale resource, poll until it is fully gone before recreating (a delete can report success before Azure finishes removing the resource, which otherwise causes a name conflict); empty/null → create; anything else → still provisioning, return.
    - On a blocking create failure, print clear, actionable guidance (capacity/region issues and how to change the region and retry). For a background create, provide that guidance when the later status or retry path observes a failed terminal state.
6. **When asked to update a copied script:**
   - First read the source script to understand existing patterns.
   - Only modify service-specific logic (create, configure, status-check functions).
   - Keep the menu loop, resource-group function, and env-file patterns intact.
   - Update variable names and menu text to match the new exercise.
   - Call `clear_screen()` after a valid menu selection so long-running output stays readable.

---

## Part 2 - Client-dependent environment-file contract

Before adding or updating any environment-file reference or writer, inspect the client code to determine how it consumes configuration. Do not infer the contract from an older deployment script.

- **Sourced into the terminal:** the client reads `os.environ` directly without `load_dotenv()`, and CLI steps use shell environment variables. Generate both `.env` and `.env.ps1` in the same run. Instructions use `source .env` for Bash/zsh/Git Bash or `. .\.env.ps1` for PowerShell.
- **Loaded by the app:** the client calls `load_dotenv()` from `python-dotenv`. Generate a single `.env` in dotenv format (`KEY=value`, no `export` prefix) at the location the client loads. Instructions must not tell students to source it.
- **Not used:** the client has no environment dependency. Generate neither file and omit environment-file instructions and troubleshooting tips.

Never manually create or edit these files; the deployment script generates them. Include only the writer the exercise needs, with no unused helpers.

**Terminal-sourced file formats**

`.env` (bash-source compatible):

```bash
export KEY="value"
```

`.env.ps1` (PowerShell dot-source compatible on PS 5.1 and 7+):

```powershell
$env:KEY = "value"
```

**Encoding and line endings**

- UTF-8 without BOM.
- LF line endings only (no CRLF). Bash and Git Bash choke on CRLF `.env` files; PowerShell reads either but LF stays consistent.
- ASCII-only content in values by default; UTF-8 preserved if a value legitimately needs it.

**Value escaping**

For `.env` (bash `source`), escape in this order: `\` → `\\`, `"` → `\"`, `$` → `\$`, backtick → `\`` (literal backslash-backtick).

For `.env.ps1`, use PowerShell's backtick escapes: backtick → double backtick, `"` → backtick-quote, `$` → backtick-dollar.

The helper below implements both terminal-sourced formats. It is not a dotenv writer.

---

## Part 3 - Python authoring and update workflow

Read the existing Python script, exercise instructions, and relevant client configuration code before editing. For a new exercise, reuse the appropriate Python reference above. Keep changes scoped to the requested behavior.

**Design rules**

- **No shebang line.** Students always launch with `python azdeploy.py`, and shebangs are meaningless on Windows.
- **No module docstring or extra file-level header comment.** The file starts with the `Change the values of these variables as needed.` banner. Students don't need commentary describing what the script is.
- **Stdlib only.** No `azure-*` SDKs, no pip installs. Shell out to `az` and `kubectl` via `subprocess`.
- **Cross-platform targets:** Linux bash/zsh, macOS bash/zsh, Windows PowerShell 5.1 and 7+, Windows cmd, Git Bash on Windows. Every construct must work on all of them.
- **Executable resolution:** never rely on bare `["az", ...]`. Use `shutil.which("az")` (returns `az.cmd` on Windows) and pass the resolved path to `subprocess.run`. Cache resolved paths in a module-level dict.
- **`subprocess.run` calls:** always pass `check=False` explicitly and inspect `returncode` yourself.
- **ASCII-only output** (see Part 1). Verify with `grep -P '[^\x00-\x7F]' azdeploy.py` — must return zero matches before you're done.
- **Cross-shell screen clear:** `os.system("cls" if os.name == "nt" else "clear")`, and on nonzero return fall back to writing ANSI `"\x1b[2J\x1b[3J\x1b[H"` + flush. Git Bash on Windows needs this fallback.
- **Preflight `chdir`.** At startup, resolve `Path(__file__).parent`, verify the exercise-specific anchor file exists (typically `api/Dockerfile` or similar), and `os.chdir()` into the script folder. This makes cwd-relative `az` args (like `az acr build ... api/`) work regardless of where the student launches the script.
- **Ctrl+C:** wrap `main()` with `try/except KeyboardInterrupt` and `sys.exit(130)` for a clean abort.
- **Interactive numbered menu.** Preserve the existing menu flow. No argparse or subcommands.

**Reusable env-file writer**

For terminal-sourced configuration only, reuse this helper from the pub/sub reference. Omit it for dotenv-only clients or exercises without environment dependencies:

```python
def write_env_files(env_vars: dict[str, str], directory: str = ".") -> None:
    """Write .env (bash) and .env.ps1 (PowerShell) side by side.

    Writes UTF-8 without BOM and LF line endings so both bash `source` and
    PowerShell dot-source read them correctly on every supported shell.
    """
    target_dir = Path(directory)
    target_dir.mkdir(parents=True, exist_ok=True)

    def bash_escape(value: str) -> str:
        return (
            value.replace("\\", "\\\\")
            .replace('"', '\\"')
            .replace("$", "\\$")
            .replace("`", "\\`")
        )

    def ps_escape(value: str) -> str:
        return (
            value.replace("`", "``")
            .replace('"', '`"')
            .replace("$", "`$")
        )

    bash_lines = [f'export {k}="{bash_escape(v)}"\n' for k, v in env_vars.items()]
    ps_lines = [f'$env:{k} = "{ps_escape(v)}"\n' for k, v in env_vars.items()]

    with open(target_dir / ".env", "w", encoding="utf-8", newline="\n") as f:
        f.writelines(bash_lines)
    with open(target_dir / ".env.ps1", "w", encoding="utf-8", newline="\n") as f:
        f.writelines(ps_lines)
```

**Instruction markdown updates**

Deployment instructions and client troubleshooting tips must refer to `python azdeploy.py`, with no shell-specific launcher alternatives. Use an unlabeled code fence for this cross-platform command. Environment loading remains client-dependent as described in Part 2; Python deployment does not eliminate shell-specific sourcing commands when the client needs them. Update directly related guidance when script behavior changes, but do not perform an unrelated exercise or HTML cleanup unless requested.

---

## Part 4 - Verification checklist

Run these after authoring or updating a deployment script. Documentation-only changes need only relevant consistency and link checks.

- [ ] Editable header, including lowercase `rg` and `location`, is intact.
- [ ] Azure CLI syntax is verified against command help or official documentation for commands being added or changed.
- [ ] Menu text and exercise flow remain consistent with the instructions.
- [ ] Error messages start with `Error: `.
- [ ] Environment output matches the inspected client: dual sourced files, one dotenv file, or neither.
- [ ] `python3 -m py_compile azdeploy.py` succeeds.
- [ ] `grep -P '[^\x00-\x7F]' azdeploy.py` returns zero matches (ASCII-only).
- [ ] `subprocess.run` calls pass `check=False` explicitly.
- [ ] Every executable goes through `shutil.which()`.
- [ ] Running from a wrong cwd still works (the preflight `chdir` handles it) OR emits the friendly "kept the exercise folder intact" error when the anchor file is missing next to the script.
- [ ] Running without `az login` prints "Error: Not authenticated with Azure. Please run: az login" and exits 1.
- [ ] Create commands preserve the blocking or background behavior described by the exercise instructions.
- [ ] If an environment writer changes: run a temp-dir unit check with values containing `"`, `\`, `$`, and backtick. Confirm UTF-8 without BOM, LF-only line endings, and escaping appropriate to the consuming shell or dotenv loader.

**Agent must NOT**

- Run billable `az ... create` commands to verify. Live provisioning is user-owned.
- Create shell-specific deployment scripts.
- Sign the user into Azure CLI or other command-line tools. Authentication and live provisioning are user-owned.
- Browse or modify the starter folder unless the user explicitly requests it.
