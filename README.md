# Telegram Channel Scraper (no login)

This Telegram channel scraper reads the public web preview that Telegram serves for every public channel (t.me/s/channel), pages back through the history and saves one structured row per post. It needs no Telegram account, phone number, bot token or API key, so it suits analysts, researchers, marketers and developers who want channel content as data rather than as a chat.

Each row carries the post text (plain and HTML), date, view count, author signature, forward source, reply link, links, hashtags, mentions, photos, videos, documents, poll question, reactions and a `scrapedAt` timestamp. Download JSON, CSV or Excel, or pull the rows through the Apify API.

**Where it runs:** [https://apify.com/graphphd/telegram-channel-scraper](https://apify.com/graphphd/telegram-channel-scraper) on the Apify platform. **Price:** $1.50 per 1,000 posts, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/telegram-channel-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/telegram-channel-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "channels": [
    "durov",
    "https://t.me/telegram"
  ],
  "maxPostsPerChannel": 100,
  "lastNDays": 30,
  "includeChannelInfo": true,
  "includeMedia": true,
  "maxResults": 200
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `channels` (required) | list | prefilled: `["durov", "telegram"]` | Public channel usernames or t.me links, e.g. durov or https://t.me/durov. |
| `maxPostsPerChannel` | integer | `100` | Newest posts first. 20 posts are loaded per page. |
| `maxResults` | integer | `1000` | Stop after this many posts across all channels. You pay per post saved. |
| `oldestDate` | string |  | Stop at posts older than this ISO date, e.g. 2026-01-01. |
| `lastNDays` | integer | `0` | Stop at posts older than N days. 0 = no limit. |
| `newestDate` | string |  | Skip posts newer than this ISO date, e.g. 2026-06-30, to read a closed period together with oldestDate. |
| `afterMessageId` | integer | `0` | Stop at this post ID and below (the number at the end of a t.me link). |
| `keywords` | list |  | Search each channel for these words or phrases with Telegram's own channel search, one pass per keyword, newest first, until maxPostsPerChannel posts are found. |
| `excludeKeywords` | list |  | Drop posts whose text contains any of these (case-insensitive). |
| `minViews` | integer | `0` | Keep only posts with at least this many views. 0 = all. |
| `onlyWithMedia` | boolean | `false` | Keep only posts that carry a photo, video, document or poll. |
| `includeMedia` | boolean | `true` | Add photo, video, document and poll details to each post. |
| `includeChannelInfo` | boolean | `false` | Also save one row per channel with title, description, photo and subscriber, photo, video, file and link counts (type = channel; counts as one saved row). |
| `onlyNew` | boolean | `false` | Remember the posts you already received and save only the ones not seen before. |
| `stateName` | string |  | Optional. Separate onlyNew memories for different schedules or filter sets, e.g. crypto-news. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Only new rows on every run

Switch on `onlyNew` and give the watch a `stateName`. The Actor remembers what it already delivered under that name and the next run saves only rows it has not seen before, so a daily schedule produces a clean stream of new posts without duplicates. Skipped rows are not charged. The second example input does exactly that:

```json
{
  "channels": [
    "durov",
    "https://t.me/telegram"
  ],
  "maxPostsPerChannel": 100,
  "lastNDays": 30,
  "includeChannelInfo": true,
  "includeMedia": true,
  "maxResults": 200,
  "onlyNew": true,
  "stateName": "my-channels"
}
```

To start over, run with a new `stateName`.

## Output

One row per post. Fields in the sample: `author`, `channel`, `channelSubscribers`, `channelTitle`, `date`, `description`, `documentTitle`, `filesCount`, `forwardedFrom`, `forwardedFromUrl`, `hasMedia`, `hashtags`, `id`, `isForwarded`, `isService`, `linkPreviewUrl`, `links`, `linksCount`, `mediaType`, `mentions`, `photo`, `photos`, `photosCount`, `pollQuestion`, `replyToUrl`, `scrapedAt`, `subscribers`, `text`, `textHtml`, `title`, `totalReactions`, `type`, `url`, `videoDuration`, `videoThumbnails`, `videos`, `videosCount`, `views`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the public web preview Telegram serves for public channels (t.me/s/channel). Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
