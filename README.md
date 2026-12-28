# ivx-sdk

The compiler, C library, Qt and libraries of an IVX car's system, to build a **plugin** on an ordinary x86-64 Linux machine. No full image and no Yocto are needed.

This repository holds this page only. The SDK itself is in its [releases](https://github.com/ivx-dev/ivx-sdk/releases).

## What is in a release

| File | What |
|---|---|
| `…-ivx-sdk-corei7-64-qemux86-64-….sh` | the SDK for the emulator (`emu`) |
| `…-ivx-sdk-aarch64-raspberrypi4-64-….sh` | the SDK for the Raspberry Pi 4 board (`pi4`) |
| `PACKAGES-emu.txt`, `PACKAGES-pi4.txt` | every package in it: name, version, licence |
| `SOURCES-emu.txt`, `SOURCES-pi4.txt` | where the source of each GPL, LGPL and MPL package is |
| `SHA256SUMS` | the sums of all files |

A file that `SOURCES` names as attached is there too, when its own address no longer gives it.

In the SDK: the cross compiler (GCC 15), Qt 6.12, Theia's node library, nanopb, gRPC and protobuf, curl, SQLite, PipeWire and what else a plugin may link, CMake and Ninja, and `rpmbuild` and `mender-artifact` to pack a plugin. Not in it: any program of the car itself, any key, any signing tool. A package built with it is unsigned; a car takes only signed ones.

## Using it

    TAG=...        # the release
    curl -fLO https://github.com/ivx-dev/ivx-sdk/releases/download/$TAG/FILE.sh
    curl -fLO https://github.com/ivx-dev/ivx-sdk/releases/download/$TAG/SHA256SUMS
    sha256sum --check --ignore-missing SHA256SUMS
    env -i HOME="$HOME" PATH=/usr/bin:/bin LANG=C.UTF-8 sh ./FILE.sh -y -d ~/ivx-sdk/$TAG/emu

About 4 GB are unpacked for each board. Start from a clean environment (`LD_LIBRARY_PATH` unset) each time, then read `environment-setup-…` in that folder. How a plugin is built, checked and packed: [the SDK guide](https://github.com/ivx-dev/ivx-skills/blob/main/skills/ivx/sdk/GUIDE.md).

## In a plugin's CI

Pin the release's tag **and** the installer's SHA-256 in the plugin's repository, and compare the sum before you run the installer. A tag alone can be moved; a sum can't.

## Which SDK belongs to which car

A release is named after the lock it was built from: `lock-` and the first twelve digits of the SHA-256 of `manifests/sources.lock.json` in [ivx](https://github.com/ivx-dev/ivx). Its notes name the full digest and the commit of `ivx`. That file pins every source of the SDK, so the same SDK can be built again:

    scripts/build-image emu --build --recipe ivx-sdk

## Licences and sources

This page is under the Apache License 2.0 (`LICENSE`). The programs and libraries in the SDK keep their own licences; `PACKAGES` lists them.

Many are under the GPL, LGPL or MPL. For each of these, `SOURCES` in the same release names the address and sum of the original source, and the public repository, commit and path of its build instructions and of every patch. They are free to download.

**Our offer:** for at least three years after a release, we give anyone the complete corresponding source of its GPL, LGPL and MPL components, at no more than the cost of giving it. Open an [issue](https://github.com/ivx-dev/ivx-sdk/issues) with the release's tag and the package's name. We keep a copy of every source for that time; when an address stops working, our copy is added to the release.
