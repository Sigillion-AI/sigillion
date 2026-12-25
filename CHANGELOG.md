# Changelog

Every release is also on the [Releases page](https://github.com/Sigillion-AI/sigillion/releases), with the wheels
and their SHA-256. Watch this repository > Custom > Releases to be told of the next one.

## 0.1.5 (25 December 2026)

Encryption of what is kept, and records signed and anchored. They need a licence. What was free stays free, except
making a proof (`sigillion prove`).

- Encryption, with a licence, on Windows and Linux: `sigillion protect encryption on --recovery-folder FOLDER`.
  Before you turn it on, run `pipx inject sigillion sqlcipher3==0.6.5`. Conversations saved before you turn
  encryption on stay as they were: only new ones are encrypted.
- The key stays with you: a copy on your computer, 24 recovery words you write down and a recovery file in the folder
  you name. We never receive any of them. If you lose all three, nobody can open what was encrypted, not even us.
- Encryption covers what was said and done in your conversations. The names of sessions, the paths of your project
  folders and the paths of some files stay readable in the folder where Sigillion keeps its memory. If a name or a
  folder is confidential itself, such as a client's, keep that folder off shared drives and cloud sync.
- If several computers share one Sigillion folder, update every one of them before you turn encryption on: a computer
  still on an earlier version keeps saving unencrypted. An earlier version also stops searching that folder once 0.1.5
  has made its search index again: it says a newer Sigillion made the index. `sigillion verify` and
  `sigillion status` say when a conversation was saved unencrypted while encryption was on.
- Search and recall read encrypted conversations on the computer that keeps the key. `sigillion-reader` opens an
  encrypted store with that computer's key, the 24 words or the recovery file.
- When a session can't be saved encrypted yet, each new session says so at its start. One that was deleted before it
  could be saved is listed by `sigillion lost`.
- Signing and anchors, with a licence: `sigillion protect signing on` and `sigillion protect anchors on`.
  `sigillion anchor --setup` writes the store's newest segment and its hash where an agent can't change it;
  `sigillion anchor --to FOLDER` writes them to a USB stick or another disk too.
- `sigillion prove` needs a licence from this version; in 0.1.3 it needed none. Checking stays free:
  `sigillion verify` and `sigillion-reader` check hashes, signatures, anchors and receipts with no licence.
- A third agent tool on the same memory needs a licence. Any two stay free (today Claude Code and Cursor), with
  recording, the brief, search and recall, and export. The terms: LICENSE, Version 3.
- `sigillion moved <old folder>`, run from the new folder: a project whose folder was renamed or moved keeps its
  memory.
- Recall: `only` keeps the turns of one kind (decided, changed or failed) and `session` those of one session. A word
  of the question that no turn holds is read as the store's own word one or two letters away, and the answer says so:
  "(spelling: typed -> read)".
- Redaction, rules version 6: a secret kept under a secret's name is replaced whatever its shape (a list, a number,
  a name and value pair); PINs, one-time codes, recovery codes and backup codes are replaced too. A segment sealed by
  an earlier version is never changed (lossless), so it may still hold such a secret.
- Windows: a program run as administrator that writes in Sigillion's folders no longer locks you out of them.
  `sigillion status` names a folder Sigillion can't use, with the command that mends it.
- Windows: python.org's Python 3.12.8 and 3.13.1 can't turn a protection on (their signing certificates were
  revoked). `sigillion status` says so, with the way out: update Python, then `pipx reinstall sigillion`.
- When Sigillion can't save (a folder it can't write to, or can't list), each new session says so at its start and
  `sigillion status` names the place.
- A store whose HEAD contradicts its chain is refused, never written over. `sigillion accept-end` shows what going
  on from its newest segment would accept.
- A save no longer prepares the store's compression dictionary again each time.
- Fixed, on Windows, in 0.1.3 too: the worker that saves sessions in the background could take about an hour over
  a few sessions and keep a processor busy, because Windows held its memory at about 32 MiB.
- Fixed, in 0.1.3 too: Sigillion saves a queued Claude Code transcript only from Claude Code's own projects folder
  and follows no link there. Before, someone able to write in Sigillion's folder (a shared drive, a two-way sync)
  could make it save another `.jsonl` file that you can read.
- Fixed: a Cursor conversation saved with no project folder could not be opened from its own search result.
- No package for the Mac in this version. On a Mac with Apple silicon the same command installs 0.1.3, which has no
  encryption, signing or anchors.
- To upgrade: close every Claude Code session and every Cursor window first. Then run
  `pipx install --include-deps --force sigillion`, then `sigillion install` again (and `sigillion install cursor` if
  you use Cursor). A session that stays open keeps running the earlier version until it ends.

Packages: sigillion 0.1.5 (the engine, compiled), sigillion-capture 0.1.5 and sigillion-format 0.1.5 (readable
source). Windows and Linux (x86_64).

```
0d2a865ce855ddcc366f0e65e83f35ef5dddb40efb4ce3d43a0140d55b10aeb2  sigillion-0.1.5-cp310-abi3-win_amd64.whl
4f0e4fe96e9c829b4572f8c2ac82ce653b02246f78a8646adb88bd32a1072fe8  sigillion-0.1.5-cp310-abi3-manylinux_2_28_x86_64.whl
91b440aba9c890eb5d72ecdf7ec9b0f2354a4941b49859dede387c09dd833ad8  sigillion_format-0.1.5-py3-none-any.whl
119f2805e63939840f6eb83b259d813f9a3cb68fbf6462116a7d52e045b5abc1  sigillion_capture-0.1.5-py3-none-any.whl
```

## 0.1.3 (9 November 2026)

Saving fixed for sessions holding a Windows path; the search index under a name of its own.

- Fixed: in 0.1.1 and 0.1.2 a session or a Cursor chat could stop saving at a line holding a `\u` not followed by
  four hex digits, most often a Windows path in a command, such as `C:\Users\me\AppData\Local\uv`. Nothing after that
  line was kept. Such a backslash is now kept as written. Upgrade, then run `sigillion install` again (and
  `sigillion install cursor` if you use Cursor): it seals what Claude Code and Cursor still keep of those sessions.
- The search index has a name of its own (`engine/search.sqlite`), so a Sigillion 0.1.0 still running in an open
  session can no longer rebuild it. The first start after the upgrade builds the new index once: about two minutes
  on a store of 156 MB. Until it is built, recall answers from what is there and says so.
- The old index files (`engine/index.sqlite`, `engine/index.lock` and `engine/windows/`) are left as they are: an
  earlier Sigillion still running uses them. `sigillion status` names them with their size in its `old index` row.
  Remove them when no session of an earlier Sigillion is open.
- `sigillion status` says where a store's chain is broken: a segment missing or one that does not follow the one
  before it. Then run `sigillion verify`.
- The PyPI pages link to sigillion.com and to SECURITY.md.
- Before you upgrade from 0.1.0, close every Claude Code session and every Cursor window. 0.1.0 can't be changed: an
  open session keeps running it until the session ends.

Packages: sigillion 0.1.3 (the engine, compiled), sigillion-capture 0.1.3 and sigillion-format 0.1.3 (readable
source). Windows and Linux (x86_64), macOS (Apple silicon).

```
2e51757cd18826d75bdbc98e50707039fd89db6c895f0404e92beab4ea94cf80  sigillion-0.1.3-cp310-abi3-macosx_11_0_arm64.whl
2ca36db7afa5efa1ddb8097047ef54650ede5bf62ff15819c4f7c46deb5bb703  sigillion-0.1.3-cp310-abi3-win_amd64.whl
3f3459347a36092507c8c37e3fed98194de295ebf44a4e42b8f94a77d7475f10  sigillion-0.1.3-cp310-abi3-manylinux_2_28_x86_64.whl
f8c16c8b66d18c907554913521502eebfc7c961a5e6a247425b47bfba602a3f2  sigillion_format-0.1.3-py3-none-any.whl
226345f303da2631633638556d0280b6777c98d55857433f54fefcf87a2b8897  sigillion_capture-0.1.3-py3-none-any.whl
```

## 0.1.2 (4 November 2026)

The Mac with Apple silicon.

- Sigillion runs on a Mac with Apple silicon (M1 or later) and macOS 11 or later: one engine wheel for every Python
  from 3.10 (`macosx_11_0_arm64`), built, installed and tested on GitHub's macOS 15 runners with Python 3.10 to 3.15.
  Not yet: a Mac with an Intel processor.
- On macOS every durable write asks the drive itself to write the bytes (`F_FULLFSYNC`, as SQLite does); the plain
  `fsync` only where the volume refuses it. macOS's own `fsync` hands the bytes to the drive's cache, which a power
  cut can lose. Nothing changes on Windows or Linux.
- The brief's clock reads the system's processes on macOS too, so a start that takes too long is said there as on
  Windows and Linux.
- A store whose path is longer than the system allows is refused in one line with the system's own words. On
  Windows, past 32,767 UTF-16 units, 0.1.1 said a bug instead.
- When Claude Code is too old, `sigillion install` names Homebrew's update command on a Mac
  (`brew upgrade claude-code`), as it names WinGet's on Windows.
- Cursor on a Mac is not measured yet. The engine's PyPI page still says Cursor was measured on Windows.

Packages: sigillion 0.1.2 (the engine, compiled), sigillion-capture 0.1.2 and sigillion-format 0.1.2 (readable
source). Windows and Linux (x86_64), macOS (Apple silicon).

```
4cf47ed1881f6dbdbcb1e7c5f521e4ddd4ed9d6a5bedd23ded2e657718c6168b  sigillion-0.1.2-cp310-abi3-macosx_11_0_arm64.whl
9422edd78ac9fe35b8e187a5a2adef316bde387449192a36d4be1e6d69b56abc  sigillion-0.1.2-cp310-abi3-win_amd64.whl
baade70bb3bc74aaf196e5ee0f3572a1e3bdef2df1e54c73e6e651ba37daf65a  sigillion-0.1.2-cp310-abi3-manylinux_2_28_x86_64.whl
00d7d878f1f1f2063e8aa87ee8b1e6c292b0efe0d3b412ed26ff00581ab7f9f3  sigillion_format-0.1.2-py3-none-any.whl
951198f648dfad24f322ddb65c413b65309931a7250169adaf4ee38016da4018  sigillion_capture-0.1.2-py3-none-any.whl
```

## 0.1.1 (3 November 2026)

Cursor beside Claude Code, in one store. Free for personal use, with no trial.

- Cursor: `sigillion install cursor` sets Sigillion up in Cursor (restart Cursor once after it). Sigillion keeps your
  Cursor chats: what you typed, what the agent answered and thought, the tools it ran and what they returned, the
  files it changed (as they were before and after each edit) and the long outputs it saved to files. It reads them
  from Cursor's own database, read-only. It brings in every chat Cursor still holds. A chat's first prompt comes with
  the brief. Measured on Cursor 3.27 on Windows.
- One store for both agents: in the same project, Cursor's agent can recall what Claude Code did. Claude can recall
  what you did in Cursor.
- Free for personal, non-commercial use: every feature, with no trial and no licence key. 0.1.0's 30-day trial is
  gone. Use for or within a company needs our written permission (info@sigillion.com). The terms: LICENSE,
  Version 2.
- Redaction, rules version 5: a secret inside a string that is itself inside a string (a tool's result kept as JSON,
  by Cursor and by Claude Code) is now replaced like any other. 0.1.0 read one level only. A segment sealed by 0.1.0
  is never changed (lossless), so it may still hold such a secret.
- A Claude Code request line's hash is keyed when a secret in its message was replaced. Before, the plain hash let
  anyone with the store confirm a guess of the secret.
- Redaction's time grows with the number of secrets in a text, not with its square: 40,000 keys in one text take
  ten times 4,000's time, not about a minute.
- Upgrades: an older Sigillion still running leaves alone a search index a newer one made. Close every Claude Code
  session and every Cursor window before you upgrade: 0.1.0 cannot be changed and still rebuilds a newer index.
- Fixed in Cursor's capture: a prompt edited and sent again could stop its chat from ever sealing again; a turn
  Cursor wrote again in place, with more or fewer characters, is sealed by the next sweep; a time the system's clock
  refuses no longer sets a chat aside; a chat whose brief ran out of time is briefed at its next prompt; Cursor's
  hooks file keeps its version and its mode; Sigillion never writes over a change Cursor made meanwhile; a window on
  a network share or a WSL folder is told why Sigillion does not open it.
- `sigillion status` before any store names both agents. `sigillion uninstall` says where the memory is when the
  plugin's files are in another folder.

Packages: sigillion 0.1.1 (the engine, compiled), sigillion-capture 0.1.1 and sigillion-format 0.1.1 (readable
source). Windows and Linux (x86_64).

```
2b4c0ac7c11226cd9202a01c7ebe9385253c9d66d42ecb4aff0b87885a319aca  sigillion-0.1.1-cp310-abi3-win_amd64.whl
a091bb9cfa2de7c933e3b5359c3321a81c7f170a766ae5960471388e5cb4a493  sigillion-0.1.1-cp310-abi3-manylinux_2_28_x86_64.whl
5d483332b68e51a7cf771c0b8aa7bd1149bda66ae9645bca1d7c249a89ecf35a  sigillion_format-0.1.1-py3-none-any.whl
200dc441a3b25835d9a5a3d3f7a5c8d7339019bade8e4fd8b2dfca32e70c6c6a  sigillion_capture-0.1.1-py3-none-any.whl
```

## 0.1.0 (24 October 2026)

The first release: memory for Claude Code, on your own computer.

- Keeps every Claude Code session, word for word (the secrets it recognises replaced by placeholders first; an image
  or a PDF Claude looked at pointed to by its hash, not copied), compressed and sealed: after a compaction and after
  Claude Code deletes its transcripts.
- Starts each new session with a short brief of where the work stands; Claude recalls and reopens any earlier turn
  when it needs it; each answer keeps a receipt of exactly what it read.
- `sigillion status --actions`: four lines of counts of what Sigillion did for you, safe to paste anywhere.
- Recording is free for good; reading back is free for 30 days, then needs a licence; export always works.
- Windows and Linux (x86_64), Python 3.10 to 3.14, Claude Code 2.1.287 or later. Not yet: macOS, ARM processors,
  Alpine Linux; Python 3.15 needs a C compiler until zstandard publishes a package for it.
- Not yet: encryption of what is kept; search by meaning (being worked on).

Packages: sigillion 0.1.0 (the engine, compiled), sigillion-capture 0.1.0 and sigillion-format 0.1.0 (readable source).

```
3805b6e3cac756d3abfba9346155012a49464481579eb1e14815a5644f7977df  sigillion-0.1.0-cp310-abi3-win_amd64.whl
a9a5315b33d1e1551030c8e9ff3d6c46e74df9ddec7c8d9f64dfe53f983da19e  sigillion-0.1.0-cp310-abi3-manylinux_2_28_x86_64.whl
66af162007ce2c6e37eaa207a5cc5311714ae2c350dd4f4e3ee675b0e1e9d1ba  sigillion_format-0.1.0-py3-none-any.whl
eb3ab3a1d6f79ae8b9edf5dc37420df4474e493b7144e02566ec46243cb60e3e  sigillion_capture-0.1.0-py3-none-any.whl
```
