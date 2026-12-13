# Handoff: 2026-12-09

Read `CLAUDE.md` first. It covers the layout, the ground rules (no AUR commit or push without explicit approval),
clean-chroot verification and the recurring packaging pitfalls. The auto-memory notes have the detailed history:
`ada-aur-packages.md`, `ada-aur-decisions-2026-12-08.md` and `ada-aur-runtime-findings-2026-12-09.md`.

## 1. Goal

Keep charlie5's ~50 Ada AUR packages (`/eden/os/arch/install/ada-2026/`) building and correct on current Arch, and
work through the findings of the full PKGBUILD review in `ada-2026/PKGBUILD-review-2026-12-08.md`. The status table
at the start of its Tier 3 section says what is done and what is open.

## 2. Current state

- **The makepkg-flags pass is pushed** (2026-12-09, 20 repos, remote HEADs checked): aunit, parse_args,
  gnatsymbolize, adaogg, vulkada, adacurses, sdlada, kazakov_simple_components, ada-web-server, polyorb, and stack
  06.0, 15.5, 16.0, 17.0, 18.0, 19.0, 20.0, 25.0, 26.0 and 26.5. It includes the -O2 regression fix for langkit, gpr2
  and gnatcoll-bindings (section 3). Diff: `ada-2026/PKGBUILD-flags-pass-2026-12-09.diff`. Every package now gets
  makepkg's flags.
- **Doc-build fixes pushed** (2026-12-09). Every package whose doc build logs to files (gpr2, templates_parser,
  gnatdoc, ahven, gprbuild, aunit, gnatcoll-core, gnatcoll-sql, polyorb, ada-web-server) now prints the end of those
  logs if the doc build fails. Fixes for raw markup in the shipped guides:
  - gpr2 27.0w-5: `:smap:` → `:samp:` (upstream typo, gone from upstream's reworked docs).
  - polyorb 26.2-7: enables `sphinxcontrib.bibtex` (new makedepend `python-sphinxcontrib-bibtex`), which upstream
    had disabled, and fixes the RT-CORBA chapter's include path.
  - ada-web-server 25.2.0-8: `|CLOSE_ONE_EXEC|` → `|CLOSE_ON_EXEC|` (upstream typo, still in AWS master).
- **check() batch 1 pushed** (2026-12-09): aunit, parse_args, sdlada and ada_spawn (ahven already had one). The
  survey of all upstream test suites, ranked, is `ada-2026/check-survey-2026-12-09.md`.
- **check() batch 3 pushed** (2026-12-09, remote HEADs checked): xdiff-ada, inotify-ada, ini_file_manager and
  kazakov_simple_components (57 of its tests).
- **kazakov_simple_components 4.84-1 pushed** (2026-12-13, cf7d823): the user's report led to 4.84, which fixes
  both upstream bugs that 4.83-5 had patched (a use-after-free in Generic_Discrete_Map, and
  Persistent.Single_File.Create never opening its file), so the patches are gone. check() runs 59 tests.
  test_ieee_754 still builds at -O0, because 4.84 fixed only its two "-" overflow checks; a follow-up for the two
  "+" ones is drafted at the end of `ada-2026/kazakov-upstream-report-draft.md`. Kazakov also replaced the 4.83
  tarball in place, which had broken 4.83-5's checksum.
- **sphinxcontrib-adadomain 26.1-3 pushed** (2026-12-09, 938d358): its new check() found that the extension
  aborted Sphinx on every Ada declaration with Docutils 0.23, and on subprograms without libadalang (upstream
  #10). Both are patched; libadalang stays optional (the user's choice). Drafts for upstream:
  `ada-2026/adadomain-upstream-issue-draft.md`.
- **sphinxcontrib-adadomain 27.0-1 pushed** (2026-12-09, eafb100): the 12-07 sweep had missed AdaCore's
  `release/27.0` branch. 27.0 renames `ada:generic_package` to `ada:generic-package` (no alias), and its wheel
  shipped `sphinxcontrib/__init__.py` (a pkg_resources namespace over the shared directory), now patched out.
  polyorb's fork is already release/27.0 plus the user's commits (pkgver still says 26.2).
- **Harness:** the chroot build copies were deleted on 2026-12-09 (48 GB); `root`, the local repo and the
  staged packages remain, so batch 2 can be re-verified from `tests/check-*`.
- **check() batch 2 is uncommitted and waits for the e3 adoptions** (the user's choice, 2026-12-09). All 8 pass in the
  chroot with the local fixed e3 packages. gnatformat, adasat, libadalang-tools and gnatdoc only gain check(). The
  other four also change their packages, three for bugs the tests found and one for the library audit below:
  - prettier-ada 27.0w-4: backports upstream ff02f3fa (freed memory in JSON label/separator texts) as the new file
    `fix-json-label-and-separator-texts.patch`.
  - templates_parser 27.0w-4: the static `libtemplates_parser.a` lacked `templates_parser-xml.o`. Upstream's docs
    build re-archives the static library without `TP_XMLADA`, whose default is `Disabled`. build() now passes
    `TP_XMLADA=Installed` and `ADAFLAGS` to `make build-doc`.
  - lal-refactor 27.0w-5: the new file `fix-extract-variable-uninitialized-priority.patch` fixes an uninitialized
    variable that made Extract Variable's answer depend on the stack. Unfixed upstream.
  - gnatcoll-bindings 27.0w-6: gnatcoll-python no longer ships an unused 11 MB copy of Python's `libpython3.14.a`,
    found by the library audit below.

  The test copies are in `clean-chroot-test/tests/check-*`. At commit time, `git add` the two new patches by name.
- **Library completeness audit done** (2026-12-09): `ada-2026/audit-ada-libs.py` over all 58 packages. Only the
  templates_parser and gnatcoll-python findings above are real. See the review file's status table.
- **Uncommitted, awaiting adoption** (both orphaned). The 2026-12-09 requests, filed with
  `ssh aur@aur.archlinux.org adopt <pkg>` and so without a reason, were rejected (staff now vet every adoption
  against malware). They must be refiled from each package's web page (Submit Request, Adoption) with a reason;
  the reasons are in `ada-2026/e3-adoption-request-reasons.md`.
  - python-e3-testsuite 27.3-3 (`ada-2026/python-e3-testsuite`) drops the `e3/py.typed` that python-e3-core owns.
  - python-e3-core 22.10.0-4 (`ada-2026/python-e3-core`) adds `python-packaging`, `python-requests-cache` and
    `python-resolvelib` to depends.

  Both are chroot-verified: with them, alire builds from its unmodified PKGBUILD with checks (313 pass, 8 skip).
  Before pushing, check that the AUR RPC shows charlie5 as Maintainer, and get the user's approval.
- `core/spark2014-broken` is the user's work in progress and stays uncommitted. Also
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
- **The test harness** (`/eden/os/arch/install/clean-chroot-test`) was rebuilt on 2026-12-09 and holds the whole
  stack in `[ada-local]`. Its scripts: `run.sh <pkg dirs> [-- makepkg args]` (env `COPY=`, `NOREPO=1`, `INSTALL=`),
  `verify.sh <pkgs>` (file list against the host, leak grep) and `flagcheck.sh <pkg>` (`.ali` flags and -O sequences,
  slim LTO, BIND_NOW). Delete it when asked (CLAUDE.md).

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
  - Keep upstream's `-O3`/`-Ofast`. Strip `-O2` wherever the flags come after upstream's own level. langkit 27.0w-5,
    gpr2 27.0w-3 and gnatcoll-bindings 27.0w-4 (gnatcoll-omp) didn't, and had dropped to -O2; the pass fixes them.
    Audit installed `.ali` files for an `A -O3`/`-Ofast` followed by `A -O2`.
  - Use `!lto` where static libraries are installed. adasat keeps its fat LTO objects instead.
  - ahven keeps LTO. It only ships a shared library, and its tests pass.
- **gnatcoll-db 07–12:** only gnatcoll-postgres compiles C, so the other five are unchanged.
- **RUNPATH:** won't fix (see section 5).
- **namcap "gcc-ada detected and not included"** (~30 packages): add `gcc-ada`, not glibc or libgcc, only when a
  package is bumped for another reason. Leave it out where namcap says it isn't needed (gpr2tools links GNAT
  statically); Ada static-library packages do need it, for their `.ali` files.
- **python-e3-testsuite:** the user adopts it and ships the py.typed fix.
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

- **RUNPATH:** namcap's "Insecure RUNPATH '/usr/lib64'" is harmless, since `/usr/lib64` is a symlink to `/usr/lib`.
  Don't pass gprbuild `-R` to silence it: the RUNPATHs also hold the `/usr/lib/<lib>.relocatable` directories, and
  some libraries are only found through them.
- **python-e3:** python-e3-testsuite 27.3-2 and python-e3-core 22.10.0-3 (both orphaned) both ship
  `site-packages/e3/py.typed`, so alire's checkdepends can't be installed. The testsuite fix is ready (section 2).
  python-e3-core also lacks four runtime dependencies that upstream requires (`python-packaging`,
  `python-resolvelib`, `python-requests-cache`, `python-setuptools`), so `import e3.testsuite` fails on a clean
  system. With both fixed, alire's full testsuite passes in the chroot (313 pass, 8 skip). See
  `ada-2026/python-e3-testsuite-conflict-note.md`.
- **For the user to pass on:**
  - `ada-2026/ALS-note-for-tfl5034.md`: ALS's `lsp_client_glib` is built in dev mode.
  - `ada-2026/gnatcoll-bindings-upstream-issue-draft.md`: the refcount bug, which is still in AdaCore's master.
  - `ada-2026/spawn-upstream-issue-draft.md`, `ada-2026/aws-upstream-issue-draft.md` and
    `ada-2026/lal-refactor-upstream-issue-draft.md`.
  - Optionally, `openssl-4.patch` for AdaCore's AWS.

## 6. How to build and test

Follow `CLAUDE.md` ("Verifying in a clean chroot"). Specifics from the last runs:

- **Harness `pacman.conf`:** start from `/usr/share/devtools/pacman.conf.d/extra.conf`, set
  `CacheDir = <test>/pkgcache/ /var/cache/pacman/pkg/`, and append
  `[ada-local]` / `SigLevel = Optional TrustAll` / `Server = file://<test>/repo/$repo/os/$arch`.
- **AUR dependencies:** build these in the chroot first and add them to the local repo.
  - `python-funcy`, for gnatstudio: `makechrootpkg ... -- --nocheck`.
  - `alire`, for inotify-ada: also with `--nocheck`, until both e3 packages are fixed (section 5).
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
  Package them as test PKGBUILDs instead. `makechrootpkg -l <name>` uses another working copy, so independent
  builds can run in parallel (run.sh's `COPY=`); don't `repo-add` from two runs at once.
- **AWS HTTPS test:** AWS 25 defaults to `Exchange_Certificate := True`, so its server demands a client
  certificate. A test server needs `AWS.Config.Set.Exchange_Certificate (Cfg, False)`, a combined key+cert PEM for
  `Server_Certificate`/`Server_Key`, and a client `Net.SSL.Config` with `Check_Certificate => False`
  (`clean-chroot-test/tests/runtime-smoke`).

## 7. Next steps

1. **python-e3:** once the adoptions are granted, push both e3 packages. Then ask whether alire and inotify-ada go
   back into all-ada, and whether alire (tfl5034's) needs a note.
2. **check() batch 2** (section 2), after the e3 packages are pushed, because a python-e3-testsuite checkdepend
   breaks `makepkg -s` until then. Re-verify, show the user, and push with approval. See
   `ada-2026/check-survey-2026-12-09.md` for the commands and pitfalls.
3. **The user passes on the drafts** in section 5.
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
- gprbuild rejects compiler switches (`-march`, `-pipe`, `-Wp,...`) on its command line outside `-cargs`. So
  `gnatmake -P` does too, and adacurses' configure, which runs `gnatmake $ADAFLAGS -P`, then silently falls back to a
  build without `.ali` files. Pass flags through a make variable on the gprbuild line instead.
- In check(), pass build()'s exact flags and scenario variables, or gprbuild recompiles the build-tree library and
  package() ships those objects. To prove it didn't, wrap build() and package() in a test copy and list library files
  newer than the end of build(). AUnit's plain `Test_Runner` exits 0 on failure; grep its summary.
- A docs or examples build that compiles against the library can rebuild or re-archive it under a different
  scenario. templates_parser's docs build dropped its XML unit from the static archive. Every `.ali` in a library directory
  should have its `.o` in the `.a` beside it. `ada-2026/audit-ada-libs.py` checks that for every package.
- Bash reads a running script from its file offset. Don't edit a script that is running; write a new file and
  `mv` it into place.
