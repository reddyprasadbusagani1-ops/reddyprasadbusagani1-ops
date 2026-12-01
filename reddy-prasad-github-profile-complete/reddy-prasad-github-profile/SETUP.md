# GitHub Profile README Setup

This package is prepared for the profile repository:
`reddyprasadbusagani1-ops`

## Included files

- `README.md` — complete profile README.
- `.github/workflows/stats.yml` — generates local GitHub statistics SVG files.
- `.github/workflows/snake.yml` — generates the contribution snake and publishes it to the `output` branch.
- `profile/.gitkeep` — keeps the profile folder present in Git.

## Install

1. Download and extract this ZIP file.
2. Open your GitHub profile repository: https://github.com/reddyprasadbusagani1-ops
3. Upload the extracted files and folders to the repository root, preserving the folder structure.
4. Commit the changes to your repository's default branch.

The repository should contain:
- `README.md`
- `.github/workflows/stats.yml`
- `.github/workflows/snake.yml`
- `profile/.gitkeep`

## Enable workflow write permissions

1. Open repository **Settings**.
2. Select **Actions → General**.
3. Find **Workflow permissions**.
4. Select **Read and write permissions**.
5. Save.

## Run the workflows

1. Open the repository's **Actions** tab.
2. Select **Update GitHub Statistics** and choose **Run workflow**.
3. Select **Generate Contribution Snake** and choose **Run workflow**.
4. Wait for both runs to finish successfully.

The statistics workflow creates:
- `profile/stats.svg`
- `profile/top-langs.svg`

The snake workflow publishes its SVG files to a branch named `output`.

## Important notes

- The snake workflow assumes your default branch is named `main`. If your default branch has another name, change `main` in `.github/workflows/snake.yml`.
- The SVG images may not show until the first successful workflow runs.
- The stats workflow uses the `stats-organization/github-readme-stats-action` GitHub Action. If GitHub reports that the action or its inputs have changed, check that action's Marketplace documentation.
- No personal access token is included. The workflows use GitHub's automatically provided `GITHUB_TOKEN`.
- This ZIP does not contain your existing repositories or artwork; it contains only your profile README and its automation files.
