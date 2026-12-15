# Tiny Lawn Tales Pipeline - architecture (stable facts only)
What is happening now and the next steps: see HANDOFF.md.
Rewritten 2026-12-15 from the live files. Other sessions edit this repo, so re-read the live files before relying on this.

## How it runs
One workflow, .github/workflows/pipeline.yml ("Tiny Lawn Tales Pipeline"): cron at minutes 3, 18, 33 and 48 of every
hour (every 15 minutes), plus the manual "Run workflow" button. Overlapping runs queue (concurrency group
tiny-lawn-tales-pipeline). Timeout 300 minutes. GitHub switches scheduled workflows off after about 60 days without
repo changes; if nothing runs, check that the workflow is enabled.

Each episode is ONE row in the Supabase table video_pipeline, updated in place by every stage. Rows are inserted by
hand at status narrated; there is no script stage in the repo yet.
Status flow: narrated -> video_complete -> video_generated -> published (failed after retries).

## Stages (order inside pipeline.yml)
- Video, video/generate_video.py: takes the oldest narrated row and renders it shot by shot with Agnes
  (agnes-video-2.5-flash, 720P, 16:9, 4 to 12 seconds a shot, 1 request per minute). A shot whose text contains
  CHARACTER_REFERENCE_NAME is rendered from the reference picture CHARACTER_REFERENCE_URL. Saves progress after every
  shot. Sets video_complete.
- Assembly, assembly/assemble.py with sound.py and store.py: takes the oldest video_complete row, makes every clip
  exactly its shot duration, joins them with ffmpeg, adds a music bed and the cartoon sound effects named in each
  shot's "sound" text, uploads the final video, sets video_generated. Agnes's own clip sound is thrown away.
- Publish, publish/youtube_upload.py: takes the oldest video_generated row and uploads it to YouTube. Runs only when
  the repo variable YOUTUBE_READY is true.

Other workflows: make_character_sheet.yml (manual button, makes the reference picture) and agnes-test.yml (manual,
tests the Agnes key).

## Repo settings used by pipeline.yml
- Secrets: AGNES_API_KEY, SUPABASE_URL, SUPABASE_ANON_KEY, YT_CLIENT_ID, YT_CLIENT_SECRET, YT_REFRESH_TOKEN
- Variables: CHARACTER_REFERENCE_URL, CHARACTER_REFERENCE_NAME, YOUTUBE_READY (keep false until the channel is ready)

## Rules that keep it working
- Video, assembly and publish must agree on shot_list, shot_durations, video_urls, retry_count and the status
  values. Read the neighbouring stage before editing one.
- A content-policy rejection fails the row: reword that shot and set the status back to narrated.
- Agnes busy (HTTP 503 with or without a code, or 429): the video stage waits 65 seconds and tries again, up to 55 times
  in one run. If Agnes is still busy it stops and leaves the row narrated WITHOUT using up a retry; the next run tries
  again. A 503 that says model_not_found is a real failure (the model was removed) and stops at once.
- Right after a task is created Agnes may answer 404 for a while; the script waits (up to 25 minutes per shot).
- Other errors use the normal retries (3 per shot across runs, then the row is marked failed).
- At the start of every run, saved clip links are checked. A dead link means that clip is thrown away and rendered again.

## Known risks
- Free Supabase projects pause. A paused project makes SUPABASE_URL fail with "Name or service not known".
- Old rows with status narrated get rendered and spend credits. Check the table before inserting.
- The video_clips bucket keeps every clip; cleanup is not built. The character picture also lives in Supabase
  Storage (link in CHARACTER_REFERENCE_URL): never delete it.
- publish/youtube_upload.py uploads as public and does not set "made for kids". Fix both before YOUTUBE_READY is true.
