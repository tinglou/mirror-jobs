# Sync Repo to Gitee and/or AtomGit

**English** | [简体中文](./README-cn.md)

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
- Due to network conditions, HTTPS is generally more stable than SSH for Git remotes in this environment, so these mirror workflows use HTTPS endpoints.

## How to Add a New Mirror

1. **Copy an existing workflow**: Duplicate a similar file in `.github/workflows/` (for example, `mirror-mactracker-gitee.yml`) and rename it for the new target.
2. **Update the source repository**: Change `repository:` in the `actions/checkout` step to the GitHub repo you want to mirror (e.g., `owner/repo`).
3. **Update the target remote**: Replace the target HTTPS URL in `git remote add` (Gitee/AtomGit). Prefer HTTPS over SSH for better stability in this environment.
4. **Configure credentials**: Add or reuse the required PAT in GitHub repo Settings -> Secrets and variables -> Actions (e.g., `GITEE_PAT`, `ATOMGIT_PAT`), and reference it in the workflow.
5. **Adjust schedule**: Update `cron` (UTC), `name`, and `run-name` as needed.
6. **Update docs**: Add a row to the "Repositories Mirrored" table in both `README.md` and `README-cn.md`.
7. **Test first**: Run the workflow manually via `workflow_dispatch` in GitHub Actions and confirm the first sync succeeds before relying on the schedule.
