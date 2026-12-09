# Handoff: 2026-12-09

Read `CLAUDE.md` first. It covers the layout, the ground rules (no AUR commit or push without explicit approval),
clean-chroot verification and the recurring packaging pitfalls. The auto-memory notes have the detailed history:
`ada-aur-packages.md`, `ada-aur-decisions-2026-12-08.md` and `ada-aur-runtime-findings-2026-12-09.md`.

## 1. Goal

Keep charlie5's ~50 Ada AUR packages (`/eden/os/arch/install/ada-2026/`) building and correct on current Arch, and
work through the findings of the full PKGBUILD review in `ada-2026/PKGBUILD-review-2026-12-08.md`. The status table
at the start of its Tier 3 section says what is done and what is open.

## 2. Current state

- **Everything is pushed.** The only uncommitted repo is `core/spark2014-broken`, the user's work in progress. Also
  leave alone `core/gnatcoverage-broken`, `30.0-gnatstudio-appimage-orig`, and the empty
  `core/gnatstudio-stack/python-e3-testsuite-less_e3_core_py_typed_conflict/` (the user's, from June 2026).
- **Pushed on 2026-12-09:** 57 commits, every one verified in a clean chroot, with remote HEADs checked.
  - **The user's 2026-12-08 decisions (41 repos):**
    - the arch arrays
    - gnatcoll-db docs only in gnatcoll-sql
    - gnatcoverage-bin's python optdepend
    - gnatstudio-bin 1:2026.2-6: `/usr/bin` wrappers, `.desktop` file, icon, aarch64 source and `!debug`
    - all-ada 3.0-2

    Diff: `ada-2026/PKGBUILD-changes-2026-12-09.diff`.
  - **GNAT Studio help plug-ins:**
    - gtkada, aunit 1:25.0.0-3 and polyorb 1:26.2-5 install their help XML in `/usr/share/gnatstudio/plug-ins`, with
      the doc links fixed. `/usr/share/gps` is dead.
    - ada-web-server 1:25.2.0-6 drops its broken Python 2 plug-ins.
  - **Source GNAT Studio runtime fixes:**
    - gnatcoll-bindings 1:27.0w-4 adds `fix-python3-type_new-refcounts.patch`. It fixes a use-after-free that crashed
      GNAT Studio at startup in about half of all launches with Python 3.14.
    - gnatstudio 1:27.0w-3 depends on python-setuptools at runtime, for `distutils`.
    - gtkada 1:27.0w-3 no longer builds the reference manual, and its menu entry is gone.
  - **makepkg flags now reach the compiler:**
    - vss-text, vss-extra, markdown and adasat (27.0w-3)
    - ada_spawn 1:27.0w-2, ahven 2.9-3, florist 2026-3 and inotify-ada 1:2.0.1-3
    - gnatcoll-postgres 1:27.0w-5, whose C file gets `-Werror=format-security` again
- **Host:** upgraded on 2026-12-08 and running linux-lts 6.18.67.
  - ZFS 2.4.4 supports kernels up to 7.2 only, so don't boot mainline 7.3 until zfs-dkms is newer: `/eden` is on ZFS.
  - `openssl-3` must stay explicitly installed, because zfs-utils needs `libcrypto.so.3`.
- **The test harness** (`/eden/os/arch/install/clean-chroot-test`) was deleted at the end of the session. Rebuild it
  from `CLAUDE.md` and section 6.

## 3. Decisions made

- **2026-12-08 items:** see the memory note `ada-aur-decisions-2026-12-08.md`.
  - gnatstudio-appimage stays as it is.
  - `arch=(x86_64)` everywhere, except `any` for arch-independent packages and `(x86_64 aarch64)` for gnatstudio-bin.
    Arch Linux ARM has no gcc-ada.
  - all-ada keeps alire and inotify-ada commented out, because of the e3 conflict (section 5).
- **GNAT Studio plug-ins:** fix the doc menus and drop AWS's plug-ins. aws.py is Python 2, its tools aren't built,
  and its paths are wrong.
- **gtkada reference manual:** the user had stopped installing it on 2026-06-05, because gnatdoc 27 shows GtkAda's
  markup (`<description>`, `# headings`) as literal text. On 2026-12-09 they chose to stop building it too, and to
  remove its Help menu entry.
- **makepkg flags:**
  - Keep upstream's `-O3`/`-Ofast`. Strip `-O2` only where the flags come after upstream's own: markdown, adasat.
  - Use `!lto` where static libraries are installed. adasat keeps its fat LTO objects instead.
  - ahven keeps LTO. It only ships a shared library, and its tests pass.
- **gnatcoll-db 07–12:** only gnatcoll-postgres compiles C, so the other five are unchanged.
- **Deferred:** the remaining ~16 packages that ignore makepkg's flags. They are listed in the review.
- **Earlier decisions:**
  - ada-web-server stays at 25.2.0 with `openssl-4.patch`.
  - polyorb is built `--without-openssl`.
  - Cosmetic and tarball-naming changes wait for each package's next version bump.
  - No pkgrel bump for metadata-only changes.
  - inotify-ada uses Alire's `--release` profile.

## 4. Dead ends

- **Enabling PolyORB's SSL:** OpenSSL 4 removed `TLSv1_method` and friends, so this needs a real port in the
  charlie5/PolyORB fork. A `sed` won't do it.
- **`pacman -S --asdeps openssl-3`:** an orphan cleanup would then remove it, and `/eden` would fail to mount.
- **Reproducing the GNAT Studio crash under gdb:** gdb disables ASLR, which hides the crash. Use
  `set disable-randomization off`.
- **Testing whether a GNAT Studio menu exists with `GPS.Menu.get(path)`:** it never fails, even for a path that
  doesn't exist. Use `GPS.Menu.get(path).action.exists()`.

## 5. Open problems

Nothing is failing. Open, in rough priority order:

- **makepkg flags, the remaining packages:** see the review's status table.
- **RUNPATH:** `/usr/lib/gcc/.../adalib:/usr/lib64` is set on libraries and tools built without gprbuild's `-R`.
  namcap calls it an "Insecure RUNPATH". The fix is to pass `-R`. This is low risk on Arch.
- **python-e3 conflict:** python-e3-testsuite 27.3-2 and python-e3-core 22.10.0-3 both ship
  `site-packages/e3/py.typed`. So alire's checkdepends can't be installed, and alire only builds with `--nocheck`.
  Drafting an AUR comment to the python-e3-testsuite maintainer was offered, but not requested.
- **namcap's "Dependency gcc-ada detected and not included":** seen on gnatcoll-sql and gnatcoll-postgres. It was
  already there and hasn't been looked into.
- **For the user to pass on:**
  - `ada-2026/ALS-note-for-tfl5034.md`: ALS's `lsp_client_glib` is built in dev mode.
  - `ada-2026/gnatcoll-bindings-upstream-issue-draft.md`: the refcount bug, which is still in AdaCore's master.
  - Optionally, `openssl-4.patch` for AdaCore's AWS.

## 6. How to build and test

Follow `CLAUDE.md` ("Verifying in a clean chroot"). Specifics from the last runs:

- **Harness `pacman.conf`:** start from `/usr/share/devtools/pacman.conf.d/extra.conf`, set
  `CacheDir = <test>/pkgcache/ /var/cache/pacman/pkg/`, and append
  `[ada-local]` / `SigLevel = Optional TrustAll` / `Server = file://<test>/repo/$repo/os/$arch`.
- **AUR dependencies:** build these in the chroot first and add them to the local repo.
  - `python-funcy`, for gnatstudio: `makechrootpkg ... -- --nocheck`.
  - `alire`, for inotify-ada: also with `--nocheck`, because of the e3 conflict.
- **Stack build order:** `core/gnatstudio-stack/[0-1][0-9].[0-9]-*`, then `2[0-8].[0-9]-*`. The glob must exclude
  29 and 30. Stack tarballs come from
  `/eden/os/arch/install/archlinux-gnatstudio-support/gnatstudio-sources-2026/`.
- **Runtime tests:** use a throwaway PKGBUILD whose `build()` runs the checks, with the packages under test as
  makedepends from the local repo. For GNAT Studio:
  - run it under `xvfb-run -a gnatstudio -P x.gpr --load=python:probe.py`;
  - in the probe, run the checks and `GPS.exit(force=True)` from a `GPS.Hook("gps_started")` callback;
  - put a fake `xdg-open` on PATH to log which help files the menus open;
  - read GNAT Studio's log (`~/.gnatstudio/log/`) for `PYTHON.ERROR` lines.
- **Checking that flags reach the compiler:**
  - `.ali` `A` lines should show `-fstack-clash-protection` and the expected `-O` level.
  - `nm -A lib.a | grep __gnu_lto_slim` should find nothing.
  - `readelf -d` should show `BIND_NOW`.
  - For C, GCC doesn't record `-W` options in the debug info, so look at the compile line with `gprbuild -v`.
- **Every `makechrootpkg -c` resets the `chroot/<user>` working copy**, so manual experiments under it disappear.
  Package them as test PKGBUILDs instead.

## 7. Next steps

1. **The user passes on the two drafts** in section 5. Optionally, an AUR comment about the e3 conflict.
2. **makepkg flags for the remaining packages.** Each needs its own look at its build system: find where
   `ADAFLAGS` or `-cargs` lands relative to upstream's `-O` level, and add `!lto` if it installs `.a` or `.o` files.
3. **Pass `-R` to gprbuild** where RUNPATH is set.
4. **Optional:** port PolyORB's SSL to OpenSSL 4 in the fork, then drop `--without-openssl`.
5. **At each package's next version bump:** the deferred cosmetic and tarball-naming items.

## 8. Gotchas

- On the host, `makepkg -o` extracts into `/tmp/makepkg`. Set `BUILDDIR` to a scratch directory.
- `mkarchroot` and inspecting a chroot need `sudo`, while `makechrootpkg` is run as the user. `sudo -n` works
  non-interactively here.
- Posting AUR comments needs a logged-in web session. Give the user a script to run in their own terminal, which
  asks for the password with getpass and posts only after confirmation. Never handle the AUR password in chat.
- gprinstall only warns when an `Artifacts` path doesn't exist, and some upstream gpr files compute switches they
  then don't use (`spawn.gpr` ignores `ADAFLAGS`). Check that flags really arrived; don't infer it.
