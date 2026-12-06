# Projects and formats

## 1. Three formats, three jobs

| | `.ustx` | `.vvproj` | `.vvmproj` (ours) |
|---|---|---|---|
| Belongs to | OpenUtau / UTAU world | VOICEVOX editor | This app |
| Contents | Singing tracks (notes, lyrics, pitch, multi-track) | Talk (`talk`) or song (`song`) | Everything: multi-track, audio tracks, pitch, **volume**, **vibrato**, bindings |
| Dynamics curve | ❌ | ❌ | ✅ |
| Vibrato (depth/rate/delay) | ⚠️ different semantics | ❌ | ✅ |
| Audio tracks | ❌ | ❌ | ✅ (metadata only) |
| Usable elsewhere | ✅ OpenUtau | ✅ VOICEVOX editor | ❌ this app only |

Rule of thumb: **work in `.vvmproj`, deliver as `.ustx` / `.vvproj`** — and the app warns when expression would
be lost.

## 2. One entry, auto-detected

The sing screen's first menu item, "Open file… (auto-detect)", accepts `.ustx` / `.ust` / `.vvproj` / `.vvmproj`.

The decision is made on **content** (extensions are only a fallback, because they get renamed):

| Evidence | Result |
|---|---|
| `format: "voicevox-mobile-project"` | `.vvmproj` |
| Starts with `ustxVersion:` (YAML) | `.ustx` |
| Contains `[#VERSION]` / `[#SETTING]` | `.ust` |
| JSON with `talk` / `song` / `audioItems` | `.vvproj`, then talk vs song |

## 3. A `.vvproj` says whether it's talk or song

The VOICEVOX editor puts **two different projects behind one extension**, differing only in a top-level `talk`
or `song`. This app decides like this:

1. count readable texts in `talk.audioItems` (blank ones don't count, matching the import skip rule);
2. count notes across all tracks in `song.tracks`;
3. whichever has content wins; **if both do, the heavier side wins**, and the UI says so
   ("both present: talk N / song M notes");
4. both empty (editor saved a blank project): `song` present → song, otherwise talk.

A wrong guess is harmless: the sing screen hands a talk project's file to the talk screen, and vice versa. Each
side imports **after** its singer/voicebank list is ready — a second early and every track has no singer, which
exports as silence.

## 4. Bindings: a `.vvmproj` remembers the shells it handed out

The project has a `links` section:

```json
"links": {
  "ustx":   { "name": "song.ustx",   "uri": "content://..." },
  "vvproj": { "name": "song.vvproj", "uri": "content://..." }
}
```

- After a successful `.ustx` / `.vvproj` export, that file is remembered (name + URI, with a persistent write
  grant requested).
- The menu then offers **"Sync to song.ustx"**: one tap writes straight back — no picker, and no pile of
  `song-20261206-2311.ustx`, `song-20261206-2345.ustx`.
- If the file is gone or the grant was revoked, it won't pretend: the binding is cleared and you're told to pick
  a new path.
- Bindings live only in `.vvmproj`. **The bytes written to `.ustx` / `.vvproj` are identical to a build without
  bindings** — invisible and harmless to other editors.

## 5. What `.vvmproj` looks like

Plain JSON text, commit-able and hand-editable:

```json
{
  "format": "voicevox-mobile-project",
  "version": 1,
  "generator": "VOICEVOX Mobile 0.29.0",
  "savedAt": "2026-12-06T23:50:00+08:00",
  "title": "夜に駆ける",
  "tempo": 132.0, "tpq": 480, "activeTrack": 0,
  "tracks": [
    {
      "name": "ミク", "kind": "sing", "singer": 6000,
      "mute": false, "solo": false, "gainDb": 0.0, "pan": 0.0,
      "notes": [
        { "position": 0, "duration": 480, "tone": 60, "lyric": "ら" },
        { "position": 480, "duration": 960, "tone": 62, "lyric": "ー",
          "vibrato": { "depth": 0.4, "rate": 5.8, "delay": 0.25 } }
      ],
      "pitch":  [ { "position": 0, "semitone": 0.0 } ],
      "volume": [ { "position": 480, "gain": 1.35 } ]
    },
    { "name": "Backing", "kind": "audio",
      "audio": { "file": "voice.wav", "path": "...", "seconds": 12.3, "peaks": [0.1, 0.5] } }
  ]
}
```

Three design constraints:

1. **Ignore unknown fields, default missing ones** — old builds open new files, new builds read old files.
2. **No derived data**: a hold is stored as `lyric: "＋"`, not pre-merged (merging is a render-time concern).
3. **Audio tracks are metadata only**: name, length, peaks, path. No embedded audio, or a few hundred KB becomes
   tens of MB and can't be diffed.

## 7. Opening straight from a file manager (0.30.0)

You don't have to go through the in-app picker:

- **Tap the file in a file manager** → "open with" → VOICEVOX Mobile;
- **Tap it in the download-complete notification** → same;
- Open a project received in a chat app → "open with" → this app.

It always lands on the right screen: talk projects on the talk screen, singing ones (`.ustx` / `.ust` /
`.vvmproj` included) on the sing screen. The decision reads the **content**, not the extension — renaming
`song.ustx` to `song.vvproj` still routes correctly (content wins; the extension is only the fallback when the
content can't be read).

Nothing is "imported into the app": the file stays where it is on your storage. Close the app and it's gone from
the screen — open it again from "Open file…" or from here. To keep it, save a `.vvmproj` from the sing screen.

**Don't see this app in the list?** Three cases:

1. That file manager only sends `ACTION_SEND` (share) and not `ACTION_VIEW` — this app registers no share entry
   (it would then show up in every share sheet), so open the file from the system Files/Downloads app instead;
2. The file has no extension (some downloaders strip it);
3. The extension was changed (e.g. `.vvproj.txt`) and the suffix no longer matches.

In all three the in-app "Open file… (auto-detect)" still works — that path ignores extensions.

## 6. Moving between devices

- Audio tracks point at **local cache files**. On another phone those don't exist, so the track is skipped with
  "N audio tracks skipped: file missing" — singing tracks still open.
- `uri` in bindings is a SAF grant; it dies when you change device or move the file, and the app asks for a new path.
- To take a backing track along, copy the audio file and import it again.
