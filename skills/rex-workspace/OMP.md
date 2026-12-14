# Rex workspace scripts in OMP

This file adds the OMP-specific steps for `SKILL.md`; read both. `skill://rex` gives the current `rex` CLI guide.

- In the script's agent tab, use `{ "omp" }` as the command, never a wrapper, so that Rex can resume OMP after a restart.
- On Windows, run `rex` from OMP's eval Python with `subprocess.run([<path to rex.exe>, ...], creationflags=subprocess.CREATE_NO_WINDOW)`, not from bash: console programs started from OMP's bash can flash a window on the user's desktop. the CLI is normally `%LOCALAPPDATA%\Superlogical\Rex\bin\rex.exe`.
