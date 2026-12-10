# bloodtower-pack-base

Shared **pack-v3** base pack for [Bloodtower](https://github.com/bpaksi/bloodtower). Pack id `base`, version `0.1.0`, kind `base`. Story packs (for example [`bloodtower-pack-ruined-keep`](https://github.com/bpaksi/bloodtower-pack-ruined-keep)) extend it.

## Layout

**Everything is in the single root file `pack.json`.** It is the only source file the compiler reads (`SOURCE_FILE = "pack.json"`): the narrator, the six heroes, the asset graph (atomics, chains and pools), tuning, seal boons and the beat bindings.

| Path | What it holds |
|---|---|
| `pack.json` | The whole pack source (format `pack-v3`) |
| `assets/` | Image, voice and SFX media files (Git LFS) |
| `audio/` | The ambience and music beds (`amb.*`, `mus.*`; Git LFS) |
| `COPY-battle-and-quest.md` | Final player-facing text for the battle, battle-end and quest-payout lines (a pack-v2 era note; see its banner) |
| `characters/`, `beats/`, `quests/`, `media/` | **Empty** (a `.gitkeep` each). They are reserved from the pack-v2 layout and hold nothing; the compiler does not read them. They are kept because nothing depends on their removal. |

Media files are tracked with Git LFS: `.png`, `.webp`, `.jpg`, `.jpeg`, `.wav`, `.m4a`, `.mp3` and `.ogg` (see `.gitattributes`). Run `git lfs install` before cloning, or `git lfs pull` afterwards.

## At a glance

- 1 character (`narrator`, "The Loremaster"; voice Charon), 6 heroes (Halden, Tilda, Silas, Fenn, Calder, Rhian), 16 beat bindings.
- 52 assets, of which 37 are media files (11 images, 9 portraits, 7 voice lines, 4 SFX, 3 ambient beds, 2 music, 1 mouth set) and 1 is a tower cue (`cue.flash`).
- Every media asset now carries a `prompt` and a `lore` line.

## Authoring fields

Source assets in `pack.json` may carry authoring-only fields: `prompt` (how the file was, or would be, made), `lore` (what it is in the story), `status` (`draft` | `final`; missing means final), `redo` and `rejects`. The compiler strips all of them, so they never reach a runtime pack.

## Placeholder media

Twelve files are still tiny placeholders (38 B or 86 B), not art: the eight `bd.*` backdrops (`bd.wild`, `bd.forest`, `bd.mountains`, `bd.north`, `bd.village`, `bd.citadel`, `bd.dungeon`, `bd.dawn`) and the narrator's `por.narrator`, `por.narrator~grim`, `mouth.narrator`, `anchor.narrator`. They pass `pack:lint --release`, which only checks that a file exists.

## Compile

Compile to `~/BloodTower/packs/` using Gamefoundry or `@dark-tower/pack-core` (the package in the bloodtower repo's `packages/pack-core`).

## Lint

`pack:lint` lives in the [bloodtower](https://github.com/bpaksi/bloodtower) repo, not here. It must be run from an engine checkout.

**A story pack needs its base as a sibling folder.** The lint looks next to the pack folder for a folder named after its `extends` id, or `base`. The standard clone names here are `bloodtower-pack-base` and `bloodtower-pack-ruined-keep`, so linting `bloodtower-pack-ruined-keep` directly fails with `P2-2: story ruined-keep extends base; pass its base pack folder.` Stage sibling folders named `base/` and `ruined-keep/` (symlinks are fine):

```sh
# 1. Once: an engine checkout with dependencies (pnpm via corepack)
ENGINE=~/Development/Personal/bloodtower        # your bloodtower checkout
cd "$ENGINE" && pnpm install --frozen-lockfile --ignore-scripts

# 2. Stage the sibling folders
PACKS=~/Development/Personal/BloodTower-Packs   # where the pack repos are cloned
mkdir -p /tmp/pack-lint && cd /tmp/pack-lint
ln -sfn "$PACKS/bloodtower-pack-base" base
ln -sfn "$PACKS/bloodtower-pack-ruined-keep" ruined-keep

# 3. Lint. Use ABSOLUTE paths: pnpm runs the script from inside apps/bloodtower.
cd "$ENGINE"
pnpm --dir apps/bloodtower pack:lint /tmp/pack-lint/base
pnpm --dir apps/bloodtower pack:lint /tmp/pack-lint/ruined-keep
pnpm --dir apps/bloodtower pack:lint /tmp/pack-lint/base --release
pnpm --dir apps/bloodtower pack:lint /tmp/pack-lint/ruined-keep --release
```

Expected: `OK <pack> (pack-v3 source, dev)` (or `release`), plus one warning, `P2-2: pool pool.silence has no variants, so it plays nothing` (the empty pool in base; it prints for both packs).

- Release mode fails on any asset with `status: "draft"` (A1-20). Dev mode only warns.
- Release mode checks that each declared `file` exists. It does **not** check that the media is real, so the 38 B and 86 B placeholder images pass.
- If pnpm cannot write its corepack cache, set `COREPACK_HOME` to a writable folder first.
