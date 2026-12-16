# Sync Repo to Gitee and/or AtomGit

This repository uses GitHub Actions to mirror selected GitHub repositories to Gitee and/or AtomGit.

## Repositories Mirrored

| Source (GitHub) | Gitee Mirror | AtomGit Mirror | Schedule (UTC) | Workflow |
| --- | --- | --- | --- | --- |
| [exiftool/exiftool](https://github.com/exiftool/exiftool) | [brightflight/exiftool](https://gitee.com/brightflight/exiftool) | - | `0 18 * * *` (daily) | [mirror-exiftool-gitee.yml](.github/workflows/mirror-exiftool-gitee.yml) |
| [runZeroInc/mac-tracker](https://github.com/runZeroInc/mac-tracker) | [brightflight/mac-tracker](https://gitee.com/brightflight/mac-tracker) | [hanhancat/mac-tracker](https://atomgit.com/hanhancat/mac-tracker) | Gitee: `0 18 * * *` (daily)<br>AtomGit: `0 16 * * *` (daily) | [mirror-mactracker-gitee.yml](.github/workflows/mirror-mactracker-gitee.yml)<br>[mirror-mactracker-atomgit.yml](.github/workflows/mirror-mactracker-atomgit.yml) |

## Notes

- Workflows can also be triggered manually via `workflow_dispatch`.
- Mirror jobs require repository secrets for target platforms (for example, `GITEE_PAT`, `ATOMGIT_PAT`).
- Sync jobs push branches and tags from the upstream repository and prune deleted refs on the mirror.
