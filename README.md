# Manual Subtitles for YouTube

A small Chrome extension that shows subtitles on YouTube only when they were made by a human, and always plays a video's original audio.

- If a video has human-made **English** subtitles, they are turned on automatically.
- If a video only has auto-generated subtitles (or subtitles in other languages, or none), subtitles stay **off**.
- If a video has several audio tracks, the **original** one is played, never a dubbed one (neither YouTube's AI auto-dubbing nor dubs uploaded by the creator).

YouTube itself only remembers "subtitles on" or "subtitles off". With "on" you get auto-generated and auto-translated subtitles on every video that lacks real ones; with "off" you miss the real ones. This extension makes the choice per video instead.

## Install

The extension is not in the Chrome Web Store; you load it from a folder.

1. Get the files onto your computer, in a folder that will stay where it is (Chrome reads the extension from that folder every time it starts):
   - `git clone https://github.com/aheidelbach/youtube-subtitles.git`, or
   - **Code → Download ZIP** on GitHub, then unzip.
2. Open `chrome://extensions` in Chrome.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the folder that contains `manifest.json`.
5. Reload any YouTube tabs that were already open.

To update later: `git pull` (or replace the files), then click the reload icon on the extension's card in `chrome://extensions`.

## What to expect

| The video has | Result |
| --- | --- |
| Human-made English subtitles (`en`, `en-US`, `en-GB`, ...) | English subtitles on |
| Only auto-generated subtitles | Subtitles off |
| Human-made subtitles, but not in English | Subtitles off (no auto-translation) |
| No subtitles | Subtitles off |

The rule is applied when a video starts. About four seconds into playback the extension steps back, so you can still change subtitles by hand for that video — for example switch on the auto-generated track when you really need it. Your choice lasts until the next video, where the rule applies again.

### Audio

| The video has | Result |
| --- | --- |
| One audio track | Left alone |
| An original track plus dubbed tracks (AI or creator-made) | Original track |
| Several tracks, but none clearly marked as original | Left alone |

Like subtitles, the audio rule is applied when a video starts, and you can still pick another audio track by hand afterwards for that video.

Ads: subtitles are hidden while an ad plays, unless the ad itself has human-made English subtitles.

Subtitles were tested on the regular watch page in desktop Chrome. The audio rule was tested against simulated player data only, not yet on live YouTube. The same logic is wired up for Shorts and embedded players (`youtube.com` and `youtube-nocookie.com`), but those have not been tested yet.

## Changing the language

Edit the list at the top of [`content.js`](content.js), then reload the extension:

```js
const WANTED_LANGUAGES = ['en'];
```

Languages are tried in order, so `['en', 'sv']` means "English if it exists, otherwise Swedish". A code also matches its regional variants (`en` matches `en-US`, `en-GB`, ...).

## How it works

- [`content.js`](content.js) runs inside the YouTube page (the `MAIN` world), because the player API is only reachable from there.
- When a video loads or starts playing, it reads the video's caption tracks from the player. Auto-generated tracks are marked by YouTube as kind `asr`.
- It then either selects the human-made track or switches captions off, using the player's own `setOption('captions', 'track', ...)` call. It also listens for the player's `captionschanged` event, so when YouTube switches on an auto-generated track by itself, it is switched off again within a fraction of a second.
- For audio, it reads the video's audio formats from the same player data. YouTube tags each one with an `acont` value (`original`, `dubbed`, `dubbed-auto`, ...) that does not depend on your UI language. If that tag is missing, it falls back to a track whose name says "original". The track is then selected with the player's `setAudioTrack(...)`.
- [`content.css`](content.css) hides the caption area during ads.

The extension needs no permissions beyond running on YouTube, stores nothing and makes no network requests.

## Troubleshooting

To see what the extension decides for each video, open DevTools on a YouTube tab, run this in the console and reload the page:

```js
localStorage.setItem('manual-subtitles-debug', '1');
```

Messages prefixed with `[manual-subtitles]` then show up in the console. Remove the setting with `localStorage.removeItem('manual-subtitles-debug')`.

The extension relies on YouTube's internal player API, which is not documented and can change. If it stops working after a YouTube update, the debug output is the place to start.
