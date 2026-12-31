# FrameConform v0.1.0

Read-only editorial range validation against an explicit source-media manifest. FrameConform identifies unmapped reels, ambiguous bindings, missing source files, out-of-range source intervals, timing mismatches, gaps and overlaps. It does **not** import or conform a DaVinci Resolve/Premiere/other NLE timeline, relink clips, modify any timeline or media, or guess missing source relationships.

## Quick start

Python 3.10+, no additional runtime packages. Run from the extracted source directory:

```sh
python -m frameconform --version
python -m frameconform cut.edl sources.json --fps 25
python -m frameconform timeline.json sources.csv --json report.json --csv report.csv
python -m frameconform timeline.csv sources.json --fps 24000/1001 --record-start 01:00:00:00 --record-end 01:00:06:00
```

Windows:

```powershell
py -m frameconform "D:\Edit\cut.edl" "D:\Edit\sources.json" --fps 25 --json "D:\Reports\conform.json"
```

JSON printed to stdout on completed audits, optional JSON/CSV files are no-clobber (existing output refused), parent folders must exist. Exit 0 means no detected issues from the declared data; 2 means review needed or unsupported frame mode, rate/effect etc.; 1 means invalid input/I/O; 130 interruption. An unsupported global manifest/rate can stop the command with an explicit stderr diagnostic before a report exists.

## Manifest v1

```json
{
  "version": 1,
  "media": [
    {"id":"C0001", "reel":"A001", "fps":"25",
     "start_tc":"00:10:00:00", "frame_count":250,
     "path":"media/C0001.mov"}
  ]
}
```

Or CSV with header `id,reel,fps,start_tc,frame_count,path`. Path is optional; missing or inaccessible paths are reported. Relative paths are anchored to the manifest directory and cannot use parent traversal; explicit absolute local paths supported for the running platform. Network/URI paths, symlinks and reparse points are not verified. File existence is checked, not source decoding or timecode metadata: the manifest must be accurately prepared separately. Frame count is a positive number of native frames. Media start_tc is inclusive, end is start + frame_count exclusive.

IDs must be unique. Reels are exact case-sensitive strings; multiple records sharing a reel are permitted but an event without explicit ID then receives ambiguous_reel. No selection from filenames, clip comments, approximate lengths, or aliases. CSV/JSON event media_id can disambiguate only if its reel agrees.

## Timeline v1

### CMX3600 EDL (simple cuts)

```text
TITLE: SAMPLE
FCM: NON-DROP FRAME
001 A001 V C 00:10:01:00 00:10:03:00 01:00:00:00 01:00:02:00
002 A001 V C 00:10:04:00 00:10:06:00 01:00:02:00 01:00:04:00
```

CMX event columns: event id, exact reel, standalone track, C, source in/out, record in/out. V and A map to V1 and A1 respectively; Vn/An standalone track labels supported. Comments/title ignored, not used for binding. If FCM declaration is absent, explicit `--non-drop` can confirm NDF; otherwise frame mappings are blocked. If FCM specifies DROP or another unsupported mode, `--non-drop` cannot override it.

Dissolves, wipes, black/generator reels without manifest binding, M2/motion effects, split edits, combined audio/video track codes, and unrecognized instructions are not supported. They never earn a validated outcome. CMX mixed-rate edits, nested timelines, speed ramps, effects, and transitions require a richer conform model.

### JSON timeline

```json
{
  "version":1, "fps":"25", "drop_frame":false,
  "record_start":"01:00:00:00", "record_end":"01:00:02:00",
  "events":[
    {"event_id":"001", "track":"V1", "reel":"A001", "media_id":"C0001",
     "source_in":"00:10:01:00", "source_out":"00:10:03:00",
     "record_in":"01:00:00:00", "record_out":"01:00:02:00", "transition":"C"}
  ]
}
```

CSV header: `event_id,track,reel,media_id,source_in,source_out,record_in,record_out,transition`; media_id and transition optional (cut default). The explicit track name is used independently for continuity. JSON record_start/record_end are optional; CLI bounds may be provided when absent. Non-cut transitions, retime/speed fields other than unit/no retime, unknown event or timeline fields, and drop-frame are unsupported rather than inferred.

## Exact rate and timing model

Supported exact rates: integer 1–60; 24000/1001, 30000/1001, 60000/1001. Use rational notation, not rounded 23.976 or 29.97. HH:MM:SS:FF labels are **non-drop** at nominal frame base 24, 30 or 60 for those fractional rates; elapsed seconds computed exactly by dividing frame count by actual rational rate. For example, NDF 00:01:00:00 at 30000/1001 is 1800 frames = 3003/50 seconds, not exactly 60 seconds. All source/record OUTs are exclusive. Source offset = source TC frame minus manifest start TC frame; [0,frame_count) is the native source interval. Exact duration mismatch is reported; no rounding or retime inferred. Mixed native/editorial rates are explicitly unsupported even if elapsed duration matches.

No drop-frame, semicolon timecode, sub-frame, field-rate, >60 fps, 24-hour rollover/wrap, or non-integer frame duration handling. Missing/unsupported frame mode blocks timing interpretation. Zero or reversed intervals are errors. Source and record frames remain distinct.

## Result scope

Per-event issues plus track-level gaps/overlaps. Continuity candidates are computed among parseable record intervals separately on each track, not across independent tracks; leading/trailing gaps require explicit record bounds. A gap/overlap might be intentional creative editing; it is reported for review. Unsupported/unparsed edits can make candidate topology incomplete. Missing declared source file is an error; absent/unverifiable path is a warning because file presence is not established. Presence does not prove that actual codec, frame count, rate or timecode agree with the manifest. FrameConform does not decode or compare source frames, write NLE projects or place footage. No visual QC.

File writes are new-path only, hard-link publication where supported with exclusive-write fallback; abrupt interruption may leave a partial report. No network or destructive actions. CSV guards formula-like text; JSON preserves raw values.

## Tests and status

```sh
python -m unittest discover -s tests -v
```

EDL/JSON/CSV fixtures, exact timecode arithmetic, ambiguity/binding/range checks, gap/overlap detection, unsupported instructions and no-clobber. Optional real synthetic FFmpeg clip fixture (when FFmpeg available). Hosted Windows/Linux CI configured; local tests only do not certify native Windows/macOS or actual production EDLs. Functional CLI initial release, no GUI/installer.

Copyright retained by project owner; no redistribution license is granted by repository visibility.
