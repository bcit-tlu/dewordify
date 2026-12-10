# Nix / WSL notes

`nix-shell` is not a Windows command — Nix lives inside the `Ubuntu` WSL
distribution. All commands below run inside that distro unless noted.

## Enter the WSL environment

From PowerShell/CMD on Windows:

```powershell
# Enter the Ubuntu distro (Nix is installed there)
wsl -d Ubuntu
```

## Verify Nix is installed

Run this from Windows without entering the distro interactively:

```powershell
# One-liner: confirms nix-shell exists inside Ubuntu and prints its version
wsl -d Ubuntu -- bash -lc "command -v nix-shell && nix-shell --version"
```

## Reset the dewordify dev shell (re-download everything on next run)

`nix-shell` downloads this repo's `shell.nix` packages into `/nix/store`.
The shell's packages are only protected while a shell is active — so
**exit nix-shell first**, or the running env keeps a temporary GC root and
garbage collection will only remove build-time leftovers (this also makes
the surgical `nix-store --delete` below fail with "still alive").

```bash
# Inside WSL Ubuntu, but OUTSIDE nix-shell (exit it first if needed):

# Preview which store paths would be deleted (safe, no changes):
nix-collect-garbage --dry-run

# Delete all unreferenced paths (also removes old profile generations).
# WARNING: this affects every nix-shell project on the machine.
# Other projects' shells will re-download their packages on next use:
nix-collect-garbage -d
```

To remove only this repo's realised shell environment instead:

```bash
# Delete just the realised dev-shell output.
# MUST be run OUTSIDE nix-shell.
# An active shell keeps a temporary GC root on its own env.
# Inside a shell this fails with:
#   "Cannot delete path '...-nix-shell' since it is still alive"
exit  # if currently inside nix-shell
cd /mnt/c/Users/arolos/Desktop/github/bcit-tlu/dewordify
nix-store --delete "$(nix-build shell.nix --no-out-link)"
nix-collect-garbage -d   # then remove the now-unreferenced packages
```

## Run the dev shell

```bash
# Inside WSL Ubuntu:
cd /mnt/c/Users/arolos/Desktop/github/bcit-tlu/dewordify
nix-shell

# First run downloads Node 24 + k8s tooling — slow once, cached after.
# The shellHook puts this repo's bin/ on PATH, so:
dewordify file.docx
```

## Exiting

Each `exit` (or `Ctrl+D`) backs you out one level:

```bash
exit   # leave nix-shell — prompt changes from [nix-shell:...] to user@host
exit   # leave WSL — back at the PowerShell prompt
```

Exit `nix-shell` before running `nix-collect-garbage` or the surgical
`nix-store --delete` — an active shell protects its own packages (see
"Reset" above).
