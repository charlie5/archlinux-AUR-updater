# Handoff: 2026-12-08

Read `CLAUDE.md` first. It covers the layout, the ground rules (no AUR commit or push without explicit approval),
clean-chroot verification and the recurring packaging pitfalls. The auto-memory note `ada-aur-packages.md` has the
detailed history.

## 1. Goal

Keep charlie5's ~50 Ada AUR packages (`/eden/os/arch/install/ada-2026/`) building and correct on current Arch, and
work through the findings of the full PKGBUILD review in `ada-2026/PKGBUILD-review-2026-12-08.md`.

## 2. Current state

- **Everything is pushed.** Nothing is uncommitted except `core/spark2014-broken`, which is the user's work in
  progress and should be left alone. Pushed on 2026-12-08:
  - **Build-path leak fixes:** 7 packages. Diff in `ada-2026/PKGBUILD-leak-fixes-2026-12-08.diff`.
  - **Unwanted-file fixes, plus batches 2 and 3:** 14 repos. Diff in `ada-2026/PKGBUILD-improvements-2026-12-08.diff`.
  - **ada-web-server OpenSSL 4 port:** `1:25.2.0-5`, commit `2d743af`. The patch is
    `ada-2026/core/ada-web-server/openssl-4.patch`.
- **Verified on 2026-12-08 in clean chroots against current Arch (OpenSSL 4.1.1):**
  - the gnatstudio stack (01–28), polyorb, florist-blady, inotify-ada, kazakov_simple_components and
    sphinxcontrib-adadomain
  - ada-web-server, plus an HTTPS client/server test with both the shared and static libraries; also tested on
    OpenSSL 3
  - adaogg, ahven, ini_file_manager, parse_args, sdlada, vulkada and gnatsymbolize
  - gnatstudio-bin, spark2014-bin and gnatcoverage-bin, which were also smoke-tested: no unresolved libraries, the
    version commands work, and the GNAT Studio GUI starts under Xvfb
- **Not verified against current Arch:**
  - adacurses and aunit: only built earlier the same day, for the leak fixes
  - all-ada: a meta package
  - gnatstudio-appimage: broken, waiting on the user's decision
  - ada_language_server: belongs to tfl5034
- The test harness (`/eden/os/arch/install/clean-chroot-test`) was deleted at the user's request. Rebuild it from
  `CLAUDE.md` when needed.
- The user is about to run `pacman -Syu`. The host's package database dates from 2026-11-05, a month behind Arch.

## 3. Decisions made

- **ada-web-server stays at 25.2.0.** `v26.0.0` is only an AdaCore development tag; 25.2.0 is the latest GitHub
  release. The OpenSSL 4 patch:
  - maps the `TLSv1*_method` imports to the `__aws_TLS_*method` C wrappers
  - keeps the TLSv1, TLSv1_1 and TLSv1_2 modes on their own version with
    `SSL_CTX_ctrl(SSL_CTRL_SET_MIN/MAX_PROTO_VERSION)`, called in `Common_Certificate_Init`
  - replaces the `ERR_remove_state` call, which only ran for OpenSSL older than 1.1.1, with `null`

  Rejected: mapping the methods without limiting the version, because that silently changes what those modes do.
- **polyorb builds `--without-openssl`** and no longer depends on openssl. SSL had never really been enabled, because
  configure silently disabled it.
- **Deferred to each package's next version bump**, to avoid about 28 pushes that change nothing in the packages:
  versioned snapshot tarball names (`<name>-$pkgver-src.tar.gz::`), a version-free `_srcdir`, and cosmetic dead code.
- **No pkgrel bump for metadata-only changes** (ahven, kazakov and gnatstudio got none).
- **inotify-ada builds with Alire's `--release` profile**, which drops the validation profile's `-gnata` and `-gnatVa`.
- **Review corrections (not bugs):**
  - gnatcoll-bindings' `setup.py` files are AdaCore gprbuild wrappers, not setuptools.
  - gnatdoc's `/usr/src/debug` sources in the main package come from makepkg (`!strip` plus debug).

## 4. Dead ends

- **Enabling PolyORB's SSL.** Several fixes were made in `prepare()`:
  - the configure check (`SSLeay_version` → `OpenSSL_version`)
  - the C23 cast at `src/security/polyorb_asn1.c:97`
  - `BIO_s_file_internal`, `SSL_get_peer_certificate` and `CRYPTO_num_locks`

  The link then failed with `undefined reference to 'TLSv1_method'`, plus `TLSv1_client_method` and
  `TLSv1_server_method`, in `polyorb-ssl.adb:447–453`. OpenSSL 4 removed those functions, so this needs a real port
  in the charlie5/PolyORB fork, not a `sed`.
- **`pacman -S --asdeps openssl-3`.** Don't do this. `zfs-utils` (local build, 2.4.4) links `libcrypto.so.3` through
  `libzfs.so.7` but declares no dependencies. An orphan cleanup would remove `openssl-3`, and `/eden`, which is on
  ZFS, would then fail to mount.

## 5. Open problems

Nothing is failing. The minor items are:

- **gnatstudio-bin:** namcap reports
  `Dependency libxml2 detected and not included (... libpixbufloader-svg.so)`, so `libxml2` should be in depends.
  `python-pyelftools` could be an optdepend.
- **gnatcoverage-bin:** `python` could be an optdepend, for its example scripts.
- **gprbuild-built packages (ahven, ini_file_manager, ...):** namcap reports `Insecure RUNPATH`. This is old and low
  priority.
- **Upstream AWS:** master still uses the removed OpenSSL APIs. `openssl-4.patch` could be sent to AdaCore; that's
  the user's call.

## 6. How to build and test

Follow `CLAUDE.md` ("Verifying in a clean chroot"). Specifics from the last runs:

- **Harness `pacman.conf`:** start from `/usr/share/devtools/pacman.conf.d/extra.conf`, set
  `CacheDir = <test>/pkgcache/ /var/cache/pacman/pkg/`, and append
  `[ada-local]` / `SigLevel = Optional TrustAll` / `Server = file://<test>/repo/$repo/os/$arch`.
- **Stack build order:**
  1. AUR `python-funcy`, with `makechrootpkg ... -- --nocheck`
  2. `core/gnatstudio-stack/[0-1][0-9].[0-9]-*`
  3. `2[0-8].[0-9]-*` (the glob must exclude 29 and 30)
- **Seeding sources:** stack tarballs come from `/eden/os/arch/install/archlinux-gnatstudio-support/gnatstudio-sources-2026/`.
  inotify-ada's makedepend alire must be added to the repo prebuilt, from
  `~/.cache/yay/alire/alire-2.1.1-1-x86_64.pkg.tar.zst`.
- **Runtime tests:** make a throwaway PKGBUILD whose `build()` runs the checks, and install the package under test
  with `makechrootpkg -I`.
  - For HTTPS tests, give each run its own ports, because the previous run's ports stay in TIME_WAIT.
  - For GUI checks, use `xvfb-run -a /opt/gnatstudio/bin/gnatstudio -P x.gpr --load=python:exit.py`, where the script
    calls `GPS.exit(force=True)`.

## 7. Next steps

1. **After the user's upgrade and reboot, check the host:**
   - `findmnt /eden`
   - `dkms status`: zfs should be built for each kernel. linux-lts 6.18 is the safe one; mainline 7.x may be too new
     for ZFS 2.4.4.
   - `zfs version`
   - `pacman -Q openssl-3`, which should be installed explicitly.
2. **Get the user's decisions:**
   - gnatstudio-appimage: move to the cr-20240506 AppImage (550 MB, with no published checksum), or retire it. It has
     0 votes, and retiring it is recommended.
   - A policy for the `arch=` arrays across the packages.
   - The gnatcoll-db docs: de-duplicate or merge them.
   - all-ada.
   - gnatstudio-bin: it installs nothing into `/usr/bin` (only `/opt/gnatstudio/bin`), so it needs a launcher decision;
     also its aarch64 source.
3. **Optional:** add `libxml2` to gnatstudio-bin's depends, and verify in a chroot.
4. **Optional:** port PolyORB's SSL to OpenSSL 4 in the fork, then drop `--without-openssl`.
5. **Remaining Tier 3 items** in `PKGBUILD-review-2026-12-08.md`, and the ALS `lsp_client_glib` dev-mode note for the
   user to pass on to tfl5034.
6. **At each package's next version bump:** the deferred items from section 3.

## 8. Gotchas

- The host's sync database is stale until the upgrade, so `pacman -Si` shows old versions. The chroots see current
  Arch: OpenSSL 4.1.1 with `openssl-3` as a compatibility package.
- On the host, `makepkg -o` extracts into `/tmp/makepkg`. Set `BUILDDIR` to a scratch directory.
- AWS's `Cipher_Description` reports the cipher's protocol, for example "TLSv1.2" or "TLSv1.3". That works as a proxy
  for the negotiated version.
- `mkarchroot` needs `sudo`, while `makechrootpkg` is run as the user. `sudo -n` works non-interactively here.
- Posting AUR comments needs a logged-in web session, which the user's AUR helpers can't provide. What worked before:
  give the user a script to run in their own terminal, which asks for the password with getpass and posts only after
  confirmation. Never handle the AUR password in chat.
