# pignon

Procedural 3D buildings from a short text file, built for coding agents: walls, windows, roofs,
towers and ruins exported as GLB, breakable into pieces, with a rendered preview sheet.

**Free for noncommercial use. Commercial use needs a licence: javi@intrane.fr** ([Machin Technologies](https://machin-technologies.intrane.fr))

## Install (Linux x86_64)

    curl -fsSLO https://github.com/javimosch/pignon/releases/latest/download/pignon-linux-x86_64
    curl -fsSLO https://github.com/javimosch/pignon/releases/latest/download/pignon-linux-x86_64.sha256
    sha256sum -c pignon-linux-x86_64.sha256
    install -Dm755 pignon-linux-x86_64 ~/.local/bin/pignon

## Use

    pignon guide                            # everything an agent needs
    pignon recipes                          # working buildings to start from
    pignon recipes neon-tower --out work
    pignon make work/neon-tower.pig -o tower.glb

Textures need [texgen](https://github.com/javimosch/machin-texgen/releases); without it, materials are flat colours.

## Telemetry

pignon sends one anonymous usage event per run: tool, version, OS, architecture, the command name, whether it failed, and the time. It never sends arguments, file names or contents, paths, hostnames or any id. It is sent by `curl` after the result is written, never delays a command, and silently does nothing if it cannot connect. The first run prints a notice on stderr.

Turn it off with `PIGNON_TELEMETRY=0`, `DO_NOT_TRACK=1` or `pignon telemetry --off`. It is off in CI. `pignon telemetry` prints the exact next payload, and `PIGNON_TELEMETRY_URL` points it at a collector of your own. It follows [cli-telemetry-spec](https://github.com/javimosch/cli-telemetry-spec).

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): personal, hobby, study and other noncommercial use is free.
This is not open source, and the source is not published.

**Commercial use needs a licence.** That includes using pignon on a commercial project, and making
buildings or textures for one with it or its recipes. You may evaluate it commercially for 30 days
without one. To buy, pay 99 EUR once for a business of up to 10 people, covering all the Machin Technologies commercial tools: [price and licence terms](https://machin-technologies.intrane.fr/#terms). Larger companies: **javi@intrane.fr**.
