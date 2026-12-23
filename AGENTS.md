# Working on Kometa-Config-and-Collections

## Repository checks and documentation

Compare each library in `config.yml` with the collection URLs it actually loads. Preserve the Movies-only scope of FEL/MEL unless deliberately changed. Separate local Unraid configuration from definitions fetched from GitHub.

Maintain a table of collection names, purposes and sources, including additions, removals, renames, dynamic franchise rules and exceptions. Review overlays, playlists, schedules, automation, minimum counts, deletion behavior, Radarr tags, notifications and required environment variables. Explain deployment, backup and restore effects.

Parse all five YAML files and any new definitions. Compare URL basenames to tracked files and explicit collection keys to the README. Check library scope and tag direction before proposing changes. Avoid live Plex or Radarr writes.

## Every pull request

For every pull request, review README.md and all affected documentation against the proposed source and configuration. Update them in the same PR whenever functionality, configuration, dependencies, architecture or usage changes. Never change working settings just to match prose.

Remove obsolete claims and distinguish plans from implemented behavior. Keep the README concise and organized. Use inventory tables where useful and link longer guides separately. Never expose credentials, tokens, passwords, API keys or other secrets in examples, diffs, logs or PRs.

Before completion, verify paths, links and examples, run the relevant checks above and review the staged diff for secrets. Run `git diff --cached --check`. In the PR description summarize documentation updates or briefly explain why none were needed. Report checks and any validation gaps.
