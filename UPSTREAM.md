# Vendored KeePassLib provenance

| Field | Value |
|---|---|
| Upstream repository | <https://github.com/TimothyByrd/KeePassNetStandard> |
| Tag | `v2.61` |
| Commit | `87c2770496ecef9e41ab86f198c9426e2f0039e3` |
| Vendored on | 2026-07-25 |
| Original work | KeePass 2.61 by Dominik Reichl, <https://keepass.info/> |
| Port author | Timothy Byrd |
| Licence | GPL-2.0-or-later; see `LICENSE` |

`KeePassNetStandard` ports KeePassLib to .NET Standard. Only `KeePassLib/` is vendored. Keypaste supplies its own project file and excludes the upstream signing key. The selected tag did not publish a NuGet package.

## Licence

KeePass 2.x permits GNU GPL version 2 or later, as stated in its [licence](https://keepass.info/help/v2/license.html) and source headers. Keypaste takes the GPLv3 option, which AGPL-3.0 §13 permits combining into an AGPL-3.0-only distribution. An earlier claim that KeePassLib was GPL-2.0-only was incorrect.

## Local modifications

Each source modification uses a `KEYPASTE_*` guard defined in `KeePassLib.csproj`. Other source remains verbatim. Unused files are excluded from compilation and retained on disk for upstream comparisons.

### `KEYPASTE_NO_DPAPI`

The port replaces upstream DPAPI protection with ASP.NET Core DataProtection, adding three packages and a key directory under `%APPDATA%/KeePass2`. This guard selects upstream's managed ChaCha20 fallback for in-memory protection on all platforms, without those dependencies or filesystem writes.

| File | Change |
|---|---|
| `Security/ProtectedBinary.cs` | `ProtectedMemorySupported` returns `false`; the DPAPI branches of `Encrypt()` and `Decrypt()` are excluded |
| `Cryptography/CryptoUtil.cs` | `IsProtectedDataSupported` returns `false`; `ProtectData` and `UnprotectData` are excluded to prevent plaintext-returning stubs |
| `Utility/StrUtil.cs` | Unused `EncryptString` and `DecryptString` methods are excluded |
| `Keys/CompositeKey.cs` | The `KcpUserAccount` count in `ValidateUserKeys` is excluded |

### `KEYPASTE_NO_GFX`

This guard excludes `System.Drawing.Common` image decoding, which is Windows-only on the target runtime. Stored PNG bytes in `PwCustomIcon.ImageDataPng` remain unchanged and round-trip through save/load. Desktop rendering is separate.

| File | Change |
|---|---|
| `PwCustomIcon.cs` | `Image`, `GetImage()`, `GetImage(w,h)`, `IsImageValid`, `GetKey` and the image cache are excluded |
| `PwDatabase.cs` | `GetCustomIcon` overloads are excluded |

### `KEYPASTE_KDBX_4_1_MOVES`

`PreviousParentGroup` records the group an object was moved out of, which is how a recycled entry knows where to go back to. `KdbxFile.Write.cs` writes it only at KDBX 4.1, but `GetMinKdbxVersion` raises the written version to 4.1 for group tags, a cleared `QualityCheck`, named or dated custom icons and timestamped custom data — not for `PreviousParentGroup`. A vault keypaste writes is therefore 4.0, and the field is dropped on the next save, so a restore after a reopen cannot find the original group. `ForceVersion` is `internal` to this assembly and the project grants no `InternalsVisibleTo`, so the version cannot be selected from outside.

This guard adds `PreviousParentGroup` to the same version floor upstream already applies to the other 4.1-only fields. A vault stays 4.0 until something is moved or recycled; from then on it is 4.1, which KeePassXC 2.7 and KeePass 2.48 and later read. Nothing else about the format, the cipher or the key derivation changes.

| File | Change |
|---|---|
| `Serialization/KdbxFile.cs` | `GetMinKdbxVersion()`'s group and entry handlers raise the minimum to 4.1 when the object carries a non-zero `PreviousParentGroup` |

### `KEYPASTE_CHALLENGE_RESPONSE`

KeePass has no hardware-key factor; KeePassXC's YubiKey challenge-response changes how the key is derived, so a vault it protects cannot be opened by upstream KeePassLib at all. This guard adds that derivation as KeePassXC's `CompositeKey::rawKey`, `CompositeKey::challenge`, `Kdbx4Reader` and `Kdbx3Reader` define it. A challenge-response key contributes no `KeyData`; `CompositeKey` asks it for its raw answer to a challenge and appends the SHA-256 of every answer, concatenated in the order the keys were added, after the ordinary components. From KDBX 4 the challenge is the KDF seed (AES-KDF's transform seed or Argon2's salt, regenerated on every save) and the hash is part of the KDF input. For KDBX 3.1 the KDF input leaves it out, the challenge is the master seed, and the cipher key is SHA-256 of master seed, answer hash and transformed key. A key with no challenge-response component derives exactly what upstream derives. keypaste implements the key in `Internal/ChallengeResponseKey.cs`, and the padding to 64 bytes the device receives in `Keypaste.Core/HardwareKeys/HardwareKey.cs`.

| File | Change |
|---|---|
| `Keys/IChallengeResponseUserKey.cs` | New: the interface a challenge-response key implements |
| `Keys/CompositeKey.cs` | `CreateRawCompositeKey32`, `GenerateKey32` and `GenerateKey32Ex` gain overloads that challenge; `ChallengeResponse` and `KdfSeed` are added |
| `Serialization/KdbxFile.cs` | `ComputeKeys` challenges the KDF seed from KDBX 4, and the master seed into the cipher key before it |

### `KEYPASTE_ATOMIC_REPLACE`

Where Transactional NTFS is not used, which is always off Windows, `FileTransactionEx` commits a save by deleting the vault and then renaming the temporary file to its name, because `File.Move` could not overwrite on the frameworks upstream targets. A process that dies between the two leaves no file at the vault's path. This guard replaces both calls with `File.Move(temp, vault, overwrite: true)`, a single `rename` on POSIX and a replacing move on NTFS, so the path holds the old vault or the new one at every moment. Remote paths and the Transactional NTFS move are unchanged.

| File | Change |
|---|---|
| `Serialization/FileTransactionEx.cs` | `CommitWriteTransaction` moves a local temporary file over the vault in one call instead of deleting and renaming |

### `KEYPASTE_DURABLE_REPLACE`

On Windows a rename can return while it is only in the cache, so a power loss just after a save could leave the old vault. This guard adds `MOVEFILE_WRITE_THROUGH` to both hops of the Transactional NTFS fallback and replaces `KEYPASTE_ATOMIC_REPLACE`'s `File.Move` with `MoveFileEx(MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)` there, failing with an `IOException` as `File.Move` does. Off Windows the move is unchanged, and keypaste flushes the vault's directory after the commit.

| File | Change |
|---|---|
| `Serialization/FileTransactionEx.cs` | `CommitWriteTransaction` and `TxfMove` rename with write-through on Windows |
| `Native/NativeMethods.cs` | `MOVEFILE_WRITE_THROUGH` |

### `KEYPASTE_LAST_LOOK`

`FileTransactionEx` reads the vault's attributes, creation time, owner and permissions, and on Windows creates a transaction, between the caller's `CommitWrite` and the step that replaces the vault. keypaste looks at the vault once more directly before that step, and makes every replacement that isn't a transaction itself, through a file it keeps open, since on Windows a program that opened a temporary file can move or delete it after its rename.

This guard adds `CommitTransaction`, which replaces the vault as a Transactional NTFS transaction and in no other way, and `IsTransactedMove`, which says beforehand whether one can be tried. Its callback runs once the transaction holds the vault's name, directly before the commit. If the callback throws, its exception reaches the caller; if the system refuses the transaction, `CommitTransaction` returns false without the fallback's two renames. Either way the vault stays, encrypted or hidden again if it was, and the temporary file is deleted. A vault that is missing by then is a `FileNotFoundException`. `CommitWrite` does what it did.

| File | Change |
|---|---|
| `Serialization/FileTransactionEx.cs` | `IsTransactedMove` and `CommitTransaction`; `TxfMoveWithTx` calls the callback before the commit |

### `KEYPASTE_TWOFISH`

KeePass reads and writes Twofish only through its TwofishCipher plugin, so upstream's `CipherPool` holds AES and ChaCha20 alone and a Twofish vault KeePassXC wrote failed to open with "unknown cipher". This guard registers Twofish under the UUID the plugin and KeePassXC write, `ad68f29f-576f-4bb9-a36a-d47af965346c`: a 256-bit key and a 128-bit IV, in CBC mode with PKCS#7 padding. The block cipher, the mode and the padding are BouncyCastle C#'s, vendored in [bouncycastle-twofish](bouncycastle-twofish/UPSTREAM.md) and compiled into this assembly as internal types; the engine only moves whole blocks through them and zeroes its key copies when its stream closes. Every reader and writer of a KDBX file takes its cipher from `CipherPool.GlobalPool`, so the CLI and the desktop both open and save Twofish vaults with no registration of their own and no reflection. keypaste never chooses Twofish: a vault keeps the cipher it was opened with.

| File | Change |
|---|---|
| `Cryptography/Cipher/TwofishCipherEngine.cs` | New: the engine and the CBC transform it streams through |
| `Cryptography/Cipher/CipherPool.cs` | `GlobalPool` adds `TwofishCipherEngine` after AES and ChaCha20 |
| `KeePassLib.csproj` | Defines the guard; the SDK compiles `bouncycastle-twofish/src/**/*.cs` with the rest |

### `KEYPASTE_KEPT_VERSIONS`

`KdbxFile` trims every entry's history to the vault's `HistoryMaxItems` and `HistoryMaxSize` each time it reads or writes a file (`MaintainBackups` in `KdbxFile.Read.cs` and `KdbxFile.Write.cs`), so a version keypaste's merge moves into an entry's history would be dropped by the merged copy's own save whenever that version alone exceeds the limits, as with history off or a version larger than the size limit. keypaste keeps it: its merge marks each such version with the entry custom data item `keypaste.kept-by-merge`, and this guard makes history maintenance remove the oldest unmarked version and stop when only marked ones are left over the limits. The next backup of the entry, which every edit makes first, removes the marks, so the vault's own trimming meets those versions at the entry's next edit.

"Oldest" is the version written first, by its position in the entry's history. Upstream removes the one with the earliest `LastModificationTime`, which is only the clock of the device that wrote it: after an edit from a device whose clock was behind, upstream drops that later edit and keeps earlier ones. An edit made in keypaste or KeePassXC drops the version at the first position, so under this guard reading and saving a file drop the same one.

keypaste 1.0.0 named the mark `KEYPASTE_KEPT_BY_MERGE`. Both names are read as the mark and both are removed by the next backup, so a version 1.0.0 marked is kept as before. 1.0.0 reads only its own name: a 1.0.0 install saving the same vault on another device trims a version marked `keypaste.kept-by-merge` as an unmarked one, so it can drop a version a later keypaste's merge kept, and its edits leave that mark in place until a later keypaste edits the entry. 1.0.0's merge also tells versions apart by the new mark, so merging a later keypaste's save it can keep one version twice, marked and unmarked, within the vault's history limits, and it counts the new mark as a change beside a tag.

| File | Change |
|---|---|
| `PwEntry.cs` | Adds `KeptVersionKey`, `LegacyKeptVersionKey` and `IsKeptVersion`, true under either name; `RemoveOldestBackup` removes the version at the first position, skipping a marked one, and says whether it removed one, and `MaintainBackups` stops when it removed none; `CreateBackup` removes the marks from the entry's history before it backs the entry up |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_INVARIANT_TEXT`

KeePassLib sorts an entry's tags with `string.Compare` under the current culture, which orders them differently from one culture to another before they are written, and reads a KDBX 3.1 date, a number and a password's rating with the current culture too; an ISO date with its `T` read correctly under Arabic, Thai and Persian in a probe, and this stops relying on that. The desktop process has a real culture and the CLI's is invariant, so both must read and write alike (Q.16). This guard makes the parsing, comparing and casing on the paths keypaste calls say invariant or ordinal, which is what they already did under invariant globalization.

The names of an entry's fields and attachments and of custom data are keys of a `SortedDictionary` upstream gives no comparer, so a culture that finds two of them equal, such as `FOO` with and without a U+200B, kept one value of the two on reading and the next save dropped the other. They are now compared ordinally, as KeePassXC does, and written in ordinal order; no reader depends on the order.

| File | Change |
|---|---|
| `Utility/StrUtil.cs` | `TryParseUShort`, `TryParseInt`, `TryParseUInt`, `TryParseLong`, `TryParseULong` and `TryParseDateTime` read invariant; `CompareNaturally` compares ordinally, ignoring case, and skips Windows' `StrCmpLogicalW`, so a vault's tags are written in one order on every platform; `Split`'s case-sensitive search is ordinal |
| `Collections/ProtectedStringDictionary.cs`, `Collections/ProtectedBinaryDictionary.cs`, `Collections/StringDictionaryEx.cs` | The dictionary compares names ordinally |
| `Utility/TimeUtil.cs` | `SerializeUtc` and `TryDeserializeUtc` look for the `Z` ordinally |
| `Utility/UrlUtil.cs` | `IsUncPath` and the removal of leading `.\\` compare ordinally |
| `Serialization/IOConnectionInfo.cs` | `IsLocalFile` searches ordinally |
| `Serialization/KdbxFile.Write.cs`, `Cryptography/QualityEstimation.cs`, `Cryptography/PopularPasswords.cs` | Lower-case invariant, so a password rates the same under every culture |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_PURE_TAG_READS`

`PwEntry.Tags` and `PwGroup.Tags` normalize and sort their list on every read, so two threads reading one entry's tags, such as Security's scan and the desktop window, write to a list the other is walking. keypaste reads and writes tags under one lock in `KeePassInterop`, and this guard keeps KeePassLib's own reads, such as a save's, from writing to a list already in normal form.

| File | Change |
|---|---|
| `Utility/StrUtil.cs` | Adds `AreTagsNormalized`, true when `NormalizeTags` would leave the list as it is |
| `PwEntry.cs`, `PwGroup.cs` | The `Tags` getter normalizes only a list that is not in normal form |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_TRANSACT_REPARSE_POINTS`

`FileTransactionEx` turns its transaction off for any vault file carrying `FileAttributes.ReparsePoint`, so that a save does not replace a symbolic link with a plain file. On Windows that attribute also marks OneDrive placeholders and deduplicated files, which upstream then saves by truncating the vault and writing it in place, so a failure or a crash mid-save leaves it empty or partial. keypaste hands the transaction the final target of a link, never the link, and this guard turns the transaction off only for a path that is still a link (`FileInfo.LinkTarget` is set), so every other reparse point is replaced by a flushed temporary file and one rename.

| File | Change |
|---|---|
| `Serialization/FileTransactionEx.cs` | The constructor tests `FileInfo.LinkTarget` instead of `FileAttributes.ReparsePoint` |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_COUNT_UNKNOWN`

`KdbxFile`'s reader skips every XML element it does not know (`ReadUnknown`), ignores every attribute other than the five it reads, and skips outer and inner header fields of an unknown ID, so data another program or a newer KDBX version adds is gone from the next save, as it is from KeePassXC's. keypaste keeps what it writes in elements KeePassLib knows; this guard counts the elements, attributes and header fields a load skipped, so keypaste can keep a copy of the file before the save that drops them, whatever its backup floor says, and say where that copy is. An attribute counts by name, so one of the five on an element that does not take it is not counted, and a namespace declaration, which holds no data, is not either. The count is reset by each load and by `Clear`, and nothing about reading or writing changes.

| File | Change |
|---|---|
| `PwDatabase.cs` | Adds `UnknownDataRead`, reset with the rest of the database's state |
| `Serialization/KdbxFile.Read.cs` | `Load` resets the count, and `ReadHeaderField` and `ReadInnerHeaderField` add one for each field of an unknown ID |
| `Serialization/KdbxFile.Read.Streamed.cs` | `ReadDocumentStreamed` passes each element it reads to `CountUnknownAttributes`, which adds one for each attribute other than `ID`, `Ref`, `Protected`, `ProtectInMemory` and `Compressed`, and `ReadUnknown` adds one for each element it skips |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_READ_VERSION`

`KdbxFile` writes the lowest KDBX version the database's content needs, which is 4 or later for every database, so saving a KDBX 3.1 file replaces it with one KeePass before 2.35 cannot open, and upstream keeps the version it read private to the reader. This guard records that version on the database, so keypaste can keep a copy of the 3.1 file before its first save, whatever its backup floor says, and say where that copy is. It is reset by each load and by `Clear`, and nothing about reading or writing changes.

| File | Change |
|---|---|
| `PwDatabase.cs` | Adds `FileVersionRead`, reset with the rest of the database's state |
| `Serialization/KdbxFile.Read.cs` | `Load` resets it and `LoadHeader` sets it to the version the header names |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_EXACT_TEXT`

An XML reader gives back a carriage return written as it is as a line feed, and upstream's reader drops text that is only spaces, tabs and line breaks. A text holding either, in any field, name or custom data, would not be the text the file holds, and keypaste refuses a save whose bytes read back as another vault. With this guard `KdbxFile` writes a carriage return as `&#xD;`, which every XML reader gives back as it is, and reads text of only whitespace. A file with neither reads as before, and on Linux and macOS its bytes are written as before. On Windows, upstream wrote each line feed inside a text as a carriage return and a line feed, and this writes the line feed alone, so the bytes there differ while the text read back is the same. The shared `XmlUtilEx` settings are unchanged, because an XML key file is written through them and must stay as KeePass writes it. KeePass and KeePassXC read such a carriage return, and each writes it as a line feed at its own next save. KeePass reads a text of only whitespace as an empty one.

| File | Change |
|---|---|
| `Serialization/KdbxFile.Write.cs` | `Save` creates its XML writer with `NewLineHandling.Entitize` |
| `Serialization/KdbxFile.Read.Streamed.cs` | `ReadXmlStreamed` creates its XML reader with `IgnoreWhitespace` off, and `ReadDocumentStreamed` steps over the whitespace between elements |
| `KeePassLib.csproj` | Defines the guard |

### `KEYPASTE_KEPT_KEY`

Upstream derives the key for every load, and again under a new salt for every save. With this guard `KdbxFile` takes a key an earlier load or save derived, and hands back the one it derived. A save given a key writes the database's KDF parameters as they are, salt included; the master seed, the encryption IV and the inner stream key stay new. Without a key it does as upstream does. `KdbxFile` doesn't check that a key belongs to the parameters; keypaste does, before it gives one. It also gives the SHA-256 of the parameters and the key it used, taken from the bytes it used, so keypaste can tell a key or parameters damaged later.

| File | Change |
|---|---|
| `Serialization/KdbxFile.cs` | Adds `TransformedKey`, which `ComputeKeys` uses in place of a derivation and otherwise sets, and `HashOfKeyUsed`, which it sets |
| `Serialization/KdbxFile.Write.cs` | `Save` draws a new salt only when no key was given |
| `Security/ProtectedBinary.cs` | Adds `Erase`, which zeroes the data and leaves the object empty; `ReadData` returns no bytes once erased |
| `KeePassLib.csproj` | Defines the guard |

### Files excluded from compilation

| Path | Reason |
|---|---|
| `Translation/**` | UI translation; also excluded by the upstream port |
| `Native/ClipboardU.cs` | WinForms clipboard; also excluded upstream |
| `Properties/AssemblyInfo.cs` | Assembly attributes are SDK-generated; also excluded upstream |
| `Utility/GfxUtil.cs` | System.Drawing image decoding, used only by `PwCustomIcon` |
| `Keys/KcpUserAccount.cs` | Machine-bound Windows account key; incompatible with the portable-vault scope and the last consumer of `CryptoUtil.ProtectData` |

The project has zero `PackageReference` entries and an empty `net10.0` dependency set in `packages.lock.json`. The BouncyCastle sources it compiles are vendored files, not a package.

## Re-merging an upstream security patch

1. Clone `https://github.com/TimothyByrd/KeePassNetStandard` and check out the selected tag. If the port lacks an upstream patch, compare against `dlech/KeePass2.x`'s `KeePassLib/` and apply it manually.
2. Compare that tree with this directory, excluding `KeePassLib.csproj`, `UPSTREAM.md`, `LICENSE` and `packages.lock.json`. Review every difference outside the documented guards.
3. Copy the updated source, reapply the guards and update the provenance table. `rg KEYPASTE_ third_party/KeePassLib` finds modification sites.
4. Run the verification chain, including real KeePassXC compatibility.

Review new package references. The upstream commit after `v2.61` added `System.Security.Cryptography.ProtectedData` and NuGet packaging metadata, which informed the original tag selection.
