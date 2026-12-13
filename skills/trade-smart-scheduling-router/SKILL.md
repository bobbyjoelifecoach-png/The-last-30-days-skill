---
name: "trade-smart-scheduling-router"
description: "Use whenever Bobby's Trade Smart content needs scheduling, rescheduling, moving or checking: which platform goes through which tool (Buffer, vidIQ, Metricool), free-plan capacity checks, exact tool calls and IDs, and the no-duplicates rules. Overrides the scheduling routes in trade-smart-weekly-package and trade-smart-weekly-content."
---

# Trade Smart scheduling router (set up 13 Dec 2026)

Bobby's instruction (13 Dec 2026): "Everything's going to go through you, Claude." He does not want to schedule content himself. Claude schedules every platform, keeps the free plans from running out, and reports back. This skill decides **where** each piece goes and **how**. The content rules (format, captions, compliance, branded images, Humanizer on Threads) stay in `trade-smart-weekly-package` and `trade-smart-weekly-content`; where those skills name a different scheduler, channel or route, **this skill wins**.

## Why this exists

On 10 Dec 2026 Metricool's free plan (20 published posts a month across all networks) ran out. Every post after that failed silently with "You have reached your Metricool account limit." Facebook, Threads and Instagram went quiet for days before anyone noticed. Never rely on a single free scheduler, and always check capacity before scheduling.

## Routing table (current from 13 Dec 2026)

| Platform | Route | Free limit |
|---|---|---|
| Facebook Page (Trade Smart Education & Coaching) | Buffer via Zapier | 10 queued posts at once |
| Instagram @tradesmartcoaching (Reels, posts, Stories) | Buffer via Zapier | 10 queued posts at once |
| Threads @tradesmartcoaching | Buffer via Zapier | 10 queued posts at once, 1 threaded post per channel |
| YouTube Trade Smart Education (Shorts and long-form) | vidIQ social posting | 3 uploads a day (resets midnight Pacific = 08:00 UK) |
| Overflow / multi-part Threads threads | Metricool | 20 published posts a month across all networks, resets on the 1st |
| TikTok | Not connected anywhere since 13 Dec 2026 | Ask Bobby before reconnecting |

Buffer free plan: 3 channels max, and a lifetime cap of 8 different channel connections ever (reconnects count). Never suggest swapping channels in and out casually. On 13 Dec 2026 YouTube and TikTok were removed from Buffer and Facebook and Threads added. The old rule "Facebook is deliberately NOT in Buffer" is **retired**.

## Before every scheduling run: capacity check

Do this first and show Bobby a one-line summary per channel.

1. **Buffer queues.** For each channel, Zapier `execute_zapier_read_action`, selected_api `BufferCLIAPI`, action `queue`, tool_name `buffer_new_queue_item`, params `{organizationId, channelId}`. Count the items. Free slots = 10 minus count.
2. **vidIQ YouTube uploads left today.** The publish result says how many remain ("N is left today"). Plan at most 3 YouTube uploads per day; spread a big batch over several days of uploading (the publish time can be any future date).
3. **Metricool.** `getScheduledPosts` (brandId 5107642, timezone Europe/London) for this month. Count published posts against the 20 cap, and look for any provider with status `ERROR` and "account limit". Any ERROR or PENDING-past-its-time post means something has failed: report it straight away.
4. **Zapier tasks.** Every Zapier action uses Bobby's monthly task allowance. Batch sensibly and avoid needless re-reads. If Zapier returns a task-limit error, stop and tell him.

If a week's content does not fit (for example 12 Instagram pieces against 10 slots), schedule the earliest 10 and note the rest as "to add as slots free up". Never drop content silently.

## How to schedule: Buffer (Facebook, Instagram, Threads)

Zapier `execute_zapier_write_action`, selected_api `BufferCLIAPI`, action `update`, tool_name `buffer_add_to_queue`.

Common params: `organizationId` `6af784e4d2e143d4f71d8d69`, `method` `schedule`, `channelId`, `attachment` (`no`, `image` or `video`), `text`, and `dynamic_properties`.

| Channel | channelId | dynamic_properties |
|---|---|---|
| Facebook Page | `6b1efee5ce80d47a49a2b7db` | `fb_post_type` (`post`, `facebook_reel`, `facebook_story`), `image` or `video` URL, optional `image_alttext`, `scheduled_at` |
| Instagram | `6af7858362b70b94b021d419` | `ig_post_type` (`reels`, `post`, `story`), `video` or `image` URL, `ig_share_to_feed` `true` for Reels, `scheduling_type` `direct`, `scheduled_at` |
| Threads | `6b055eb38541f09ecb8751a7` | `scheduled_at`, optional `threads_topic` |

- `scheduled_at`: ISO 8601 with offset. UK winter (GMT) is `+00:00` or `Z`; summer (BST, last Sunday of March to last Sunday of October) is `+01:00`.
- Media must be a public URL. Metricool CDN links (`static.metricool.com/planner/...`) and Google Drive links (`https://drive.google.com/uc?export=download&id=<id>`, shared anyone-with-link) both work. Buffer rehosts the file.
- Stories with no caption: send no `text`.
- Threads: 500 characters max per post. The Zapier action posts single posts only; a multi-part thread goes through Metricool (descendants) when there is quota, or is condensed into one post with Bobby's OK.
- Verify each result: `success` true, `status` `buffer`, correct `day` and `due_time`, media present. Record the returned post `id`.
- Delete a queued post: action `code_action_buffercliapi__delete_scheduled_post`, tool_name `buffer_delete_scheduled_post`, params `{post_id}`. Success is `DeletePostSuccess`. Edit caption: `buffer_edit_scheduled_post_text`. Carousels: `buffer_create_carousel_post`.

## How to schedule: YouTube (vidIQ)

YouTube is connected through vidIQ, not Zapier and not Composio (both have no YouTube login). Channel @tradesmarteducationuk, `platformAccountId` `UCeYBltjNivBKhOOTcQT25Eg`.

1. `vidiq_video_upload` with `url` (a public MP4 link) and `title`. Returns `uploadId`.
2. `vidiq_social_post_draft_create`: `media` `[{type: "video", id: uploadId}]`, `text` = the YouTube description, destination `{platform: "YOUTUBE", platformAccountId, title, privacyStatus: "public", categoryId: 27 (Education), publishAt: "<ISO with offset>"}`. Add `tags` for long-form.
3. vidIQ requires Bobby to approve each draft before it books anything. Show all of the week's YouTube drafts together (title, time, description opening) and ask once: "Shall I schedule these?" One yes covers the batch.
4. `vidiq_social_post_publish` with `postId` and `revision`, then `vidiq_social_post_status` until `completed`. The video sits private on YouTube until `publishAt`, then goes public. Record the `postUrl`.
5. To change or cancel before it goes live: `vidiq_social_post_draft_update` with `replaceScheduled` true.

## How to schedule: Metricool (overflow only)

Use only when Buffer has no room, or for a multi-part Threads thread, and only while the month's 20-post allowance has room. `createScheduledPost` with brandId 5107642, timezone Europe/London. Always re-read `getScheduledPosts` afterwards and on the day after, because Metricool fails silently once the cap is hit.

## No duplicates

- Before adding anything, read the target channel's Buffer queue (and Metricool for that week) and skip any piece whose media or caption opening is already queued or already live.
- Bobby sometimes reposts missed content by hand. If a piece is dated in the past, do not reschedule it unless he asks; on 13 Dec 2026 he had already reposted all the missed Threads posts himself.
- When moving a post from one scheduler to another, check the original will not also go out (Metricool posts that failed on the cap stay PENDING and could fire if the plan is upgraded).
- If an add call errors or times out, read the queue before retrying.

## Keep the queues topped up

Buffer only holds 10 per channel, so a long backlog has to be fed in as posts go out. At the end of each run, list anything waiting for a slot with its intended date, and add it on the next run. If Bobby has agreed to a scheduled check (for example Sunday evening), use it to: re-run the capacity check, add waiting posts, and report failures.

## Report back (every run)

1. A table per platform: date, UK time, post (short title), route.
2. Free slots left per Buffer channel, YouTube uploads left today, Metricool posts used this month.
3. Anything that failed, anything waiting for a slot, and anything he has to do by hand.

Keep it short and in plain British English.
