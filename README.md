# Dsktool 1.0.5

Build automation for John Elliott's Diskette Tools (Dsktool) 1.0.5.

Upstream: https://www.seasip.info/Unix/LibDsk/
Source archive: https://www.seasip.info/Unix/LibDsk/dsktool-1.0.5.tar.gz

Dsktool is a wxWidgets GUI front-end to LibDsk. The upstream project specifies wxWidgets as a build requirement.

## Build

GitHub Actions is **manual only**: open **Actions → Build Dsktool → Run workflow**.

The workflow targets Windows x64, macOS Intel (x86_64), and macOS Apple Silicon (arm64). Each successful platform build is uploaded as a separate workflow artifact. No Releases are created automatically.

This repository contains build automation, not a modified copy of the upstream source.
