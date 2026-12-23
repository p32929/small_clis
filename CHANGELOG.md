# Changelog

What changed in small_clis, newest first. There are no version numbers or releases, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## 2026-09

### Added

- Docs: a README for the whole repo and a Sponsor button (Buy Me a Coffee).

## 2025-08

### Added

- `killport`: frees a port on Windows by stopping whatever is using it, e.g. `killport 3000`.

### Changed

- Docs: get-files README updated.

## 2024-10

### Added

- `get-files`: run it in any folder and it writes every file's contents into one `output.txt`, each in a code block, with or without subfolders.

### Changed

- get-files now gathers all the text first and writes `output.txt` at the end.

### Fixed

- Files that can't be read as text are marked in the output instead of stopping the tool.
