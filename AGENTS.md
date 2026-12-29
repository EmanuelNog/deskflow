# deskflow — agent instructions

- **Stage:** implementation (reread this file after every context compaction).
- **Repo role:** Deskflow mouse/keyboard sharing (C++/Qt/CMake).
- **Build:** `cmake -S . -B build && cmake --build build -j`.
- **Test:** `ctest --test-dir build --output-on-failure`.
- **Conventions / rules:** Follow existing CMake presets/docs; platform-specific builds use documented deps in README/docs.
- **Work tracking:** this repo's `.beads` board (`br` from the repo root); standing rules live in `~/.hermes/skills/system/standing-standards/SKILL.md`. Keep project-specific conventions here; no beads workflow block.

## Verification before claiming done

1. Run the test command above (or the documented manual check when no suite exists) and record the command/output.
2. Check `git status --short` so only intended files changed; commit with the bead id when tracked.
