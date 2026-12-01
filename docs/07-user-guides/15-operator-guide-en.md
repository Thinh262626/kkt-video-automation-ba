# Operator Guide

For whoever produces and publishes episodes (the Channel Owner or an AI agent acting for them). Commands are for Windows PowerShell on the production PC.

## 1. Set up once

1. Unzip the studio folder to a drive with space, for example `D:\T-PRODUCTION\tproduction-studio`.
2. Run the installer: `powershell -ExecutionPolicy Bypass -File .\cai-dat-windows.ps1`. It installs Python 3.12, ffmpeg and Git if missing, the Python libraries and Chromium, then downloads the voice, the speech-recognition model and the sound-effect library (about 500 MB).
3. Check: `.\dung-tap.ps1 -BoGiong` rebuilds Episode 1 with approved voices into `xuat-ban\`.

## 2. Produce an episode (UC-01)

| Step | Action | Command or place |
|---|---|---|
| 1 | Write the script: scenes, then lines of (role, subtitle, pronunciation text). Use `|` for a breath pause. Put the source in the header and mark dramatised lines | `epN\script.py` |
| 2 | New role? Generate three candidates and approve one (UC-02) | approval page, `choice.json` |
| 3 | Full build | `.\dung-tap.ps1` |
| 4 | Read the summary: mean WER, lines above 12 %, page errors | console |
| 5 | Fix a mispronounced line: edit its pronunciation text and rebuild that line only | `voices.py <lineId>` |
| 6 | Preview frames before the long render | `render.py sheet 10,60,150 check.png` |
| 7 | Picture-only change | `.\dung-tap.ps1 -BoGiong` |
| 8 | Complete the standards checklist (maps with Hoàng Sa and Trường Sa, costumes, citations) | episode notes |
| 9 | Owner approval | review page |
| 10 | Write the publishing package for each part | caption note per episode |

## 3. Publish (today: manual; from 2.0: automatic)

**Today**
1. Check each part is ≤ 2:58. If not, cut a chapter card or the end screen.
2. Upload to YouTube as a Short; paste title, description (with the voice attribution line), tags; pin the comment.
3. Upload the same part to TikTok with the same caption.
4. Write the date and both links in the episode note so the next person knows what is live.

**From release 2.0**
1. Add the parts to the calendar.
2. The publisher uploads YouTube parts as private or scheduled and sends TikTok drafts.
3. Release the YouTube part (or let the schedule fire); open TikTok and post the draft.

## 4. Read the weekly report (from 2.1)

Every Monday: cadence against target, best and worst part with their opening lines, alerts. Pick one change for the coming week and log it in the growth plan.

## 5. Rules that never change

- No background music in the export; add music in the platform app.
- Every description carries the voice attribution: *Giọng đọc tổng hợp từ bộ dữ liệu VAIS-1000 (CC BY 4.0).*
- Never put an API key or token in the studio folder or any repository.
- The Channel Owner approves every episode before upload.

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A name is read wrongly | TTS spelling rules | Spell it phonetically in the pronunciation text; keep the subtitle correct |
| Build stops with a page error | Scene code error | Read the first error in the summary, fix the scene, rerun with `-BoGiong` |
| Upload shows as a regular video, not a Short | Part longer than 3:00 | Re-cut to ≤ 2:58 and upload again; delete the long version |
| Report shows "missing" for a platform | Token expired | Re-authorise the app; the next daily run fills in |
