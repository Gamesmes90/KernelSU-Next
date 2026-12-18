# KernelSU Next
Fork of KernelSU Next maintaining [legacy-susfs](https://github.com/Gamesmes90/KernelSU-Next/tree/legacy-susfs) branch used in [this kernel](https://github.com/Gamesmes90/android_kernel_oneplus_sm8350)

This branch:
- has a workflow to [sync with upstream](./.github/workflows/auto-sync-fork.yml)
- hosts [setup.sh](./kernel/setup.sh)

### Usage

To add this fork to a kernel tree:
```
curl -LSs "https://raw.githubusercontent.com/Gamesmes90/KernelSU-Next/refs/heads/sync/kernel/setup.sh" | bash -
```

To add a specific branch:
```
curl -LSs "https://raw.githubusercontent.com/Gamesmes90/KernelSU-Next/refs/heads/sync/kernel/setup.sh" | bash -s [BRANCH]
```