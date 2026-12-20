# Publishing and discovery

Read this when the user asks to publish, share, distribute, register, or make a Scripting project discoverable, or when a change touches distribution files (`script.json`, `distribution.json`, `scripting-repo.json`, README import links, GitHub topics).

The contracts below are enforced by the official [`ScriptingApp/scripts`](https://github.com/ScriptingApp/scripts) repository and its discovery workflow. Follow them instead of guessing from model memory. If the live repository README, schemas, or workflows differ from this reference, the live repository wins—follow it and report the discrepancy.

## Which publishing path to pick

| Situation | Path | What the agent does |
|---|---|---|
| Maintainer/curated script that belongs in the official catalog | Official `ScriptingApp/scripts` repository | Add a top-level script directory, register its stable slug in `distribution.json`, add the README row + Import link, and open a PR for maintainer review |
| Author-owned repository, single script | Self-publish on GitHub | Put `script.json` + entry file at the repository root, add topic `scripting-script`; no PR needed |
| Author-owned repository, several scripts | Self-publish as multi-script repository | Add root `scripting-repo.json` listing each script's `slug` + `path` (+ optional `tags`), put each script in its own directory, add topic `scripting-script`; no PR needed |
| Still developing locally | Local project only | Keep `script.json` + `index.tsx` project layout; validate with `scripting-ts` before any publishing step |

Third-party authors do **not** need to open a PR to `ScriptingApp/scripts`. Official inclusion is curated: the agent can prepare the directory, `distribution.json` mapping, and README row and open a PR, but must not claim it can merge the PR or run/trigger the release workflow itself. Packaging runs only after a maintainer's change lands on `main`.

## Official repository contract (`ScriptingApp/scripts`)

### Layout

```text
ScriptingApp/scripts/
├── distribution.json          # stable slug -> directory name (source of truth)
├── README.md                  # script table with Import links
└── Script Directory Name/     # one self-contained project per script
    ├── script.json
    ├── index.tsx              # default entry, or `entry` in script.json
    └── optional capability files (widget.tsx, intent.tsx, ...)
```

- `script.json` must include non-empty `name`, `icon`, `color`, and `version` (SemVer `X.Y.Z`). Keep `name` equal to the directory name.
- A script directory is packaged as-is: commit everything it needs (no build step, no Git LFS pointers; script directory size is capped at 20 MiB).
- Keep scripts self-contained; add capability entry files only for capabilities the script actually implements.

### `distribution.json` and stable slugs

`distribution.json` is a JSON object mapping each stable slug to its directory name:

```json
{
  "video-to-live-photo": "Video to Live Photo"
}
```

- Slug format: lowercase ASCII letters/digits separated by single hyphens, 2–48 characters (`^[a-z0-9]+(?:-[a-z0-9]+)*$`).
- The slug determines the `.scripting` filename and the stable download URL. **Never rename or reuse a published slug.**
- If a directory moves, change only its mapping value (and the README source link). Moving a directory is safe; changing its slug is not.
- Removing a directory and its mapping removes that package from the next release and breaks its `latest` download link.
- New script: add the directory, add `"<slug>": "<Directory Name>"`, and add the README row.

### README and Import links

Add one row to the README script table with the script name (linking to the repository directory), a concise description, and an Import link using the stable `.scripting` URL:

```text
https://github.com/ScriptingApp/scripts/releases/latest/download/<slug>.scripting
```

Wrap it in the `https://scripting.fun/import_scripts?urls=...` link format used by existing rows. Keep `latest/download` in the URL; do not copy a version-specific or redirected download URL.

### Release workflow

- Pushing to `main` triggers `.github/workflows/release.yml`, which packages every registered directory, builds `registry.json`, verifies the uploaded assets, publishes the GitHub release, and retains the three most recent automated releases.
- Reserve the `latest` release for these complete releases.
- The workflow refuses unexpected files, submodules, or an unclean checkout; validate the repository state before proposing the change rather than relying on the workflow to fix it.

### Validation before proposing an official change

1. `script.json` and `distribution.json` parse as strict JSON (no comments, trailing commas, or duplicate keys).
2. The directory name matches the mapping value; the slug matches the format and is not an existing or previously retired slug.
3. The entry file exists (`index.tsx` or `script.json` `entry`), capability files match declared capabilities, and no secrets or personal data are committed.
4. Run Scripting diagnostics and `scripting-ts project "<name>"` / `scripting-ts run <file>` where possible, as described in `validation-and-security.md`.
5. State clearly that the script is only *prepared for publication* until a maintainer merges the change and the release workflow completes.

## Third-party self-publish contract

Publish from the author's own GitHub repository. No PR or approval is required, and nothing is merged into the official repository.

Requirements:

- The repository is **public**, **not a fork**, and **not archived**.
- Add the GitHub topic **`scripting-script`** to the repository.
- The repository has either a root `script.json` or a root `scripting-repo.json`.

### Single-script repository

Put `script.json` and its entry file (default `index.tsx`, or the path in `script.json`'s `entry`) at the repository root, next to any optional capability files. The slug is derived from the repository name.

```text
my-script-repo/
├── script.json
├── index.tsx
└── optional capability files
```

### Multi-script repository

Add a root `scripting-repo.json`:

```json
{
  "schemaVersion": 1,
  "scripts": [
    { "slug": "focus-timer", "path": "scripts/focus-timer", "tags": ["productivity"] },
    { "slug": "notes", "path": "scripts/notes" }
  ]
}
```

- `schemaVersion` must be `1`; `scripts` must be a non-empty array.
- Each item requires `slug` (same slug format, unique within the repository) and `path` (relative folder inside the repository, unique, no control characters or parent traversal). `tags` is optional: up to 8 lowercase tags matching `[a-z0-9-]{1,24}`.
- Each listed `path` directory has its own `script.json`, entry file, and optional capability files.
- Entries with an invalid slug/path or duplicates are skipped; if no valid entries remain, the whole repository is skipped.

### `script.json` fields the index reads

| Field | Required | Effect |
|---|---|---|
| `name` | Yes (non-empty) | Display name; missing name skips the script |
| `icon` | Yes (non-empty string) | SF Symbol name; exposed as `icon.symbol` |
| `color` | Yes (non-empty string) | Icon color; exposed as `icon.color` |
| `version` | Recommended | SemVer `X.Y.Z`; missing/invalid version is indexed as `0.0.0` |
| `entry` | Optional | Entry file path, default `index.tsx`; the file must exist |
| `description` / `localizedDescriptions` | Optional | Summary; falls back to README text or the name |
| `localizedNames` | Optional | Localized display names |
| `iconImage` | Optional | HTTPS or `data:image/` icon image |
| `author` / `contributors` | Optional | Author metadata; defaults to the repository owner |
| `permissions` | Optional | String array copied into the entry |
| `tags` | Optional (multi-script) | From `scripting-repo.json`, not `script.json` |

Capabilities are detected from capability entry files present at the top level of the script folder (for example `widget.tsx`, `live_activity.tsx`, `intent.tsx`, `app_intents.tsx`). License is detected from the `LICENSE` file text (for example MIT, GPL-3.0-only, Apache-2.0) or the repository license; otherwise it is `NOASSERTION`.

### Scanner behavior

`.github/workflows/discover.yml` (`Discover community scripts`) scans GitHub with `topic:scripting-script archived:false fork:false`:

- It skips forks, archived repositories, and the `ScriptingApp/scripts` repository itself.
- It downloads each repository archive at the default branch, validates the manifest, `script.json`, and entry file, checks for unresolved Git LFS pointers and oversized script folders, and computes a deterministic tree `sha256` for each script directory.
- It records `repo`, `ref` (default branch), `path`, `sha256`, capabilities, permissions, tags, license, `sourceUrl`, and repository stats.
- Invalid repositories or scripts are skipped with a log message; duplicate slugs in one scan are skipped.
- **No pull request is needed and nothing is merged into the official catalog.** Topic entries are always marked `trust: "unverified"`.
- The scanner is the only writer of the index for these entries; do not hand-edit generated registry files.

## Discovery index

Discovery clients read a single JSON index:

```text
https://raw.githubusercontent.com/ScriptingApp/scripts/registry/registry.json
```

The `registry` branch is regenerated by the scripts repository workflows. It merges official release entries and scanned third-party entries into one `schemaVersion: 1` document (`version`, `generatedAt`, optional `name`/`homepage`, and a `scripts` array).

### Entry fields

| Field | Meaning |
|---|---|
| `slug` | Stable identifier (slug format); used for install/update identity |
| `name`, `localizedNames` | Display name and optional localizations |
| `summary` | Localized summary object; `en` is required (≤300 chars) |
| `icon` | `{ symbol?, image?, color? }` |
| `author`, `contributors` | `{ name, github?, url? }` |
| `version` | SemVer version of the indexed script |
| `path` | Script directory inside the repository (`.` for a root single-script repo) |
| `repo`, `ref` | GitHub `owner/name` and branch/ref |
| `sha256` | Deterministic tree hash of the script directory |
| `package` | Official packages only: `{ url, sha256, size }` for the `.scripting` archive |
| `capabilities` | Capability entry points present (e.g. `widget`, `live_activity`, `intent`, `app_intents`, `notification`, `keyboard`, `assistant_tool`, `spotlight`, `control_widget`, `home_screen`, `translation_ui_provider`, `alarm_live_activity`, `bluetooth`) |
| `permissions` | Declared permission identifiers, if any |
| `tags` | Up to 8 lowercase tags |
| `license` | SPDX identifier or `NOASSERTION` |
| `trust` | `official`, `community`, or `unverified` (see below) |
| `repoStars`, `repoPushedAt`, timestamps, `sourceUrl` | Provenance and freshness metadata |

### Trust levels and precedence

- `official` — packaged from the `ScriptingApp/scripts` release workflow and reviewed there.
- `community` — reviewed/curated third-party entries admitted to the catalog (schema allows it; do not assume an entry is `community` unless the index says so).
- `unverified` — automatically discovered from the GitHub topic `scripting-script`; never reviewed. Always describe these entries as **third-party** (the internal `trust` value stays `unverified`) when presenting or recommending them.

When the same slug exists at more than one trust level, **official entries take precedence**: the merged index keeps the official entry and drops lower-trust duplicates with the same slug. Do not expect an official slug to be shadowed by a third-party repository.

### Installing from the index

Before installing or recommending an entry, especially third-party (`unverified`) ones:

1. Verify the downloaded/staged content matches the entry's `sha256` (and for official packages, verify `package.sha256` of the `.scripting` archive).
2. Check `capabilities` to know which entry files will run, and `permissions` for the privileges the script requests.
3. Inspect `repo`, `ref`, `path`, and `sourceUrl` to read the actual source before running it.
4. Prefer `trust: official` entries when an equivalent choice exists; never upgrade an entry's trust in your wording.

### Refresh cadence

- The discovery workflow runs on a cron schedule every 30 minutes, off the top of the hour (`7,37 * * * *`).
- The same workflow supports manual `workflow_dispatch`, which a maintainer can trigger from GitHub Actions to refresh the index without waiting for the next tick.
- A new topic or newly pushed fix is not instantly visible: it appears after the next workflow run publishes the updated index. Do not claim an entry is indexed until the index actually contains it.

## Publishing validation and security checklist

- [ ] Confirm the publishing path (official PR vs author self-publish) with the user before changing distribution files.
- [ ] Keep secrets, tokens, cookies, private keys, and personal data out of the repository, `script.json`, sample config, and git history; check before committing or making the repository public.
- [ ] Validate `script.json` / `distribution.json` / `scripting-repo.json` as strict JSON with unique keys.
- [ ] Use the slug format `^[a-z0-9]+(?:-[a-z0-9]+)*$` (2–48 chars); never rename or reuse a published slug.
- [ ] Ensure the entry file exists (`index.tsx` or `script.json` `entry`) and capability files match declared capabilities.
- [ ] Set a SemVer `version`; missing versions index as `0.0.0`.
- [ ] Run Scripting diagnostics and `scripting-ts` execution/preview before publishing; finite scripts must call `Script.exit()`.
- [ ] Include a license file (SPDX identifier) or state the license; otherwise the index records `NOASSERTION`.
- [ ] For official contributions, update `distribution.json` and the README Import link, keep the `.scripting` URL on `latest/download`, and open a PR without claiming it is merged or released.
- [ ] For self-publishing, add topic `scripting-script`, confirm the repository is public, not a fork, and not archived, and wait for the next discovery run.
- [ ] For installs from the index, verify `sha256`, review `capabilities`/`permissions`, and describe `unverified` entries as third-party (not official).
