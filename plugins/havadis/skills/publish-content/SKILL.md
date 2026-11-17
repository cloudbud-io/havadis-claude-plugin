---
name: publish-content
description: Use when the user wants to publish or schedule a Havadis post or article to their website, WordPress, IdeaSoft store, LinkedIn or Threads, or to cancel a scheduled post.
---

# Publish with Havadis

Posting goes out on the user's own accounts, so every step is confirmed.

1. Find the brand and the item (`list_brands`, `list_content`,
   `get_content`).
2. Call `list_connected_channels`. It lists the brand's custom website,
   WordPress, IdeaSoft, LinkedIn and Threads accounts with a
   `connectionId`. With none, the user connects one in the Havadis
   dashboard first.
3. Instagram, Pinterest and TikTok posts are visuals: they are published
   from the Havadis dashboard, where the user sees the image or video
   first. Send them there with the item's `dashboardUrl`.
4. Agree on the account, the time and the user's time zone (IANA, for
   example `Europe/Istanbul`). Show the final text. To publish right away,
   schedule a few minutes ahead.
5. On a clear yes, call `schedule_publication`. Report the account and the
   time in the user's own zone.
6. To take a post off before it goes out, call
   `cancel_scheduled_publication`. A post that is already live is removed
   on the platform itself.

`schedule_limit_reached` means too many posts are waiting; cancel some or
let them publish first. Reply in the user's language.
