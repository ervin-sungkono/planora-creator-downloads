# planora-creator-downloads

Download packs for the Planora Creator Windows app. The app fetches them on first launch and checks each one against a pinned SHA-256. There is nothing to install from here by hand.

The files are in the [`parts` release](https://github.com/ervin-sungkono/planora-creator-downloads/releases/tag/parts). Published packs are kept, because older versions of the app still need them.

## Licences and source

Each pack holds unmodified third-party software under its own licence.

- **`ffmpeg-*`**: FFmpeg 9.1, the "full" Windows build by Gyan Doshi, licensed under [GPL-3.0](licenses/GPL-3.0.txt). It runs as a separate program. Source: [ffmpeg-9.1.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz). Build and library details: [GyanD/codexffmpeg 9.1](https://github.com/GyanD/codexffmpeg/releases/tag/9.1).
- **`python-*`**: CPython 3.12 from [python-build-standalone](https://github.com/astral-sh/python-build-standalone) with speech packages from PyPI. Each package's licence is in its `*.dist-info` folder inside the pack. It includes [espeak-ng](https://github.com/espeak-ng/espeak-ng) (GPL-3.0) through [espeakng-loader](https://pypi.org/project/espeakng-loader/0.2.4/), and [num2words](https://github.com/savoirfairelinux/num2words) (LGPL).
