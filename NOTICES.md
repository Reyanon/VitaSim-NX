# Third-party notices

VitaSim NX is closed source, apart from the parts below. The licences' full texts are in [`LICENSES/`](LICENSES/).

## Linked libraries

VitaSim NX statically links the following, all from the devkitPro toolchain and its Switch packages:

| Component | Version (devkitPro package) | Licence |
|---|---|---|
| [libnx](https://github.com/switchbrew/libnx) by the libnx authors | libnx 4.12.0 | ISC, [`LICENSES/ISC-libnx.txt`](LICENSES/ISC-libnx.txt) |
| [SDL2](https://github.com/devkitPro/SDL) (Switch port of [SDL](https://www.libsdl.org/)) by Sam Lantinga and contributors | switch-sdl2 2.28.5 | zlib, [`LICENSES/zlib-SDL2.txt`](LICENSES/zlib-SDL2.txt) |
| [Mesa](https://github.com/devkitPro/mesa) (Switch port of [Mesa 3D](https://mesa3d.org/): EGL, OpenGL ES, GLSL compiler, nouveau driver) | switch-mesa 20.1.0 | MIT, [`LICENSES/MIT-Mesa.txt`](LICENSES/MIT-Mesa.txt) |
| [libdrm_nouveau](https://github.com/devkitPro/libdrm_nouveau) (Switch port of libdrm's nouveau library) | switch-libdrm_nouveau 1.0.1 | MIT, [`LICENSES/MIT-libdrm_nouveau.txt`](LICENSES/MIT-libdrm_nouveau.txt) |
| [zlib](https://zlib.net/) by Jean-loup Gailly and Mark Adler (unpacks a downloaded update) | switch-zlib | zlib, [`LICENSES/zlib.txt`](LICENSES/zlib.txt) |
| [newlib](https://sourceware.org/newlib/) C library (with devkitPro's libsysbase) | devkita64-newlib 4.6.0 | BSD-style licences, listed in newlib's [COPYING.NEWLIB](https://sourceware.org/git/?p=newlib-cygwin.git;a=blob;f=COPYING.NEWLIB) |
| GCC runtime (libgcc, libstdc++, used by Mesa) | devkita64-gcc 16.1.0 | GNU GPL 3.0 with the GCC Runtime Library Exception (no conditions on the program); [`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt) |

None of these is under GNU LGPL or GPL terms that would require a relink kit, so the releases carry none.

The update check and download use the Switch's own TLS service and certificate store; no TLS library or certificate
list is shipped.

## In the engine

### minimp3: CC0 1.0

[minimp3](https://github.com/lieff/minimp3) by lieff, public domain (CC0 1.0). Licence:
[`LICENSES/minimp3-CC0.txt`](LICENSES/minimp3-CC0.txt).

### stb_truetype: public domain

[stb](https://github.com/nothings/stb) by Sean Barrett, used under its public-domain alternative (The Unlicense).

### JUnzip: public domain

[JUnzip](https://github.com/jokkebk/JUnzip) by Joonas Pihlajamaa, released into the public domain (unpacks a
downloaded update).

### Niotso: ISC

The decoders for the game's object drawing groups (DGRP) and sprites (SPR2) follow the
[Niotso](https://github.com/daddesio/Niotso) FileHandler implementation (dgrp.c, the SPR2 reference) by Fatbag,
Niotso Project. Licence: [`LICENSES/ISC-Niotso.txt`](LICENSES/ISC-Niotso.txt).

## Fonts

### Comic Neue: SIL Open Font License 1.1

[Comic Neue](https://github.com/crozynski/comicneue) by Craig Rozynski and Hrant Papazian, shipped unmodified in
`switch/vitasimnx/fonts/`. Licence: [`LICENSES/OFL-1.1-ComicNeue.txt`](LICENSES/OFL-1.1-ComicNeue.txt).

## The Sims

The Sims, its files and artwork are the property of Electronic Arts Inc. VitaSim NX contains none of them and is not
affiliated with or endorsed by Electronic Arts, Maxis or Nintendo.
