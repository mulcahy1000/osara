# OSARA fork backlog

Parked. Ranked, highest first. Sizes are agent hours.

1. The fork's `master` has diverged from the working `master`: it holds an older upstream plus the native Mac installer, and the `ci/` scripts exist only in a local clone, so a disk loss loses them. Keep the fork's tip on a named ref, then set it to upstream plus `ci/`. 1 h, Mac. Ready.
2. Upstream pull request 1295 (native Mac installer) is open, conflicts with upstream and its last build failed. Upstream ships its own JavaScript installer. Recommended: close it. 0.5 h. Ready.
3. No nightly runs this project (not in the conductor's `projects.txt`), so upstream merges can break the Mac build unnoticed. Merge upstream and add the Mac lane. 1 h, Mac. Ready.
4. The Windows build is untested: no `win/project.ps1`, and the build VM has no SCons or NSIS. 3 h, Windows VM. Ready.
5. Only if 1295 is revived: apply the 18 review findings in the untracked `doc/installer/mac/REVIEW_FIXES_PLAN.md` (a failed install can leave a half-installed plug-in) and rebase. 10 h, Mac and VM.
6. The working clone holds untracked installer build output and a one-line local edit in the `include/WDL` submodule that no installer code uses. 0.2 h. Ready.

## Branches and stashes

- `MacInstaller` (fork): the head of pull request 1295.
- `keymap` (fork): a C++ key map merge dialog. Superseded by upstream's "Merge OSARA key map" action.
- `SignMacInstaller` (fork): merged upstream as pull request 1300.
- `MacTTS` (fork): a 2019 experiment. Stale.
- Nine local stashes of installer, key map and translation experiments. Stale.
