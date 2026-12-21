# amgdonlyone-reels

Posting queue for @amgdonlyone (Instagram) and the Amgd Only One Facebook Page.

- `videos/` holds finished, approved Reels (1080x1920 MP4).
- `queue.json` lists them. Each item has `file`, `caption`, `post_date` (YYYY-MM-DD, US Eastern) and `status` (`queued` or `posted`).
- A daily scheduled task at 6:45 pm Eastern posts the item whose `post_date` is today and whose `status` is `queued`.
