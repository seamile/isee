<p align="center">
  <img src="assets/logo.png" width="200" alt="iSee logo">
</p>

<p align="center">
  <a href="https://github.com/seamile/isee/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/seamile/isee/check.yml?branch=main&label=CI" alt="CI"></a>
  <a href="https://crates.io/crates/isee"><img src="https://img.shields.io/crates/v/isee" alt="Crates.io"></a>
  <a href="https://crates.io/crates/isee"><img src="https://img.shields.io/crates/d/isee" alt="Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/crates/l/isee" alt="License"></a>
</p>

An image viewer for the terminal, simple and fast.

**iSee** supports the [**Kitty Graphics Protocol**](https://sw.kovidgoyal.net/kitty/graphics-protocol/), [**iTerm Inline Images Protocol**](https://iterm2.com/documentation-images.html), [**Sixel Protocol**](https://en.wikipedia.org/wiki/Sixel), and **ANSI Half-Block** rendering.

It detects the running terminal's image protocol at runtime and renders the image with the best option the terminal supports — one of the three bitmap protocols below, or plain-text **Half Blocks** when no bitmap protocol is available. `-p PROTOCOL` forces a specific protocol when detection cannot identify the terminal (see Options).

## Installation

### Download a prebuilt binary

Download the archive for your platform from the [releases page](https://github.com/seamile/isee/releases), extract it, and move `isee` into a directory on your `$PATH`. For example, on Linux x86_64:

```sh
tar xzf isee-linux-x86_64.tgz
sudo install -m 755 isee /usr/local/bin/
```

On Windows, extract `isee-windows-x86_64.zip` and move `isee.exe` into a directory on your `%PATH%`. Prebuilt binaries need neither Rust nor `nasm`.

### Build from source

Install with Cargo:

```sh
cargo install isee
```

Building from source requires Rust 1.98 or newer. On x86_64, it also requires `nasm` to assemble the AV1 decoder's kernels for AVIF support. Install it with `apt install nasm` on Debian or Ubuntu, or `brew install nasm` on macOS.

On Intel macOS, use NASM 3.02 or newer. This checkout's Cargo configuration adds the macOS platform metadata to the AV1 decoder's assembly objects, avoiding the linker's `no platform load command found` warning. Older NASM versions still build but cannot add that metadata. When installing outside this checkout, use `NASMENV='!--pragma!macho build_version macos,10,12' cargo install isee`. If upgrading an existing build, run `cargo clean -p rav1d` once so its cached assembly objects are rebuilt.

## Usage

```
isee [OPTIONS] [IMGPATH ...]
```

If `IMGPATH` is omitted, image data is read from `stdin`.

In all modes, directories, special files, and content not recognized as a supported image are reported on stderr and skipped without titles or image output. Skipped inputs do not count as failures, even if none of the inputs are images. Missing or unreadable paths and recognized images that fail to decode remain errors.

### Examples

```sh
# Preview an image file
isee /foo/bar/image.jpg

# Preview with width 800px
isee -w 800 /foo/bar/image.jpg

# Crop before preview scaling
isee -c 100,50,500,250 -w 800 /foo/bar/image.jpg

# Tile three images per row
isee -t 3 *.jpg

# Force a protocol when detection cannot identify the terminal
isee -p sixel /foo/bar/image.jpg
isee -p k /foo/bar/image.jpg

# Preview with the sharpest scaling
isee -q H /foo/bar/image.jpg

# Show image information
isee -i /foo/bar/image.jpg

# Animate a GIF or animated WebP (first frame only where the terminal can't)
isee -a /foo/bar/animation.gif
isee -a /foo/bar/animation.webp

# Read image data from a pipe
cat /foo/bar/image.jpg | isee
```

### Options

- `-w WIDTH`: Preview at the given pixel width (e.g. `-w 800` for 800px); `-w 0` uses the image's native width
- `-c X1,Y1,X2,Y2`: Show the rectangle between two pixel coordinates, then apply preview scaling; `-c` accepts either order of corner points. Combined with `-t`, the crop applies before tiling
- `-t COUNT`: Tile images in COUNT columns (also accepts `-t3`); COUNT must be positive. Ignores `-w` and `-a` with a warning
- `-q QUALITY`: Preview scaling quality: `L` (nearest, fastest), `M` (triangle, default), `H` (lanczos, sharpest)
- `-p PROTOCOL`: Force the preview protocol: `auto` (default), `kitty`, `iip`, `sixel`, or `halfblock` — for terminals whose environment does not identify them (e.g. over ssh)
- `-i`: Show image information (size, dimensions, DPI, colorspace, alpha)
- `-a`: Animate GIFs and animated WebPs where the terminal supports it (kitty; iTerm2/mintty for GIFs), else fall back to the first frame
- `-v`: Print the version
- `-h, --help`: Print help

Without `-w`, the terminal window width is the only width cap. A preview is never wider than the terminal window; with `-w` it may be TALLER than the window — graphics scroll with the text. Only the protocol's hard ceiling (the tmux kitty placeholder grid) and a 12000 px/side resource guard apply to height.

With `-c`, coordinates use the decoded image before any preview scaling. The origin is the top-left; x increases to the right and y increases downward. The two points select a left-closed, right-open rectangle, so `0,0,width,height` selects the full image. Each coordinate must be within its axis, and the rectangle must have non-zero width and height. SVG coordinates refer to the rasterized canvas, so they follow the SVG's displayed size rather than its internal `viewBox` units. Animated images are cropped from their first frame. `-c` applies before `-w`, and in tile mode it applies before each image is fitted to its tile.

With `-t`, the terminal's usable content width (or tmux pane width) is split into square image areas. One terminal-character column is reserved between neighboring areas, so the exact pixel size depends on the terminal cell width; any remainder stays on the right. Areas align to whole terminal columns. Images scale up or down to fit, preserving aspect ratio, and align to the top-left corner without cropping. Each row is shortened to the bottom edge of its tallest image. Each area has its original input path on a separate text line above it; long paths are shortened with `…`. Titles are shown even for a single image (`-` for stdin). Animated images show their first frame. Rows scroll vertically, and an incomplete last row keeps its empty slots. Non-image inputs do not occupy slots. Read or decode failures still keep their slots while later images continue; failures are reported on stderr and produce a nonzero exit status. Excessive column counts are limited to the terminal's capacity with a warning; protocol and preview memory limits still apply. `-i` takes precedence and continues to show image information.

## Compatibility

<details>
<summary>Protocols</summary>

- **Kitty Graphics Protocol (KGP)** — direct bitmap placement at the declared pixel size; the fastest option, preferred wherever the terminal supports it.
- **iTerm Inline Images Protocol (IIP)** — the image, base64-encoded in a single OSC 1337 frame, rides the text stream.
- **Sixel** — 256-color DCS bitmaps.
- **ANSI Half-Block** — color-reduced character pairs; the fallback for terminals with no bitmap protocol at all (e.g. Hyper).

</details>

<details>
<summary>Terminals</summary>

Detection reads the environment's brand table; terminals it does not know are probed for their XTVERSION self-report, so even terminals whose env vars do not survive ssh are identified. Recognized terminals map to a protocol as follows.

- **KGP**: kitty, Ghostty, WezTerm, iTerm2, Warp
- **IIP**: mintty, Tabby, Bobcat, VS Code (VS Code needs `terminal.integrated.enableImages: true` — off by default)
- **Sixel**: Foot, Konsole, Windows Terminal, BlackBox
- **Half-Block**: Hyper — it supports no bitmap protocol at all

</details>

<details>
<summary>Platforms</summary>

**iSee** supports **Linux** and **macOS**, with **experimental support for Windows**. The author primarily develops on Linux and macOS, so testing on Windows is limited.

</details>

<details>
<summary>Formats</summary>

**Supported formats:** PNG, JPEG, GIF, WebP, BMP, SVG, HEIC/HEIF (macOS 10.13+), AVIF (no animation), TIFF, ICO, PNM (PBM/PGM/PPM), QOI, Farbfeld, Radiance HDR, and OpenEXR.

Raster formats are decoded with the Rust `image` crate. SVG, including gzipped `.svgz`, is rasterized with `resvg`; AVIF is decoded with `avif-decode`/`rav1d`; HEIC/HEIF on macOS is decoded by the system ImageIO framework.

AVIF decoding is the pure-Rust `avif-decode`/`rav1d` (BSD-2-Clause, a Rust port of dav1d) with `avif-parse` (MPL-2.0) for the container. Shipping a binary that contains an AV1 decoder also requires carrying the [AOMedia Patent License 1.0](https://aomedia.org/license/patent-license/).

Not supported: JPEG2000 needs an external rasterizer outside the `image` crate; TGA is not content-detectable by `image`. Animated AVIF (`avis` image sequences) and `grid` collages are rejected with an explicit error (the only crate decoding animated AVIF is AGPL-licensed). AVIF HDR, embedded ICC profiles and the container's `irot`/`imir` orientation are ignored. On Linux, HEIC/HEIF files are reported as unsupported.

</details>

## How it works

<details>
<summary>Protocol detection</summary>

On a tty, detection first consults the environment brand table (`TERM`, `TERM_PROGRAM`, `KITTY_WINDOW_ID`, `GHOSTTY_RESOURCES_DIR`, `WEZTERM_EXECUTABLE`, ...); a brand hit already carries the protocol verdict from the measured support matrix and skips the probe entirely. Only a forced `-p kitty` (which still needs the tempfile-transport confirmation) or a terminal the brand table does not know runs the probe batch: XTVERSION (brand self-report), DA1 (attribute 4 = sixel), and the KGP query, all sharing one deadline, wrapped between cursor save/restore and ending with an erase-line that scrubs any leaked payload echo — so unknown terminals (whose env vars do not survive ssh) are still identified. Inside `tmux` the batch rides the DCS passthrough wrapper so the *outer* terminal is probed, mirroring yazi. Selection priority: `-p` > `ISEE_PROTOCOL` > brand table (env, or XTVERSION when the probe ran) > probed KGP / kitty env hint > probed Sixel (DA1) > Half Blocks.

</details>

<details>
<summary>Scaling & HiDPI</summary>

Bounds are derived from the physical grid cell (via `CSI 16 t` and the `TIOCGWINSZ` pixel size), accounting for Retina/HiDPI device pixels. Without `-w`, the image is shown at its native pixel size and shrunk to fit the terminal window; with `-w` it is scaled to that width and may end up taller than the window (the terminal scrolls vertically).

</details>

<details>
<summary>Bitmap display scale (IIP/Sixel on Retina)</summary>

Bitmap bounds are in device pixels (the physical grid cell), so these protocols address the full window on HiDPI displays. By default isee declares the image's native pixel size and lets the terminal auto-fit anything oversized — what `imgcat` does. How one declared px renders is brand-dependent (measured on a 2x Retina display): Warp draws one px per logical point, iTerm2 and Ghostty one per *device* pixel, so the same file shows 2x wider on Warp. `ISEE_DPI_SCALE=2` opts into point sizing: the bitmap is halved before encoding, so a Retina screenshot (400x300 px = 200x150 pt) shows at QuickLook size on Warp — iTerm2 halves it again (there `-w` at twice the width gives QuickLook size); `ISEE_DPI_SCALE=1` forces the default. KGP and Half Blocks render in device/cell pixels and ignore `ISEE_DPI_SCALE`.

</details>

<details>
<summary>KGP rendering</summary>

Outside `tmux` the image is placed directly (`a=T`): kitty draws the bitmap at its declared device-pixel size and graphics scroll with the text, so an oversized height simply scrolls (only an oversized width is truncated at the right edge). The payload travels as a temp-file reference (`t=t`) when the terminal supports it, else as chunked APC frames, zlib-compressed by default. Inside `tmux`, a grid of Unicode placeholder cells is drawn instead (tmux's cursor model cannot track the outer terminal's placement moves): only the APC transfer frames are wrapped in passthrough; the placeholder cells go through the tmux grid so they land in the right pane and survive redraws.

</details>

<details>
<summary>IIP rendering</summary>

The resized image is base64-encoded into one OSC 1337 inline-file frame — PNG for alpha images, JPEG q85 otherwise. Frames carry no `doNotMoveCursor` (unlike yazi's TUI driver), so the terminal advances the cursor below the image exactly as it does for `imgcat`, and one newline parks the prompt. Inside `tmux` the frame is wrapped in DCS passthrough.

</details>

<details>
<summary>Sixel rendering</summary>

Sixel terminals (Foot, Konsole, Windows Terminal, BlackBox) get a Wu-quantized (256-color) sixel bitmap sized with the same point-space scale. Inside `tmux`, nested DCS escaping is unreliable, so Sixel degrades to Half Blocks there — unless forced with `-p sixel`, which rides the DCS passthrough wrapper instead.

</details>

<details>
<summary>Animation (`-a`)</summary>

Animated GIFs and animated WebPs play on kitty via the native graphics animation protocol (composited full-canvas frames transferred as `a=f` chunks); GIF/WebP frames are decoded by the pure-Rust `image`/`image-webp` crates. iTerm2/mintty animate GIFs via OSC 1337 passing the raw file through unmodified for the terminal to play — no OSC 1337 terminal renders an animated WebP, so those show the first frame there. Everywhere else (Warp, VS Code, Ghostty ≤1.3.1, ...) the first frame is shown as a static image, matching `imgcat` behavior. Animation decoding is budgeted (192 MiB of target RGBA, 4096 frames) and truncates rather than failing.

</details>

<details>
<summary>Half Blocks fallback</summary>

Terminals without graphics support get a downscaled, color-reduced character-pair rendering. `ISEE_PROTOCOL=half|kitty|iip|sixel` overrides detection (`half` is the universal escape hatch); `-p` accepts the same values (see Options).

</details>

<details>
<summary>SSH transport</summary>

When `SSH_CONNECTION`, `SSH_CLIENT`, or `SSH_TTY` is present, Kitty graphics default to streaming: the local terminal cannot read temporary files on the remote host. `ISEE_KGP_TRANSFER=stream` also selects streaming explicitly; `ISEE_KGP_TRANSFER=tempfile` (or `file`) overrides the SSH default and requires a shared filesystem.

</details>

## Acknowledgements

Thank you to [yazi](https://github.com/sxyazi/yazi), the original inspiration for **iSee**. I first set out to turn yazi's image preview module into a standalone program, and it was the most important reference for **iSee** in its early days.

The [icat](https://github.com/kovidgoyal/kitty/tree/master/kittens/icat) and [imgcat](https://iterm2.com/utilities/imgcat) implementations were valuable references for the KGP and IIP protocols. When I ran into protocol questions, their code helped me find answers.
