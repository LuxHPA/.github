# Contributing to Lux

Lux High Precision Audio is a set of repositories that build together. This guide applies to all of them.

## Clones side by side

The applications reference the libraries by relative path, so every repository you build is cloned
into the same folder:

```sh
mkdir luxhpa && cd luxhpa
for repo in luxdsp luxplayer luxdroid luxprotocol luxoutput luxapi luxslimproto luxroonbroker; do
    git clone https://github.com/LuxHPA/$repo.git
done
```

| Repository | Needs next to it |
|---|---|
| luxdsp | luxprotocol, luxapi, luxslimproto, luxroonbroker |
| luxplayer | luxoutput, luxprotocol |
| luxdroid | luxplayer, luxoutput, luxapi, luxprotocol |
| luxprotocol, luxoutput, luxapi, luxslimproto, luxroonbroker | nothing |

## Build and test

Every repository needs the .NET 10 SDK. luxoutput, and the applications that use it, also need Rust
with `cargo`, and on Linux the alsa-lib headers; luxdroid needs the Android toolchain its README
lists.

| Repository | Build | Test |
|---|---|---|
| luxdsp | `dotnet build luxdsp/LuxDsp.slnx` | `dotnet test luxdsp/LuxDsp.slnx` |
| luxplayer | `dotnet build luxplayer/LuxPlayer.slnx` | `dotnet test luxplayer/LuxPlayer.slnx` |
| luxdroid | `dotnet publish luxdroid/LuxDroid/LuxDroid.csproj -f net10.0-android -c Release` | `dotnet test luxdroid/LuxDroid.Tests` |
| luxprotocol | `dotnet build luxprotocol/LuxProtocol.slnx` | `dotnet test luxprotocol/LuxProtocol.slnx` |
| luxoutput | `cargo build --release` and `dotnet build LuxOutput.slnx` in `luxoutput` | `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings` in `luxoutput` |
| luxapi | `dotnet build luxapi/LuxApi.slnx` | `dotnet test luxapi/LuxApi.slnx` |
| luxslimproto | `dotnet build luxslimproto/LuxSlimProto.slnx` | `dotnet test luxslimproto/LuxSlimProto.slnx` |
| luxroonbroker | `dotnet build luxroonbroker/LuxRoonBroker.slnx` | `dotnet test luxroonbroker/LuxRoonBroker.slnx` |

The builds treat warnings as errors. luxdsp and luxplayer have a man page in `docs/`, rendered to
`docs/<program>.pdf` by `docs/build.sh` with groff; the specifications are `docs/PROTOCOL.md` in
luxprotocol and `docs/ROON_PROTOCOL.md` in luxroonbroker. A change that alters what a page
describes updates the page in the same commit.

## Code

- C# follows the style of the code around it: XML documentation on every member, explicit types,
  regions in the order of the existing files.
- Code, comments and documentation are in English, in the present tense, and describe what the code
  does.
- The user interfaces of LuxDSP and LuxDroid are in English and Italian: a new text goes into both
  resource files.

## Commits

One change per commit, with a short subject in the form `type: what changes`, where the type is
`feat`, `fix`, `refactor` or `docs`:

```
fix: read the protocol version before decoding the hello
```

## Reporting a problem

Open the issue in the repository of the component: luxdsp for the server and its web interface,
luxplayer for the player, luxdroid for the app. Write what you did, what you expected and what
happened, with the versions of the components and the platform. Attach:

- from LuxDSP, the diagnostic package: **Diagnostics** in the web interface, **Download the
  diagnostic package**;
- from LuxDroid, the diagnostic log: **Settings**, **Diagnostics**, **Record the diagnostic log**,
  reproduce the problem, then **Export diagnostic log**;
- from LuxPlayer, the output of `luxplayer -t` and the log of a run with `-d all=debug -f <file>`.

## License

Lux is released under the GNU General Public License, version 3 or later. By contributing you
agree that your contribution is released under the same license.
