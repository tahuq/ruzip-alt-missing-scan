# ruzip-alt-missing-scan design notes

These design notes explain why ruzip-alt-missing-scan keeps its alt missing scan report sorted, small and free of runtime dependencies.

Goal: alt missing scan for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The lang attribute affects hyphenation and screen reader voice, so this case is handled explicitly.
