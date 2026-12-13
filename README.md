![Klyp](data/pics/klyp-banner.png)

# Klyp

Klyp is a powerful, free and open-source video editor. It gives you professional-grade video editing tools in a clean, modern interface. Klyp is built on MLT and the KDE Frameworks, and is a rebranded fork of Kdenlive.

## Features

- Multi-track timeline with nested sequences
- Many video and audio effects, transitions and generators
- Color correction, scopes, audio post-production and subtitling
- Proxy editing for smooth editing of large media
- Render to almost any format with FFmpeg

## Downloads

Grab the latest builds from the GitHub **Releases** page:

- **Windows**: `.msi` installer
- **Linux**: `.AppImage` (make it executable, then run it)

The CI in `.github/workflows/` builds these packages automatically. See
`dev-docs/build.md` for manual build instructions.

## Developer Information

### Technology Stack

Klyp is written in C++ and uses these technologies and frameworks:

- **Core Framework**: MLT for video editing functionality
- **GUI Framework**: Qt and KDE Frameworks 6
- **Additional Libraries**: frei0r (video effects), LADSPA (audio effects)

### Getting Started

1. Check out the build instructions in `dev-docs/build.md` to set up your development environment.
2. Read the architecture (`dev-docs/architecture.md`) and coding guidelines (`dev-docs/coding.md`).

### License

Klyp is free software, licensed under the GNU General Public License v3. See `COPYING`.
