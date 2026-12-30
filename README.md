# deadframes

[![BloodPkg](https://bloodpkg.org/badge/beausterling/deadframes.svg)](https://bloodpkg.org/pkg/beausterling/deadframes/)

Find the old render frames eating your disk. Written in [Blood](https://blood-lang.org).

If you make videos with code, Blender or After Effects, every render can leave thousands of numbered images behind.
`deadframes` finds them, adds up the space, and points out the folders that sit next to a video with exactly the same
number of frames.

It only looks. It never deletes, moves or changes a file.

```
$ deadframes ~/Projects

  1.9 GB    2,586 frames  mfm-contest/stage/vault/frames_v5
          ✓ same frame count as laugh-vault-v4.mp4
  1.8 GB    2,580 frames  mfm-contest/vault/anim/frames
  1.1 GB    1,047 frames  mfm-contest/stage/vault/hostB
  1.1 GB    1,273 frames  mfm-contest/stage/beans/host
  797 MB      688 frames  mfm-contest/stage/vault/hostA
          … and 71 more (--all)

13.1 GB of frames in 76 folders
2.5 GB sits next to a video with the same frame count
1,339,400 files checked in 1.5 s. Nothing was deleted.
```

That is a real run on an M2 Mac mini, with the folder already in the system's file cache.

## Install

You need a Mac with Apple silicon (M1 or newer) on macOS 15 or later. In Terminal:

```sh
curl -L https://github.com/beausterling/deadframes/releases/latest/download/deadframes-macos-arm64.tar.gz | tar xz
./deadframes ~/Projects
```

Swap `~/Projects` for the folder you want to check. The program isn't notarized by Apple, so macOS may block a copy
downloaded in a browser. The command above avoids that, and so does building it yourself.

From source, with [Blood](https://blood-lang.org) 0.0.26:

```sh
git clone https://github.com/beausterling/deadframes && cd deadframes
blood test
blood build -o deadframes
```

## Use

```
deadframes [DIR] [--min N] [--all]

  DIR       folder to scan (default: the current one)
  --min N   smallest run of numbered images to report (default 100)
  --all     list every folder, not just the 5 biggest
```

Set `NO_COLOR=1` for plain text.

## How it decides

- **Frames:** 100 or more images in one folder whose names differ only by a number of 3+ digits, like `f_0001.png`.
- **The green line:** it reads the frame count from the index of each nearby `.mp4`, `.mov` or `.m4v` (same folder, or up
  to two folders up) and looks for an exact match. It never decodes the video.
- **A match is a hint, not proof.** Masks and frames extracted *from* a video match too. Look before you delete.

## Good to know

Blood is early pre-alpha, and so is this. Tested only on macOS with Apple silicon.

MIT licensed. Made by [Beau Sterling](https://x.com/beausterling_) with Claude Code.
