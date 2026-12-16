# homebrew-amiaos
Homebrew tap for AMIA Open Source formulae:

- **astataudit** — Generate audiovisual metrics for audio via FFmpeg and BWF MetaEdit.
- **audioqc** — An aid for performing automated QC of digitized audio collections.
- **audiorecorder** — Tool for calibration and recording of analog audio sources.
- **Cable Bible** — A comprehensive guide to cables and connectors used in audiovisual archiving.
- **deckcontrol** — Control an attached videodeck via Blackmagic Design Decklink SDK.
- **decklinksdk** — An unofficial repository for openly-licensed SDK files from Blackmagic’s Desktop Video software development kit. Note that decklinksdk is used by vrecord.
- **grabbags** — Enhanced implementation of the Library of Congress’s BagIt Library.
- **gtkdialog** — A small utility for fast and easy GUI building. Note that gtkdialog is used by vrecord.
- **LTOpers** — Scripts for doing stuff with LTFS.
- **mkvparse** — A simple Matroska (MKV) parser.
- **pbprotracktor** — Make postgres calls to public broadcasting scheduling databases to produce a PBCore XML output.
- **sccyou** — Create scc or srt outputs from video files which contain EIA-608 data.
- **vrecord** — Open-source software for capturing a video signal and turning it into a digital file.

Before installing the first app, run the following two commands in your terminal:
```
brew tap amiaopensource/amiaos
brew trust amiaopensource/amiaos
```

All the formulae work on macOS and most of them also on Linux, including on Windows Subsystem for Linux (WSL).

## Troubleshooting

Known issues and their mitigation are grouped in a [dedicated page](TROUBLESHOOTING.md).

## Contributing

Contributions are very welcome! Please consider the [Contributing Guidelines](CONTRIBUTING.md).

## Code of Conduct

Our code of conduct is [Contributor Covenant](CODE_OF_CONDUCT.md). All contributors agree to abide by its terms. To report violations contact a member of the [Governance Interest Group](https://github.com/amiaopensource/governance).

## Maintainers

- Andrew Weaver (@privatezero)
- Dave Rice (@dericed)
- Reto Kromer (@retokromer)

## Contributors

- Andrew Weaver (@privatezero)
- Annie Schweikert (@aeschweik)
- Ashley Blewer (@ablwr)
- Basti Becker (@bastibeckr)
- Catriona Schlosser (@CSchloss385)
- Dave Rice (@dericed)
- Dinah Handel (@dinahhandel)
- Elder Orb (@ElderOrb)
- Ethan Gates (@EG-tech)
- Fabio Utzig (@utzig)
- Henry Borchers (@henryborchers)
- Jonathan Farbowitz (@jfarbowitz)
- Kieran O'Leary (@kieranjol)
- Maxime Gervais (@g-maxime)
- Reto Kromer (@retokromer)
- Savannah Campbell (@savcampbell)
- Smithsonian National Museum of African American History and Culture (@NMAAHC)

Last updated on 2026-12-15.

## Copyright, License and Disclaimer

Copyright (c) 2014–2027 AMIA Open Source

The formulae are released under a [MIT License](LICENSE).

The formulae are provided “as is” without warranty or support of any kind.

---

## Abandoned formulae

These projects are no longer developed nor maintained. Yet please feel free to reactivate them, if you are interested in!

- **digibase** — Uses MySQL to create a database which tracks tapes through a digitization workflow, designed to work with vrecord and [mediamicroservices](https://github.com/mediamicroservices).
- **ffmpegdecklink** — A static build of FFmpeg with Decklink. It was used by vrecord until 2025. You can use [ffmpeg-ma](https://github.com/MediaArea/homebrew-mediaarea), provided by [MediaArea](https://mediaarea.net).
- **lenticular** — Digital restoration of lenticular colours from greyscale digitisations.
- **mpv** — A cross platform media player (forked from https://github.com/mpv-player/mpv)

## Removed formula

- **ffmprovisr** — Repository of useful FFmpeg command lines for archivists. This resource is now “only” available online and no longer offline.
