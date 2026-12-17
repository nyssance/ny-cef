# SDK releases

Publish one GitHub Release tagged `v<version>` per CEF version. Every release ships all four SDK archives together:

- `ny-cef-<version>-macos-arm64.tar.bz2`
- `ny-cef-<version>-windows-x64.tar.bz2`
- `ny-cef-<version>-h264-aac-macos-arm64.tar.bz2`
- `ny-cef-<version>-h264-aac-windows-x64.tar.bz2`

Use the same directory naming, compression, checksum scheme and validation criteria on both platforms. Verify each archive and publish SHA256SUMS covering all four. Keep variant selection with the consuming application. Preserve the standard downloader index when adding media archives. Do not split a codec variant or platform into its own release or mark an incomplete set as a finished release.

# Source updates

Fetch only the revision being built. Never download repository history for Chromium or any of its dependencies.

- Chromium: `git fetch --depth 1 origin refs/tags/<version>:refs/tags/<version>`.
- Dependencies: `gclient sync --nohooks --no-history`. Do not pass `--with_branch_heads` or `--with_tags`, and do not run a plain `git fetch` in a dependency checkout.
- With `automate-git.py`, always pass `--no-chromium-history`.

`--no-history` is not enough for a dependency that is already a shallow checkout: gclient still runs an unbounded `git fetch origin` in it. If the sync stalls on one repository, stop it, read the wanted revision from `DEPS`, run `git fetch --depth 1 origin <revision>` in that repository, and start the sync again.

Hooks download Python packages and toolchains and can fail on a network timeout; rerun `gclient runhooks`, which resumes from its cache. An official build also needs the profile for the new branch: `python3 tools/update_pgo_profiles.py --target=mac-arm update --gs-url-base=chromium-optimization-profiles/pgo_profiles`. V8 has its own builtin profiles, which are not refreshed by the sync either; stale ones stop the build at `mksnapshot` with "Rejected profile data". Refresh them with `python3 v8/tools/builtins-pgo/download_profiles.py download --depot-tools third_party/depot_tools --check-v8-revision`.

A sync without `--no-history` pulls gigabytes of history for V8, Skia and other large dependencies and takes several times longer for no benefit. Before starting a sync, read the command back and confirm it carries the no-history option. If a sync is still fetching a few large repositories after the time the previous update took, stop it and check the command instead of waiting.

Update the existing source tree in place. Do not create a second Chromium checkout or copy the tree for a version change unless the user asks for one.

# Build parallelism

The build machine is shared with the user's other work. A build must never take all of its memory.

- A Chromium compile job can use 1–2 GB, and link steps use more. Size `-local_jobs` from memory, not from the core count: at most one job per 3 GB of installed memory, and never more than two thirds of the logical cores. On the 24 GB, 12-core Mac that is `-local_jobs=8`.
- Check free memory before starting (`memory_pressure`). If the machine is already under pressure, do not start; tell the user.
- Always run the build under `nice`.
- Do not raise the job count to finish sooner. Raise it only when the user asks.
- If a build is stopped for low memory, do not restart it on your own. Report where it stopped and restart with fewer jobs when the user says so.

# The macOS SDK is pinned to a copy

Every Chromium compile step depends on the macOS SDK: its path is a compiler argument and its headers are inputs. When Xcode updates itself, the SDK directory is renamed and its headers change, so the next build recompiles everything, even for a one-file change. That is what a full rebuild looks like on an incremental build; nothing was cleaned.

- The build uses a copy of the SDK inside the output directory, not the one inside Xcode: `out/Official_GN_arm64/sdk/local/MacOSX<version>.sdk`, linked from `out/Official_GN_arm64/xcode_links/MacOSX<version>.sdk`, and named in `args.gn` as `mac_sdk_path="//out/Official_GN_arm64/xcode_links/MacOSX<version>.sdk"`. The link under `xcode_links` is the place V8's generator step also copies into its temporary build directory; another location fails there.
- The copy is also needed because the SDK inside an App Store Xcode belongs to root: Siso fails with "failed to update mtime ... operation not permitted" on the SDK files it tracks.
- An Xcode update does not touch the copy, so it no longer causes a rebuild. Do not refresh the copy as a side effect of other work.
- Move to a new SDK on purpose, together with a milestone change, which is a full rebuild anyway: copy `Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk` to the new versioned name, update the link and `mac_sdk_path`, and run `gn gen`.
- Before saying how long a build will take, check what changed besides the sources: the Xcode version (`xcodebuild -version`), the SDK the output directory points at, and `args.gn`. Read the step count Siso prints at the start; a small source change with tens of thousands of steps means an input of everything changed.

# Which Chromium versions to follow

Chrome ships a new milestone every two weeks (since Chrome 153, September 2026). Do not follow every milestone. Follow the Extended Stable milestones only.

- Extended Stable moves to a new milestone every eight weeks, on every fourth milestone: 152, 156, 160, and by the same pattern 164, 168. Confirm the next one against Google's Extended Stable page or the Chromium release schedule before starting; the pattern alone is not a source.
- While a milestone is Extended Stable, upstream keeps backporting important security fixes to its branch. Pick those up as incremental updates on the same branch.
- A regular milestone stops receiving fixes as soon as the next one ships. Do not ship a release based on one, and do not leave users on one after the next Extended Stable milestone is stable.
- A milestone change is a full rebuild on every platform; a second variant on the same milestone and an update within a milestone are incremental. Plan about six full rebuilds a year.
- Before upstream CEF marks the milestone's branch stable, a release may be published only as a GitHub pre-release, for testing. It still ships all four archives together.
- Move applications that users run to a new milestone only after upstream CEF marks its branch stable. Then update to the stable revision of the branch and publish that as the next release of the same milestone, not as a pre-release.
