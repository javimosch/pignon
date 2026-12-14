# pignon

Procedural 3D buildings from a short text file, built for coding agents: walls, windows, roofs,
towers and ruins exported as GLB, breakable into pieces, with a rendered preview sheet.

**Free for noncommercial use. Commercial use needs a licence: javi@intrane.fr** ([Machin Technologies](https://machin-technologies.intrane.fr))

## Install (Linux x86_64)

    B=https://github.com/javimosch/pignon/releases/latest/download
    curl -fsSLO $B/pignon-linux-x86_64 -O $B/pignon-linux-x86_64.sha256
    sha256sum -c pignon-linux-x86_64.sha256
    install -Dm755 pignon-linux-x86_64 ~/.local/bin/pignon

## Use

    pignon guide                            # everything an agent needs
    pignon recipes                          # working buildings to start from
    pignon recipes neon-tower --out work
    pignon make work/neon-tower.pig -o tower.glb

Textures need [texgen](https://github.com/javimosch/machin-texgen/releases); without it, materials are flat colours.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): personal, hobby, study and other noncommercial use is free.
This is not open source, and the source is not published.

**Commercial use needs a licence.** That includes using pignon on a commercial project, and making
buildings or textures for one with it or its recipes. You may evaluate it commercially for 30 days
without one. To buy, write to **javi@intrane.fr**. Price on request.
