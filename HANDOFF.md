# HANDOFF - read this first (updated 2026-12-15)
Repo: adrian001234/upgraded-journey. Wordless 3D snail comedy channel "Tiny Lawn Tales", hero Mimsi.
Stable facts: SHOW_BIBLE.md, PIPELINE.md, CLAUDE.md. This file = what is happening RIGHT NOW.
Other Claude sessions edit this repo in parallel: read live files and run list_commits before trusting any note.

## Owner rules
- Not technical. ONE step at a time, plain words, every link/value/secret name in its own code block, no tables.
- Voice dictation garbles words ("long"/"lawn", "tails"/"Tales", Mimsi as "mismi"). Treat as transcription errors.
- Be proactive. Do the checking yourself with tools; he gets angry when asked to fetch what Claude can read. Never guess: say plainly what cannot be checked.
- EVERYTHING FREE, built on Agnes. Never suggest paid tools or plans.
- Claude cannot write to this repo (403, connector is aliwaziri10). Give the owner the FULL file in a code block plus the edit link https://github.com/adrian001234/upgraded-journey/edit/main/<path>. After he says done, read the live file and check size and last lines. Workflow files go the same way.
- Owner asked for honest disagreement, not agreement.

## State right now (2026-12-15)
- The pipeline workflow had been DISABLED; the owner enabled it on 2026-12-15 and started a run. The run log has NOT been seen yet. First job: read Actions > run-pipeline > Video stage.
- video/generate_video.py was rewritten and committed 2026-12-15 03:10 UTC (19367 bytes, tested only against simulated Agnes replies): all 503 and 429 = Agnes busy, wait 65 s, up to 55 tries, no retry used; model_not_found fails at once; 404 after submit is waited out; 401 and 403 print plain explanations.
- Assembly was rewritten 2026-10-11 (music + sound effects, no narration) and has never run on real clips. Publish is untested for this channel.
- YOUTUBE_READY = false (screenshot 2026-12-15). CHARACTER_REFERENCE_NAME = "Mimsi the snail".
- The owner says the key is in the secret AGNES_API_KEY. Not verified: which Agnes site made it, and whether it works. The log decides: busy messages = key accepted; a 401 message = wrong key or wrong site.
- Not verified: the Supabase test row 'TEST - Mimsi (4 shots)' (id b6ab9697-ae40-4ae0-a3a5-7071708e7f9d) was 'narrated' with 0 clips on 2026-10-11. The Supabase connector is DENIED for Claude: use GitHub only, or ask for a screenshot.
- Cleanup 2026-12-15: reconcile_youtube.py, reconcile_youtube.yml and tracking/setup.sql were stale and were removed by the owner. If any still exists, tell him to delete it.

## Agnes facts (source: github.com/lcy362/agnes-video-generator, MIT, docs/dev/agnes_video_upstream_behavior.md; third party, not Agnes)
- agnes-video-v2.0 was retired 2026-09-25 (Agnes's own notice, see DEBUGGING_METHODOLOGY.md). Never use it. Never use paid agnes-video-2.5 (403 on zero balance). Only agnes-video-2.5-flash is free.
- Busy queue = 503 (with or without a code) or 429. Failed renders come back as HTTP 200 with status 'failed'; Agnes stops a stuck render after about 15 minutes.
- Best retry times (their app's data): 18:30 to 21:30 and 06:30 to 09:30 India time. Worst around 12:30, 14:30, 16:30, 23:30.
- Flash reference mode takes up to 5 images (docs; untested on our key). Keyframe mode cannot carry aspect_ratio.

## Next steps (one at a time)
1. Read the Video stage log with the owner. If Agnes accepts a task, judge the first clip: same snail as the picture.
2. Then build the script stage (none exists in the repo): one video a day at most, 12 to 20 shots, checks in code (no two close-ups in a row, one clear action per shot, every Mimsi shot says "Mimsi the snail" plus her description, durations 4 to 12 s).
3. Then Act 1 of EPISODE_01_SHOTS.md. The 2026-10-11 notes said the owner had not approved the Episode 1 story and shots 26, 37 and 39 held too many actions: ask him.
4. Before YOUTUBE_READY becomes true: fix publish/youtube_upload.py (it uploads public and does not set made-for-kids), check which channel YT_REFRESH_TOKEN belongs to, upload Private first.

## Open risks
- YouTube monetization: inauthentic/mass-produced content rules; review every video by hand.
- Agnes Flash is free for a limited time and may disappear. Name collisions for "Tiny Lawn Tales" and "Mimsi" on YouTube not checked.
