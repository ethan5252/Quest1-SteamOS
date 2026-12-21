# Prebuilt binaries

Built from commit cd503c163717a55db9611fd0ecd58cf9c16f7a9e of the main branch by `tools/build-native.sh` (native-arm64.tar.zst) and
`tools/build-boot.sh` (boot-native-holo.img, installer.img). The installer downloads them and checks them against
`manifest.json`. This branch is replaced by each new build (`tools/publish-prebuilt.sh`).
