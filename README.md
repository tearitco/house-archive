# house-archive

An emergency copy of **LyfeDesk / TEAR-IT HQ**: a plain-text, file-driven desktop and game-making platform where every window, menu and piece of state is a file, and an AI helper can use the same controls a person does.

Snapshot taken 2026-12-24 from branch `claude` of the main repository (`tearitco/TEARIT-HQ`). This repo only holds snapshots; history lives in the main repo.

## What is in this repo

| File | What it is |
|---|---|
| `x0.parent-level-dev-env-04.04_20261224-104151_git_119mb.7z.001` and `.002` | **The one to use.** Code, docs, data pages, plus 2,270 pictures and 573 3D meshes. Split in 90 MB pieces because GitHub refuses bigger files. Download ALL pieces into one folder. |
| `x0.parent-level-dev-env-04.04_..._medium_54mb.7z` | Smaller older copy: code and docs, **no pictures, no meshes**. Things will look empty. Only use it if you do not care how it looks. |
| `SHA256SUMS.txt` | Checksums. Run `sha256sum -c SHA256SUMS.txt` to prove your download is whole. |

Not inside, on purpose: compiled programs (you build them), sounds and music, raw sprite sheets, logs and run-time state, the git history, and third-party asset packs.

## You will need

- **Linux with X11** (Debian or Ubuntu is what the author runs; other distros should work but the installer script only knows `apt`). It will not work on Windows or Mac as it stands. A Windows port exists as a branch but nobody has run it.
- About 3 GB free disk (the unpacked files are 0.9 GB, plus build output), a normal desktop session (not a bare server), and a few minutes to compile.
- `7z` (Debian/Ubuntu: `sudo apt install p7zip-full`), `gcc`, `git`.

## Get it running (copy these)

```sh
# 1. Put every downloaded piece in one folder, then unpack from the FIRST piece:
7z x x0.parent-level-dev-env-04.04_*_git_*.7z.001

# 2. Go to the house and install the libraries it compiles against (asks for sudo):
cd x0.parent-level-dev-env-04.04/yz.muchiverse/44.xyz.01.00
sh '$.crypts/install-deps.sh'

# 3. Compile everything (a few minutes the first time):
sh '$.crypts/button.sh' build

# 4. Open the game and map editor (the "rpg-edit-hq" board window):
sh '@.apps/rpg-edit-hq/button.sh' run
```

Keep the single quotes: folder names contain `$`, `@`, `&` and `#`, which the shell would otherwise eat.

If a step fails, do not guess. Copy the last 30 lines of its output to your AI helper (see below).

## Let your AI show you around

You said you have an AI helper at home. Paste this to it, with the folder open (Claude Code, Codex, Cursor, anything that can read files and run commands):

> This folder is the LyfeDesk / TEAR-IT house. I am new. First read `x0.parent-level-dev-env-04.04/yz.muchiverse/#.#.calendar-dox/!.HQ-IQ-BOOK/README.md` and `ROADMAP.md` in that book (the folder is called the HQ-IQ-BOOK and holds all the documentation). Then get it built and running on this machine (steps are in the archive README). Then give me a guided tour: open each app one at a time, tell me what I am looking at, and show me the best things it can do with the art and data that are actually in this copy. Check what really exists before you promise something; say "not in this copy" when it is missing. Close each window when we are done with it, and never touch the folder `xyzfs/users`.

Things worth asking it to show you (all from the house's own docs; ask it to check each still works):

- **The editor** (`@.apps/rpg-edit-hq`): a 3D board with a bottom hotbar, a top bar of menus, pages and books. Press the keys the HUD tells you (`y` first person, `u` third person, `i` free roam, `o` bird's eye).
- **Games built as data:** Teropoly (a property game), the Doom hangar, `rmmc` (an island with a tutorial), `huum` (walkable MakeHuman bodies in furnished buildings), civ-planet.
- **Real-city slices:** San Francisco's Union Square and Charleston's Broad and Meeting Streets as walkable 3D at 1 cell = 1 metre, with latitude/longitude under the minimap.
- **The `+phone`:** phone windows with apps, an app store and a texting app.
- **The harnesses:** hundreds of test cases written as data. Ask the AI to run one and open the screenshot it produces.

## Honest warnings

- It is a one-person lab project, large and uneven. Docs mark claims as `proven`, `building`, `designing` or `planned`; trust `proven`.
- First person and third person views, car drivers and a few other things are known unfinished. The book says which.
- Some folders hold the author's unpublished story world and design notes. They are here because the owner chose to include them. They are not licensed for reuse.
- It was built and tuned on a deliberately weak, low-RAM computer, so on a normal modern PC with plenty of RAM it should feel fast with lots of headroom. (The author's own heavy jobs, such as 3D renders for films, run on a 12-thread, 62 GB RAM machine.)
- Do not run the scripts with `sudo`. Only the dependency installer asks for it.

## Checking your download

```sh
sha256sum -c SHA256SUMS.txt
7z t x0.parent-level-dev-env-04.04_*_git_*.7z.001
```
