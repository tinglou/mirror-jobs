# 同步仓库到 Gitee 和/或 AtomGit

[English](./README.md) | **简体中文**

本仓库使用 GitHub Actions 将选定的 GitHub 仓库镜像同步到 Gitee 和/或 AtomGit。

## 已镜像仓库

| 源仓库（GitHub） | Gitee 镜像 | AtomGit 镜像 | 调度时间（UTC） | Workflow |
| --- | --- | --- | --- | --- |
| [exiftool/exiftool](https://github.com/exiftool/exiftool) | [brightflight/exiftool](https://gitee.com/brightflight/exiftool) | - | `0 18 * * *`（每天） | [mirror-exiftool-gitee.yml](.github/workflows/mirror-exiftool-gitee.yml) |
| [runZeroInc/mac-tracker](https://github.com/runZeroInc/mac-tracker) | [brightflight/mac-tracker](https://gitee.com/brightflight/mac-tracker) | [hanhancat/mac-tracker](https://atomgit.com/hanhancat/mac-tracker) | Gitee：`0 18 * * *`（每天）<br>AtomGit：`0 16 * * *`（每天） | [mirror-mactracker-gitee.yml](.github/workflows/mirror-mactracker-gitee.yml)<br>[mirror-mactracker-atomgit.yml](.github/workflows/mirror-mactracker-atomgit.yml) |

## 说明

- Workflow 也支持通过 `workflow_dispatch` 手动触发。
- 镜像任务需要配置目标平台对应的仓库 Secrets（例如 `GITEE_PAT`、`ATOMGIT_PAT`）。
- 同步任务会推送上游仓库的分支和标签，并清理镜像端已删除的引用（`--prune`）。
- 受网络环境影响，Git 远程地址使用 HTTPS 通常比 SSH 更稳定，因此本仓库的镜像 workflow 统一使用 HTTPS 地址。

## 如何新增一个镜像

1. **复制现有 workflow**：在 `.github/workflows/` 下复制一个最接近的文件（例如 `mirror-mactracker-gitee.yml`），按目标仓库重命名。
2. **修改源仓库**：将 `actions/checkout` 中的 `repository:` 改为要镜像的 GitHub 仓库（如 `owner/repo`）。
3. **修改目标地址**：更新 `git remote add` 中的目标仓库 HTTPS 地址（Gitee/AtomGit）。建议使用 HTTPS，不要使用 SSH。
4. **配置凭据**：在 GitHub 仓库 Settings -> Secrets and variables -> Actions 中添加或复用所需 PAT（如 `GITEE_PAT`、`ATOMGIT_PAT`），并在 workflow 中引用对应 secret。
5. **调整调度时间**：按需修改 `cron`（UTC 时间）和 `name`/`run-name`。
6. **更新文档**：在 `README.md` 和 `README-cn.md` 的“已镜像仓库”表格中新增一行。
7. **测试运行**：在 GitHub Actions 页面手动触发 `workflow_dispatch`，确认首次同步成功后再依赖定时任务。
