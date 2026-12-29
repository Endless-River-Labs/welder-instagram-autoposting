---
name: post-to-instagram
description: Publish an approved Reel, photo, carousel or Story to Instagram through Welder with the right cover, tags and caption.
---

Start with `get_context` and find the Instagram account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

Every Instagram post needs a photo or video. Welder picks the format from the files: one video is a Reel, one photo is a photo post, several files are a carousel. A Story is never assumed: set `options.instagram.kind` to `story`.

- Reel: 3 seconds to 15 minutes, up to 300 MB, vertical 9:16. Cover: `cover_media_id` for an uploaded image or `thumb_offset_ms` for a frame.
- Photo and carousel: up to 10 files, photos and videos together. JPEG, PNG and WebP work. Photos outside 4:5 to 1.91:1 get borders instead of a crop; the first file sets the shape of a carousel.
- Story: one photo, or one video of up to 60 seconds and 100 MB, on a Business account. A Story shows no caption, so put the text in the picture.
- Caption: up to 2,200 characters. The first line shows in the feed before "more", so make it say something.

Use these options when the person wants them: up to 3 `collaborators`, `user_tags` (a tag on a photo needs its position), `alt_texts` in file order, `share_to_feed` for Reels. A trial Reel is shown to people who do not follow the account first: set `trial` with `graduation` as `manual` or `performance`. Offer alt text for photos; write it from what is really in the picture.

Reading and answering Instagram comments is not available in Welder. Do not offer it.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
