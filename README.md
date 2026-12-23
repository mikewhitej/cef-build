# CEF build

Build steps for the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) on Linux x64 with H.264 and AAC, which the official builds leave out. It runs on GitHub's own runners.

There are no downloads here. The artifacts of each run are encrypted, for private testing. H.264 and AAC are covered by patents in many countries.

The scripts are a cut-down copy of [cllpse/brwsr-cef](https://github.com/cllpse/brwsr-cef) (MIT; see `LICENSE` for everyone it builds on). Changes: Linux x64 only, encrypted artifacts, no releases.

## Use

1. Set the `CEF_PASSPHRASE` secret once.
2. Put the version in `CEF_VERSION`, named as in the [official archives](https://cef-builds.spotifycdn.com/index.html).
3. Run the *Build CEF* workflow. A later version of the same branch starts from the previous build's objects.
   *Check for a new CEF* runs once a day and starts *Build CEF* by itself for a newer stable release that has no run yet.
4. Download `cef-distrib-linux64`, decrypt the `.gpg` file with `gpg --decrypt` and check it against the `.sha256` file.

CEF and Chromium are under BSD licences, and Chromium's FFmpeg is under the LGPL.
