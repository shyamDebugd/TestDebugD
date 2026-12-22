# Project instructions

* This repository is currently minimal: [README.md](../README.md) is the only application or documentation file, and the repository has no package manifest, source tree, build configuration, or test suite.
* Inspect `git --no-pager status --short` and `git --no-pager diff` before editing. Preserve unrelated or uncommitted work.
* Do not assume a framework, package manager, runtime, or test command until it is established by repository files.
* Keep changes small and directly related to the request. Do not introduce a framework, dependency, build system, or generated files without a clear requirement.
* Update [README.md](../README.md) when a change adds setup, usage, or project behavior.
* Use plain Markdown and ASCII by default. Keep Markdown paths relative and use `/` separators.
* If code or dependencies are added, add focused tests for new behavior and document the exact install, build, lint, and test commands in [README.md](../README.md).
* Before finishing, run the repository's smallest relevant validation command. If no build or test command exists, use `git --no-pager diff --check` and summarize any unverified behavior.
