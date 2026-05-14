# LePotatoFlasher releases

Public Velopack release feed for **LePotatoFlasher**, the Howard Medical
Windows production SD-cloning tool used to clone Le Potato master images
to USB SD readers in parallel.

This repo only holds release artifacts (`.nupkg` / `Setup.exe` /
`Portable.zip` / `RELEASES` / `releases.win.json` per version). All source
lives in the private monorepo **[Howard-Medical/SIPall](https://github.com/Howard-Medical/SIPall)**
under `forTheField/LePotatoFlasher/`.

Installed copies poll this repo via Velopack's `GithubSource` on launch +
every 30 min; new releases auto-install on the next app restart.

See the latest release for installer + changelog.
