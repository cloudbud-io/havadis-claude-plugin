# Changelog

## 1.2.2 (2026-12-28)

- The skills and the README explain `plan_required`: the account has no
  active plan, so Claude points to the Havadis dashboard instead of retrying.
- In the trial only the first website is analysed for free.
- The skills no longer name content types and channels Havadis has dropped.

## 1.2.1 (2026-12-14)

- The README and the listing description say that Havadis, not Claude,
  writes the content, with a Google Gemini model by default, and who runs
  it.

## 1.2.0 (2026-11-19)

- `/havadis:start` shows the brands and credits a connection reaches and
  example requests written for the user's own brand.
- `/havadis:brand` sets up or analyses a brand, and `/havadis:schedule`
  schedules or cancels a post.

## 1.1.0 (2026-11-19)

- create-content reads each generated item's id from the job's `platforms`.
- Documentation points to https://gethavadis.co/developers/claude.
- Support goes to hello@cloudbud.co.

## 1.0.0 (2026-11-17)

- First release: the Havadis connector, five skills (create-content,
  find-topics, set-up-brand, publish-content, review-performance) and three
  commands (`/havadis:write`, `/havadis:topics`, `/havadis:report`).
