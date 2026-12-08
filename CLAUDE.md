# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repo is the working directory for an AI assistant that helps update the Arch Linux AUR packages maintained by
`charlie5`, which are mostly Ada packages. The repo has no code of its own. The work happens in sibling directories
under `/eden/os/arch/install/`:

- `ada-2026/` holds the packages. Each package directory is a separate AUR git clone
  (`ssh://aur@aur.archlinux.org/<pkgbase>.git`).
  - `ada-2026/<pkg>` holds stand-alone packages, and `ada-2026/core/<pkg>` the larger AdaCore ones.
  - `ada-2026/core/gnatstudio-stack/NN.N-<pkg>` holds the GNAT Studio stack, 01.0-gprbuild-bootstrap to 28.0-gnatstudio.
    The numeric prefix is the build order.
- `archlinux-gnatstudio-support/` (github.com/charlie5/archlinux-gnatstudio-support) holds the stack's source
  snapshot tarballs (`gnatstudio-sources-2026/*.tar.gz`). Their pkgver is `27.0w`.
- `clean-chroot-test/` is the scratch area for clean-chroot builds. Its scripts may be missing, because chroots and
  harnesses get deleted when a job is finished.

## Ground rules

- **Never commit or push to the AUR without the user's explicit approval for that change set.** Approval doesn't
  carry over to later changes.
- Make one commit per package repo. Stage with `git add -u`, and `git add` any new file (such as a patch) by name.
  Untracked files in the package dirs (`PKGBUILD-orig`, downloaded tarballs, built packages) belong to the user: don't
  commit, move or delete them.
- Commit messages use a one-line subject ending with a period, then `- ` bullets explaining each change and why.
- After pushing, check that `git ls-remote origin refs/heads/master` matches the local `HEAD`.
- Leave these alone: `core/spark2014-broken`, `core/gnatcoverage-broken` and
  `core/gnatstudio-stack/30.0-gnatstudio-appimage-orig`, which are the user's work in progress.
- `core/gnatstudio-stack/27.0-ada_language_server` is maintained on the AUR by `tfl5034` (charlie5 is co-maintainer).
  Don't change it. Draft notes for the user to pass on instead.

## Editing a package

- After changing a PKGBUILD, regenerate the metadata in its directory: `makepkg --printsrcinfo > .SRCINFO`.
- Bump `pkgrel` when the built package's contents change. Changes to metadata only (url, comments) need no bump.
- Pin git sources to a commit (`#commit=<sha>`), and give real checksums, not `SKIP`, for files that aren't from git.
- To check for upstream updates, compare against GitHub **releases**, not tags. AdaCore's `vNN.0.0` tags (aunit, aws,
  templates-parser) mark development cycles, not releases. Also check that branch heads actually moved, and that
  every source URL still downloads. phasercat.com and the adacurses `/current/` mirror replace old files.

## Verifying in a clean chroot

The host is not a valid test environment:

- `/etc/makepkg.conf` has `!lto !debug` and `BUILDDIR=/tmp/makepkg`, while AUR users get Arch's stock config with
  `lto` and debug.
- The host also has many build tools installed and may lag behind current Arch.

So verify every change with devtools:

```sh
# Fresh chroot, using stock makepkg.conf. The chroot's parent directory must already exist.
sudo mkarchroot -C <test>/pacman.conf -M /usr/share/devtools/makepkg.conf.d/x86_64.conf <test>/chroot/root base-devel

# Build one package from a staged copy of its git-tracked files (-I installs extra local packages first).
cd <staged pkg dir> && makechrootpkg -c -u -n -r <test>/chroot [-I <pkg>.pkg.tar.zst ...]
```

Harness conventions that matter:

- Stage only `git ls-files`, plus any new files you intend to commit, so the build sees what the AUR will serve.
- gprbuild and the whole stack are AUR-only. To build stack packages, put them in a local file repo, add
  `[ada-local]` to the harness `pacman.conf`, and run `repo-add` after each build.
- Lay the repo out as `<dir>/$repo/os/$arch`. `arch-nspawn` turns `file://` URLs into bind mounts with the regex
  `(.*/)[^/]+/os/.+`, and `/eden/os/...` itself contains `/os/`.
- Give the chroot its own cache first (`CacheDir = <test>/pkgcache/ /var/cache/pacman/pkg/`). Before rebuilding a
  package with the same version, delete the old file from that cache, or pacman rejects its checksum.
- Check results beyond "it built":
  - Diff the new package's file list against the installed or previous package.
  - Scan for build paths with `grep -rIlE '/build/[^/ ]+/(src|pkg)/|/startdir/' --exclude='*.ali'`. `.ali` `D`
    lines and `-ffile-prefix-map` flags are expected.
  - Read the namcap output.
- For runtime-sensitive changes, build a small throwaway test package that has the new package installed with `-I`
  and runs it in `build()`. One example is an AWS HTTPS client/server test.
- Chroots are root-owned and large. When asked to delete them, first check that nothing is mounted under them with
  `findmnt`, then run `sudo rm -rf --one-file-system`.

## Recurring technical pitfalls

- **LTO:** makepkg strips `.gnu.lto_*` sections from static archives and loose `.o` files, so Ada libraries built with
  slim LTO objects ship empty. Affected packages use `options=(!lto)`. adasat needs `-ffat-lto-objects` instead,
  because its `prod` mode forces `-flto`. Detect slim objects with `nm -A` (look for `__gnu_lto_slim`). Check that
  makepkg's flags reach the compiler by looking for `-fstack-clash-protection` in installed `.ali` `A` lines.
- **gprbuild bootstrap:** gprbuild-bootstrap → xmlada → gprbuild (split into libgpr, gprbuild, gprtools and gprname;
  `gprconfig` and `gprinstall` are in gprtools). yay can't resolve this chain by itself. Users must install
  gprbuild-bootstrap and xmlada, then build gprbuild with `makepkg -si`, then gprbuild-toolbox, then the rest.
- **Hidden build dependencies:** many packages build Sphinx HTML and PDF docs that log to files inside the build dir,
  so a missing makedepend only shows as "A failure occurred in build()". The usual doc makedepends are
  `python-sphinx python-sphinx_rtd_theme texlive-binextra texlive-fontsrecommended texlive-latexextra`.
- **gprinstall ignores `DESTDIR`.** Pass `--prefix="$pkgdir/usr"` (or `PREFIX=`), and configure with the real `/usr`
  prefix.
- **langkit** builds a bootstrap Liblktlang only when `import liblktlang` fails, so its PKGBUILD patches that check out
  (otherwise an installed langkit breaks the build). dune needs
  `--prefix=/usr --libdir=/usr/lib/ocaml --destdir="$pkgdir"`.
- **Python packages:** build with `python -m build --wheel --no-isolation` and install with
  `python -m installer --destdir="$pkgdir"`. Byte-compile anything installed outside the wheel with
  `python -m compileall -s "$pkgdir" -p /`.
- **OpenSSL 4:** Arch's `openssl` is 4.x, and `openssl-3` is a compatibility package. ada-web-server carries
  `openssl-4.patch`, and polyorb builds `--without-openssl` until its SSL layer is ported. Check symbols against the
  chroot's `libssl.so.4`, not the host's.
- **Licences (SPDX):**
  - AdaCore libraries are `GPL-3.0-or-later WITH GCC-exception-3.1`, and their tools without the exception are
    `GPL-3.0-or-later`.
  - The VSS, langkit and libadalang family is `Apache-2.0 WITH LLVM-exception`.
  - Licences with exceptions need their licence files installed in `/usr/share/licenses/$pkgname`.
- **`/tmp` is a small shared tmpfs** (about 1M inodes). Don't extract large tarballs there, and point
  `BUILDDIR`, `SRCDEST` and `PKGDEST` at a scratch directory for host builds.
