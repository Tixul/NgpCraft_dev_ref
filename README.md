# NGPC Dev Wiki

A developer reference for the **Neo Geo Pocket Color** (NGPC) and its Toshiba
TLCS-900/H CPU — hardware registers, graphics, audio, CPU/toolchain, and
reusable game-programming patterns.

The wiki is plain **Markdown** and is rendered to a static
HTML site with [MkDocs](https://www.mkdocs.org/) + the
[Material](https://squidfunk.github.io/mkdocs-material/) theme.

https://tixul.github.io/NgpCraft_dev_ref/

## Automatic release archives

Every push to `main` publishes a GitHub release containing the exact tracked
repository files in `NgpCraft_dev_ref.zip`, plus `SHA256SUMS.txt` to verify the
download. The ZIP contains the Markdown sources, configuration, and license;
local files such as `.venv/`, `.git/`, and generated `site/` output are excluded.

- [Download the latest archive](https://github.com/Tixul/NgpCraft_dev_ref/releases/latest/download/NgpCraft_dev_ref.zip)
- [Browse previous releases](https://github.com/Tixul/NgpCraft_dev_ref/releases)

The **Release repository archive** workflow can also be started manually on
`main` from GitHub Actions. A commit gets one release, tagged `archive-<commit>`;
rerunning the workflow resumes an interrupted draft or keeps an already
published archive intact. No additional repository secret is required.
