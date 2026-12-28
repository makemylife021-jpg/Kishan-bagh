# Kishan-bagh — Instagram Reel Autopilot 🎬

Write a reel script once, and this repo **renders the video and posts it to Instagram every day on its own**,
using only free tools (Edge text-to-speech, Pexels stock footage, ffmpeg, GitHub Actions).

> Made by **Kishan Bagh** — Raipur, India.

---

## ⚡ Quick start (Hinglish)

1. **Script likho** – Claude ko bolo: *"Make 7 reels about organic farming tips in Hindi"*. Woh scripts
   `content/queue/` folder mein JSON files ke roop mein save kar dega.
2. **Secrets daalo** – GitHub repo → **Settings → Secrets and variables → Actions** mein `IG_USER_ID`,
   `IG_ACCESS_TOKEN` (aur chaho toh `PEXELS_API_KEY`) add karo.
3. **Test karo** – **Actions** tab → *Instagram Reel Autopilot* → **Run workflow**.
4. **Bas!** Uske baad roz shaam **5:47 PM (IST)** par queue ki agli reel apne aap ban kar Instagram par post ho jayegi.

---

## How it works

```
content/queue/*.json  ──►  make_video.py  ──►  1080×1920 MP4  ──►  media branch  ──►  Instagram Graph API
   (your scripts)         (voice + footage      (reel)          (public URL)          (posted as a Reel)
                           + captions)
```

1. **Write** – Claude (via the `instagram-video-autopilot` skill in `.claude/skills/`) writes reel scripts into `content/queue/`.
2. **Render** – `instagram_autopilot/make_video.py` turns each script into a vertical reel: free Microsoft Edge TTS
   voice-over, Pexels stock footage (or animated gradients if no key), and big burned-in captions.
3. **Post** – a GitHub Actions workflow runs daily, renders the oldest script in the queue, hosts the MP4 on the
   `media` branch, publishes it with the official Instagram Graph API, then moves the script to `content/posted/`.

## Project structure

```
.
├── .claude/skills/instagram-video-autopilot/   # Claude skill that writes reel scripts
├── .github/workflows/instagram-autopilot.yml   # daily render + publish job
├── content/
│   ├── queue/       # scripts waiting to be posted (oldest first)
│   └── posted/      # scripts already posted
└── instagram_autopilot/
    ├── autopilot.py           # queue runner: render / publish / done / status
    ├── make_video.py          # builds the reel (TTS, footage, captions)
    ├── publish_instagram.py   # Instagram Graph API upload
    └── requirements.txt
```

## Script format

Each reel is one JSON file in `content/queue/` (files are posted in name order, e.g. `001-…`, `002-…`):

```json
{
  "title": "3 morning habits that change your day",
  "voice": "en-US-AndrewNeural",
  "scenes": [
    {"text": "Three morning habits that will change your whole day.", "keywords": "sunrise"},
    {"text": "One. Drink a glass of water before you touch your phone.", "keywords": "glass of water"}
  ],
  "caption": "Small mornings, big days. Which habit will you try tomorrow?",
  "hashtags": ["#morningroutine", "#habits", "#reels"]
}
```

- `voice` – any Edge TTS voice (e.g. `hi-IN-MadhurNeural` or `hi-IN-SwaraNeural` for Hindi).
- `scenes[].text` – spoken line, also shown as captions.
- `scenes[].keywords` – what stock footage to search on Pexels for that scene.

## 🔍 Reverse engineer any post

Kisi bhi viral reel ya post ka structure samjho aur usi format mein **apni original reel** banao.

1. **Post share karo** – reel ka link, screenshot, ya caption + spoken text Claude ko do.
2. **Breakdown maango** – *"Reverse engineer this reel: hook, structure, pacing, caption style, hashtags"*.
   Claude yeh nikalega:
   - **Hook** – pehle 1–3 second mein kya bola/dikhaya jo scroll rukwata hai
   - **Structure** – scenes ka order (problem → tips → result → CTA)
   - **Pacing** – kitne scenes, har scene kitna lamba
   - **Caption & hashtags** – kis type ke words aur tags use hue
   - **CTA** – end mein follow/comment/share kaise maanga
3. **Apni script banwao** – *"Isi format mein mere topic `<topic>` par 3 reels banao, Hindi voice mein"*.
   Claude naye words aur apne topic ke saath JSON scripts `content/queue/` mein save kar dega.
4. **Autopilot** baaki kaam karega – render + daily post.

> ⚠️ Sirf **format aur structure** copy karo, kisi ka content, voice-over, video clips ya caption word-for-word nahi.
> Har reel aapke apne words mein honi chahiye.

**Example prompt:**

```
Reverse engineer this reel: <link or pasted caption/transcript>
Then write 5 reels in the same structure about "restaurant marketing tips",
voice hi-IN-MadhurNeural, and save them to content/queue/.
```

## One-time setup

1. Make your Instagram a **Business or Creator** account and link it to a Facebook Page.
2. In [Meta for Developers](https://developers.facebook.com/) create an app, add *Instagram Graph API*, and generate a
   **long-lived access token** with `instagram_basic` and `instagram_content_publish`. Note your Instagram **user id**.
3. Add the secrets below under **Settings → Secrets and variables → Actions**.
4. Keep the repo **public** so Instagram can download the video from the `media` branch
   (or change the hosting step in the workflow to S3 / Cloudflare R2 / any public host).
5. Actions tab → *Instagram Reel Autopilot* → **Run workflow** to test.

### Settings

| Name | Required | What it does |
|------|----------|--------------|
| `IG_USER_ID` | ✅ | Your Instagram business/creator user id |
| `IG_ACCESS_TOKEN` | ✅ | Long-lived Graph API token |
| `PEXELS_API_KEY` | optional | Free key from <https://www.pexels.com/api/> for stock footage |
| `REEL_MUSIC` | optional | Path to a background music file |
| `REEL_FONT` | optional | Path to a custom caption font |
| `IG_GRAPH_URL` | optional | Graph API base URL (default `https://graph.facebook.com/v21.0`) |

**Posting time:** change the `cron` line in `.github/workflows/instagram-autopilot.yml`
(default `17 12 * * *` = 12:17 UTC = 5:47 PM IST).

## Run locally

```bash
pip install -r instagram_autopilot/requirements.txt   # also install ffmpeg
python -m instagram_autopilot.make_video content/queue/001-morning-habits.json -o out/

python -m instagram_autopilot.autopilot status        # how many reels are left in the queue
```

## Troubleshooting

- **"queue is empty"** – add more JSON scripts to `content/queue/`.
- **Publish fails / token error** – the access token has expired; generate a new long-lived token and update the secret.
- **Instagram can't fetch the video** – make sure the repo is public and the `media` branch exists.
- **Plain gradient backgrounds instead of footage** – add `PEXELS_API_KEY`.
