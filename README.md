<div align="center">

# TikTok Workflow Automation — Auto Script

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://zaida03-droid.github.io/tiktok-automation-automation/)

[![powershell-7](https://img.shields.io/badge/powershell--7-installer-ec4899?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-success-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

This script automates TikTok,,, and scheduled posting through the TikTok API for efficient. It handles the repetitive parts of maintaining an active presence, so you can focus on strategy instead of manual posting. Each function is exposed as a clear, scriptable entry point that fits into existing workflows without extra overhead.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## What it does

This script takes the repetitive parts of running a TikTok account and turns them into a scheduled, API-driven workflow. It wraps the TikTok API in a straightforward automation layer, so you can queue uploads, schedule posts, and handle engagement without babysitting the app.

**Core operations:**

- **Video posting** — Push uploads to TikTok programmatically, either one-off or as part of a batch. Set the caption, hashtags, and privacy level in code, then let the script handle the rest.
- **Scheduled publishing** — Define a posting cadence and let the script release content on your timeline. Useful when you want consistent output without being online at the right moment.
- **** — Read incoming comments and respond based on configurable rules. Keeps conversations moving on high-traffic posts.
- **** — Apply likes to videos matching your criteria so activity stays visible on the accounts and communities you care about.
- **API integration** — All operations run through TikTok's API endpoints, meaning the script follows the same request paths as the official clients rather than screen-scraping workarounds.

**What that looks like in practice:** you drop your credentials and content path into the config, set a schedule, and run the script. It authenticates, works through its task queue, and logs what it did. No manual tapping through the app, no copy-pasting captions between windows. If you already script other platforms, the layout will feel familiar — config file in, task list out, logs to check.

**What it won't do:** it doesn't bypass rate limits, doesn't generate content for you, and won't touch anything beyond the API surface described above. The automation is only as reliable as the API responses it gets back, so expect to monitor logs the first few runs and tune your scheduling intervals accordingly.

## Configuration

The script reads its settings from a single `config.yaml` file at the project root. Tune the values below to match your account and workflow — defaults are sane but conservative.

```yaml
api:
access_token: "YOUR_TOKEN" # TikTok API credential
refresh_interval: 3600 # seconds between token refreshes
rate_limit_per_minute: 30 # stay under platform throttling thresholds

upload:
video_dir: "./videos" # source folder for scheduled uploads
default_privacy: "public" # public | friends | private
caption_suffix: "" # appended to every caption
max_file_size_mb: 500

engagement:
auto_like: true # like videos from configured targets
comment_reply: true # respond to comments on your posts
reply_delay_seconds: [5, 15] # randomized delay range to keep pacing natural

schedule:
timezone: "UTC"
posting_windows:
- "09:00-11:00"
- "18:00-21:00"
max_posts_per_day: 3
```

**Key points:**

- Keep `access_token` out of version control. Use an environment variable reference (`${TIKTOK_TOKEN}`) if your loader supports interpolation.
- `rate_limit_per_minute` is the first knob to lower if you see throttled responses; raise it only after confirming stable runs.
- `reply_delay_seconds` accepts a two-value range and picks a random delay per action — this keeps automated engagement pacing consistent with normal usage.
- `posting_windows` accepts multiple ranges; the scheduler picks the earliest available slot within each window.
- Set `auto_like` and `comment_reply` to `false` when running dry tests to avoid touching live data.

Run `script validate-config` after editing to catch typos before a scheduled run.

## Examples

Set up a config file once, then drive every task from the command line. The examples below assume `config.yaml` sits in the working directory and holds your API credentials and posting defaults.

### Queue a single video

Point the script at a file and let it handle the upload:

```
python tiktok_automation.py upload file./clips/launch-teaser.mp4 caption "Launch day is here" tags product,teaser
```

The script reads upload settings from your config, pushes the video through the API, and prints the resulting post ID so you can track it downstream.

### Schedule a batch for the week

Drop a folder of clips and a CSV of captions, then run a batch job:

```
python tiktok_automation.py schedule source./clips/week-12 captions./captions.csv start "-03-02 09:00" interval 24h
```

Each row in the CSV maps to one file. The script validates the pairing up front and refuses to queue anything with a missing caption or unsupported format, so you find problems before they hit the API.

### Auto-like a hashtag feed

Pull recent posts for a hashtag and like them within a rate limit you control:

```
python tiktok_automation.py autolike hashtag creatorlife max 40 delay 45s
```

`-delay` enforces spacing between actions. Keep it generous; the script respects whatever value you set and will not exceed it.

### Reply to new comments

Watch a recent post and respond to comments matching a keyword:

```
python tiktok_automation.py comments post-id 7412345678901234567 match "where to buy" reply "Link in bio — thanks for watching!"
```

Run it as a one-shot job or wire it into a cron entry. Matching is case-insensitive by default; add `-exact` if you need strict comparison.

### Dry run before anything goes live

Every subcommand accepts `-dry-run`. It loads your config, resolves the target files or posts, and prints the planned actions without calling the API:

```
python tiktok_automation.py upload file./clips/test.mp4 caption "draft" dry-run
```

Use this after editing `config.yaml` to confirm credentials, paths, and defaults resolve the way you expect.

### Logging and exit codes

Add `-verbose` for per-request logging, or `-log./run.log` to write to a file. The script exits `0` on success, `1` on configuration errors, and `2` on API failures — so a wrapping shell script can branch on the result without parsing output.

## FAQ

**Is it open to use?**
Yes — the script is openly accessible. You can grab it, run it, and tweak it to fit your workflow without paying for a license. If you extend it, consider sharing the improvement back so others benefit too.

**Which Python version do I need?**
Python 3.9 or newer. The script uses f-strings and a few standard library modules that assume modern syntax. If you're on an older interpreter, expect syntax errors before anything else happens.

**Do I need my own API credentials?**
Yes. The automation talks to the TikTok API on your behalf, so you'll need to supply your own tokens or keys in the configuration file. Never commit those credentials — keep them in a local file that isn't tracked.

**Where do I set the schedule for video postings?**
Open the configuration file and look for the scheduling block. Times are read as local timestamps; if you're running the script on a server, make sure the system clock is set to the timezone you actually want posts to land in.

**The script uploads but the video never appears. What's wrong?**
Most of the time it's one of three things: expired credentials, a file format the API rejects, or a rate limit you've quietly hit. Check the log output first — it usually names the exact failure. If it's a rate limit, back off and retry later rather than hammering the endpoint.

**Can I run it on a schedule without keeping my machine awake?**
Yes, but you'll need a task scheduler or a cron entry on a always-on machine. The script itself doesn't daemonize. Point your scheduler at the main entry file with the correct working directory, otherwise relative paths in the config will break.

**Why does stop after a while?**
The API applies its own throttling. The script respects basic backoff, but if you set aggressive intervals in the config you'll get cut off. Loosen the timing values and rerun — steady, modest activity is more reliable than bursts.

**Does it work with multiple accounts?**
You can run separate config profiles per account, each with its own credentials. Don't try to swap tokens mid-run; spin up a separate process instead. That keeps state isolated and makes failures easier to trace.

**How do I report a bug or request a feature?**
Open an issue on the repository with the version you're running, the relevant config (credentials redacted), and the log excerpt around the failure. Reproducible reports get fixed faster than descriptions of symptoms.

## Disclaimer

This automation script is provided for educational and personal productivity purposes only. It is intended to streamline repetitive account operations through the TikTok API, and you are responsible for how you deploy it.

Run this script only against accounts you own or are explicitly authorized to manage. Automating interactions such as uploads, comments, and likes can conflict with platform rules if misused. Review TikTok's current terms and API policies before running any workflow, and adjust your configuration accordingly.

This project ships with no guarantee of platform approval, uninterrupted API access, or account safety. Rate limits, endpoint changes, and policy updates can break functionality at any time; expect to maintain and modify the script yourself.

Use conservative settings. Aggressive scheduling or bulk interaction can trigger platform enforcement, including throttling or account restrictions. Start small, test on a secondary account, and monitor results before scaling.

The authors and contributors accept no liability for account suspension, data loss, or any other damage arising from use of this script. You assume full responsibility for compliance, credentials, and the outcomes of every automated action you run.