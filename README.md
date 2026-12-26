# Mori WebKit

The web engine of the Mori desktop: a WebKit fork based on WPE WebKit 2.54.6. WebCore, JavaScriptCore and the multi-process model are upstream WebKit running on GLib's event loop, as in GTK and WPE; Mori's port adds the curl network backend, Skia rendering into DMA-BUF buffers and the C API that hands those frames to the embedding application. It is what a Mori web view is made of.

WebGL, WebRTC, encrypted media, accessibility and the inspector are not built
yet.

## Status

The port builds from source and it is what a Mori web view is made of, but Mori publishes
no release of it: no package, no APT repository, no signing key. The features named in the
introduction — WebGL, WebRTC, encrypted media, accessibility, the inspector — are not built
yet, and no Mori component workflow builds this repository: the multi-hour native build is
driven from [`mori-packaging`](https://github.com/Morii-OS/mori-packaging).

## Dependencies

### Debian/Ubuntu

```shell
sudo apt install cmake ninja-build gperf perl python3 ruby unifdef pkg-config libglib2.0-dev \
    libcurl4-openssl-dev libssl-dev libpsl-dev libicu-dev libxml2-dev libxslt1-dev libsqlite3-dev \
    libegl-dev libgles-dev libepoxy-dev libgbm-dev libdrm-dev libxkbcommon-dev \
    libfontconfig-dev libfreetype-dev libharfbuzz-dev liblcms2-dev zlib1g-dev \
    libjpeg-dev libpng-dev libwebp-dev libavif-dev libjxl-dev libwoff-dev \
    libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
    libseccomp-dev bubblewrap xdg-dbus-proxy
```

At run time the sandbox needs bubblewrap, xdg-dbus-proxy and unprivileged
user namespaces. Media needs GStreamer's base and good plugin sets; the bad
set, gst-libav and the GL plugin add codecs, VA-API decoding and video frames
that stay on the GPU.

## Build

```shell
cmake -S . -B build -G Ninja -DPORT=Cutefish -DCMAKE_BUILD_TYPE=Release
cmake --build build
sudo cmake --install build
```

A full build takes about 13 CPU hours; allow 2 GB of memory per job.

## Use

Applications link `libcutefish-webkit`, which holds both WebKit's and
JavaScriptCore's C APIs, through pkg-config:

```shell
pkg-config --cflags --libs cutefish-webkit
```

The port's own API is in `<WebKit/WKView.h>`, `<WebKit/WKViewClient.h>` and
`<WebKit/WKContextSandbox.h>`.
The web and network processes are installed in `libexec/cutefish-webkit/`.

The tree is upstream's `wpewebkit-2.54.6` sources with the port applied.

## License

WebKit's licences apply file by file, mostly BSD-2-Clause and LGPL-2.1; see
`Source/WebCore/LICENSE-APPLE`, `Source/WebCore/LICENSE-LGPL-2.1` and
`Source/JavaScriptCore/COPYING.LIB`. PDF.js, built into the library, is
Apache-2.0 (`Source/ThirdParty/pdfjs/LICENSE`). Port files derived from
WebKit code keep their original licence; files written from scratch are
BSD-3-Clause.

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/cutefish-webkit`](https://github.com/cutefishos/cutefish-webkit).

**What is whose.** Apple and the WebKit contributors hold `Source/` except where this port replaced or added a file, and each file's own header is the record. The `WK*` and `webkit_*` names are WebKit's API, not a brand: applications link against them by those names.

**Contributing.** Changes to this repository follow the organisation's rules in
[`CONTRIBUTING.md`](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md), and
[`SUPPORT.md`](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md) says where to ask.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** No component workflow builds this repository: WebKit is a multi-hour native
build, and it happens in
[`mori-packaging`](https://github.com/Morii-OS/mori-packaging), whose `webkit` job takes the
commit pinned in that repository's `versions` file, runs
`packaging/debian/build.sh --install --snapshot --build "$BUILD" cutefish-webkit` inside a
Debian 13 container for amd64 and arm64, and caches the result by source commit.

**One gap, stated rather than fixed here.** The terms are written in this file and in the
four licence files above, but there is no `LICENSE` file at the root of the repository, so
GitHub reports no licence for it and a reader who does not scroll cannot find the answer.
Writing one is a statement about Apple's copyright as much as Mori's, so it is an owner
decision; the packaging `debian/cutefish-webkit/debian/copyright` file in
[`mori-packaging`](https://github.com/Morii-OS/mori-packaging) records the same split for
the built packages in the meantime.
