# poxim design notes

These design notes explain why poxim keeps its slash map report sorted, small and free of runtime dependencies.

Goal: slash map for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Symlinks can make two different paths point to one file, so this case is handled explicitly.
