# KeePassLib, as keypaste uses it

The library that reads and writes KeePass files in [keypaste](https://github.com/notinferred/keypaste). It is KeePassLib from KeePass 2.61, ported to .NET Standard by Timothy Byrd, with keypaste's changes.

**This isn't the official KeePass.** For that, go to [keepass.info](https://keepass.info/). For the port, go to [KeePassNetStandard](https://github.com/TimothyByrd/KeePassNetStandard).

## What's different

Every change is behind a `KEYPASTE_…` switch in the source, and [UPSTREAM.md](UPSTREAM.md) lists each one with its reason and the files it touches. The rest is as the port published it, so you can compare the two.

`bouncycastle-twofish/` holds the Twofish cipher from BouncyCastle, for vaults that use it.

## Use

This isn't a published package. keypaste includes it as a Git submodule in `third_party/KeePassLib`, where its tests and its CI are too. To build and test it, [build keypaste](https://github.com/notinferred/keypaste/blob/main/CONTRIBUTING.md).

Report a problem in [keypaste's issues](https://github.com/notinferred/keypaste/issues), not to KeePass, and a security problem [privately](https://github.com/notinferred/keypaste/blob/main/SECURITY.md#reporting-a-vulnerability).

## Licence

KeePassLib is by Dominik Reichl, under the GPL version 2 or later ([LICENSE](LICENSE)). The Twofish code has [its own licence](bouncycastle-twofish/LICENSE).
