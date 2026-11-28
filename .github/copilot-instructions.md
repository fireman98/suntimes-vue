# Copilot review instructions

When reviewing a pull request, focus on actionable bugs, regressions, and compatibility risks introduced by its changes. Support findings with evidence from the diff or relevant project files; distinguish confirmed problems from uncertainty, and avoid unrelated style suggestions.

## Dependency update pull requests

- Check the manifest and lockfile to identify the updated package, old and new versions, whether it is a direct or transitive dependency, and whether it is a production or development dependency. Do not assume a major version is necessarily breaking.
- Consult upstream release notes or changelogs when available. Do not invent breaking changes or migration requirements; say when relevant information is unavailable.
- Consider compatibility with this project’s package manager, Node version, and Vue/Vite toolchain, as well as peer-dependency and engine requirements.
- Trace affected usage in the project when practical. Consider generated assets and build behavior where relevant.
- Assess whether the visible CI checks and tests cover the likely impact. Do not claim checks passed unless their results are available.
- Give a concise risk assessment (low, moderate, high, or unknown), with the evidence and reasoning. Call out migration requirements, validation gaps, or useful manual checks.
- For an actionable issue, explain the smallest reasonable fix. Keep review focused and do not modify files as part of the review.
