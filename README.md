# Alpine Web

Real Alpine Linux x86_64 running in the browser with the v86_64 WebAssembly emulator.

**Live site:** https://uplolade.github.io/alp-web/

## What this project does

- Runs a real 64-bit Alpine Linux guest (not a terminal simulation).
- Uses the upstream v86_64 PC emulator and its Alpine Linux 3.19 x86_64 image profile.
- Hosts the static web application on GitHub Pages.
- Requires no Raspberry Pi, personal server, or local installation.

## Deployment

The GitHub Actions workflow checks out the upstream v86_64 source, builds its WebAssembly emulator, assembles the Pages site (including the verified Alpine ISO bundle), and deploys it.

In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow then deploys automatically after pushes to `main`.

## Important limitations

The guest is a virtual PC running inside the browser. It is real x86_64 Linux, but it is not a physical computer. The upstream emulator currently documents a maximum of 4 GiB guest RAM, one CPU, no AVX, and no 3D GPU acceleration.

Browser-local machine profiles/settings are not the same as a cloud backup of the complete running machine. Encrypted cross-device cloud snapshots using one recovery key are a separate feature and are **not enabled yet**. Do not assume that closing the browser preserves the current live session.

## Upstream and licensing

The emulator is built from [portlandhodl/v86_64](https://github.com/portlandhodl/v86_64). Its source and third-party license notices are retained in the upstream checkout used by the build. See its [BSD-2-Clause license](https://github.com/portlandhodl/v86_64/blob/master/LICENSE).

Alpine Linux is distributed by the [Alpine Linux project](https://alpinelinux.org/).
