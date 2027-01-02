---
title: "Make images, video, and audio"
description: "How to generate and edit images, upscale a photo, remove a photo's background, make and edit short videos, turn text into speech with Read aloud and Voice Studio, make sound effects, transcribe audio and video, and have Bearly look at images and video, with each tool's options, limits, and admin controls."
canonical: "https://bearly.ai/docs/manual/capabilities/images-video-audio/"
markdown: "https://bearly.ai/docs/manual/capabilities/images-video-audio.md"
---

# Make images, video, and audio

HTML: [https://bearly.ai/docs/manual/capabilities/images-video-audio/](https://bearly.ai/docs/manual/capabilities/images-video-audio/)

> How to generate and edit images, upscale a photo, remove a photo's background, make and edit short videos, turn text into speech with Read aloud and Voice Studio, make sound effects, transcribe audio and video, and have Bearly look at images and video, with each tool's options, limits, and admin controls.

These instructions cover Bearly on the web and desktop, including the web app in a phone browser.

Bearly can make an image, animate it into a video, record a voiceover, transcribe a recording, and watch a clip to check it, all in one chat. Every result is a file in the chat, so the next step can use it. Bearly makes images and speech only when you ask for them.

To point a tool at a file that's already in the chat, type `@` and pick the file under **Assets**; typing the file name yourself doesn't select it. See [Compose messages](https://bearly.ai/docs/manual/chat/compose.md).

| You want | Tool | Type |
| --- | --- | --- |
| A new image from a description | [Imagine](#imagine) | `/image` |
| A change to an image, an edited area, wider edges, or a combined image | [The image editor](#the-image-editor) and Touch Up | `/edit-image` |
| A larger, sharper copy of a photo | [Upscale](#upscale) | Ask in words |
| A photo's subject on a transparent background | [Remove background](#remove-background) | Ask in words |
| A short video from text or an image | [Make Video](#make-video) | `/video` |
| A change to a short clip | [Edit Video](#edit-video) | `/edit-video` |
| Spoken audio from text | [Text to speech](#text-to-speech) | `/say` |
| A short sound effect or ambience | [Sound effects](#sound-effects) | Ask in words |
| Text from speech in a recording | [Transcribe](#transcribe) | `/transcribe` |
| Bearly to look at an image, watch a video, or see PDF pages | [View Media](#view-media) | `/analyze-media` |

## Imagine

Imagine generates an image from your description. The result opens in an image editor inside the answer, where you can keep iterating.

**Use it when:** you need a product shot, an illustration for a post, a mockup, a mood board image, or a starting frame for a video.

**You need:** any plan; every image run counts as usage. Admin control: **Images** (under **Media & Creativity**). Works in the web app, phone browsers, the desktop app, and the iOS app.



1. Describe the image — name the subject, composition, setting, medium, colors, and light.

   ```text
   /image A matte black water bottle on wet slate, soft overcast light, shallow depth of field, studio product photo.
   ```

2. Review the result in the editor — Bearly uses Nano Banana 3 unless you name another model.
3. Iterate in the editor or in the chat — see [The image editor](#the-image-editor).



**What you get:** an image in the chat with **Copy image**, **Download**, and **View full size**. Full view shows the chat's images with arrows and thumbnails, plus **Copy image** and **Download**. Zoom by double-clicking, scrolling, or pinching, or with <kbd>+</kbd> and <kbd>-</kbd>; <kbd>0</kbd> resets the zoom, the arrow keys move between images, and <kbd>Esc</kbd> closes it.

**Which model runs:** when you ask in the chat without naming a model, new images and edits run on **Nano Banana 3**. New images come out at 2K. It takes longer and uses more of your allowance than Nano Banana 2 Lite, so for a quick draft, name Nano Banana 2 Lite in your request or select **Fast** in [the image editor](#the-image-editor). Bearly uses another model when your organization's model rules or your privacy settings rule out Nano Banana 3, or when an edit has more than 14 source images. The iPhone and Android apps keep using Nano Banana 2 Lite until an app update brings this change.

**Transparent backgrounds:** ask for one in the chat, for a logo, icon, sticker, or cutout, and Bearly makes a PNG with a transparent background. Only some models can do this, so Bearly switches to one that can, and the reply names the model it used. If you named a model that can't, the reply says so. If no model that can is available, Bearly tells you and offers the image on a plain background instead. This also works with **Zero Data Retention only** on, yours or your organization's: only GPT Image makes transparent backgrounds, and it switches to its zero-retention version. The image editor's model buttons run exactly the model you pick and don't add transparency.

**Limits:** there's no size or aspect-ratio setting; the output shape depends on the model. One answer makes up to 4 images or speech clips before it asks **Make more images or speech?**; see [Per-reply limits](https://bearly.ai/docs/manual/capabilities/permissions.md#per-reply-limits). When Bearly runs an image request from the chat and the model's service fails, it switches to a backup model.

When [**EU-hosted models only**](https://bearly.ai/docs/manual/privacy-and-security.md#eu-hosted-models-only) is on and no EU-hosted model can make or edit your image, Bearly stops the request and explains whether your personal setting, your organization's rule, or unreadable privacy settings stopped it. If your privacy settings couldn't load, wait for them to reconnect before asking again. The explanation appears in **Steps** and on the failed image's thumbnail when the chat shows one.

## The image editor

The latest image answer in the chat holds the image editor, and its thumbnail strip shows the chat's images. Earlier image answers show **Go to latest image edit** so you can jump to it.

**Use it when:** you want to compare models on one prompt, change part of an image, widen a shot, or merge a product into a scene.

**You need:** the same as Imagine. In a read-only chat the editor is visible but disabled.

Choose an action at the top of the editor:

| Action | What it does |
| --- | --- |
| **Create image** | Makes a new image from the prompt |
| **Edit image** | Changes the selected image as you describe |
| **Change area** | Changes only a part you select: drag a rectangle over the image, or use **Select center**. The × clears the selection |
| **Extend edges** | Widens the image by 25% of its width or height on every side and fills the new space |
| **Combine images** | Blends two or more source images, such as a room and a product |



1. Pick an action and type in the prompt box — it reads "Describe the image you want to create…" or "What would you like to change?". For edits, say what changes and what stays.
2. Optional: select **Refine** for a better-worded prompt, then **Use this** or **Dismiss** — Refine reads only your text, not the images.
3. Add sources with **Add** ("Add images") in the thumbnail strip, or select a result in the strip to work on it. If your organization turned off **File uploads**, there's no **Add** tile and the editor reads "Choose an image below.": pick an image already in the chat from the strip.
4. Run it — select a model under **Featured**, pick any model from **All models** ("Run with a model", "One image per click"), or reuse one under **Recent**. **Featured** offers **Fast**, **Good**, and **Nano Banana 3** for creating, editing, and combining; **Good**, **Nano Banana 3**, and **GPT Image 2.5 Sunburst** for **Change area**; and only **GPT Image 2.5 Sunburst** for **Extend edges**, which has no **Recent** row. Other models that can extend edges stay under **All models**.



Each click starts its own run, so you can start several models at once and compare. On **Create image** before any image exists, the card shows **"Creating your image…"** and **"You can keep working."** while the first run is in progress. Unfinished thumbnails show **Running** or **Pending**, and a failed run shows **Try again**; select one to see the reason, with **Cancel run**, **Try again**, or **Remove**. When your plan's allowance doesn't cover the run, the reason reads "Your plan can’t make images." **Re-run** repeats a result's original instructions and inputs. A click runs exactly the model you chose, with no automatic retry.

**If you close Bearly while an image is being made:** reopen the chat. When you asked for the image in the chat, Bearly adds the finished picture if it was saved, without making it again. If there's no picture five minutes after the run started, the thumbnail shows that it failed. Select it for **Try again**, or **Remove** when Bearly can't repeat the run as you asked, such as an upscale, a background removal, or an image with a transparent background. Images in Incognito chats and runs you started with the editor's model buttons can't be picked up this way, so run those again.

**Limits:** only some models support **Change area** and **Extend edges**, and the editor marks the others with "No area edits". Models are also marked "Edits only", "Create only", "One input image", or "Up to N input images" when they can't do the current action. For area edits, the model uses your selection as a guide; it isn't guaranteed to leave every other pixel untouched.

When **Zero Data Retention only** is on (your own setting or your organization's), the editor refuses models without zero data retention—for example, "Seedream 4.5 doesn't meet your Zero Data Retention only setting. Choose another model for this action." or "Your organization allows only Zero Data Retention models, and _model_ isn't one. Choose another model for this action." **GPT Image** switches to its zero-retention version, so **Change area** and **Extend edges** work with it and with **Nano Banana 3** (under **Featured** for **Change area**, and under **All models** for **Extend edges**). If your organization's model policy also blocks every zero-retention model that supports area edits, the editor refuses them: "Your organization allows only Zero Data Retention models, and none of them can change just part of an image." or "… none of them can extend an image's edges."

To edit from the chat instead, type `/edit-image` (**Touch Up**) and describe the change. If the chat has several images, type `@` and pick the one you mean under **Assets**.

```text
/edit-image Make the background of the bottle photo a warm sunset and keep the bottle exactly as it is.
```

To cut the subject out of a photo you have, ask to remove its background without `/edit-image`; Bearly uses [Remove background](#remove-background). To get a transparent background as part of an edit, ask for it in the edit: you get a PNG made by a model that can do it, as with [Imagine](#imagine). Editing an image that already has a transparent background keeps it, unless you ask for a solid one or run a masked edit. If you run a masked edit, name a model that can't keep transparency, or none that can is available, you get an opaque image and the reply says so.

```text
/edit-image Turn the logo into a flat white version and keep the background transparent.
```

**Combines with:** [Make Video](#make-video), which can use any image in the chat as its first or last frame, and [Pages](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md) for a gallery.

## Upscale

Upscale makes a larger, sharper copy of an image in the chat: 2K by default, or 4K when you ask. It generates the fine detail it adds, so faces come out plausible rather than exact.

**Use it when:** a photo is too small or soft for print, a slide, or a product page, or you want a sharper version of an image Bearly made.

**You need:** any plan; each upscale counts as image usage. Admin control: **Images**.



1. Attach the image, or type `@` and pick it under **Assets**, then ask to upscale it — Bearly saves a new copy at 2K and leaves the original as it is.

   ```text
   Upscale the storefront photo so it's sharp enough to print.
   ```

2. For 4K, say so.

   ```text
   Upscale the storefront photo to 4K.
   ```



**What you get:** a new image in the chat, shown like an edit, with **Copy image**, **Download**, and **View full size**.

**Limits:** 2K or 4K only. Bearly keeps the content, colors, and composition and adds detail, so check faces and small text before you rely on them. If the image model fails, Bearly doesn't switch to another one. Upscaling an image with a transparent background keeps it transparent. When Bearly can't keep it, you get an opaque image and the reply says so. Each upscale counts toward the 4 images or speech clips one answer makes before it asks; see [Per-reply limits](https://bearly.ai/docs/manual/capabilities/permissions.md#per-reply-limits).

**Combines with:** [Remove background](#remove-background) after upscaling, and [Make Video](#make-video) with the sharper image as a start frame.

## Remove background

Remove background cuts the subject out of a photo and saves it as a PNG with a transparent background, at the photo's original size. The subject keeps the photo's own pixels; only the background goes.

**Use it when:** you need a product on a clear background for a store listing or a slide, a person or pet cut out for a design, or a sticker made from a photo.

**You need:** any plan; each cutout counts as image usage. Admin control: **Images**. If your organization's model policy doesn't allow the image model that background removal uses, Bearly says so.



1. Attach the photo, or type `@` and pick it under **Assets**, then ask to remove the background — Bearly keeps the main subject.

   ```text
   Remove the background from the bottle photo.
   ```

2. To keep only part of the picture, say what to keep.

   ```text
   Remove the background from the park photo and keep just the dog.
   ```



**What you get:** a new PNG named after the original with `-cutout` at the end, shown in the chat like an edited image. The original stays as it is.

**Limits:** JPEG, PNG, and GIF photos up to 20 MB; Bearly first converts other formats your browser can open, such as WebP. Fine hair and glass edges are approximations. An image that's already transparent is refused before anything runs, and isn't charged. When [**EU-hosted models only**](https://bearly.ai/docs/manual/privacy-and-security.md#eu-hosted-models-only) is on (your personal setting or your organization's), Remove background is refused because it has no EU-hosted route. When the model declines a photo or can't separate the subject cleanly, no cutout is saved, nothing is charged, and Bearly doesn't retry on its own. Each cutout counts toward the 4 images or speech clips one answer makes before it asks.

**Combines with:** [Upscale](#upscale) before the cutout, and the [image editor](#the-image-editor)'s **Combine images** to place the cutout in a new scene.

## Make Video

Make Video generates a short video with sound, from a description alone or by animating an image.

**Use it when:** you need a short social clip, a product teaser, an animated version of an image, or a moving background for a presentation.

**You need:** any plan; usage is counted by the second of video, and higher resolution costs more. Admin control: **Video** (under **Media & Creativity**).



1. Describe the shot, motion, and sound — put any dialogue in quotes.

   ```text
   /video An 8-second vertical video of a lighthouse at dusk, slow push-in, waves and gulls in the background.
   ```

2. Optional: pick an image in the chat with `@` as the start frame, and another as the end frame — an end frame needs a start frame.

   ```text
   /video Animate the bottle photo: rain starts falling and the camera slowly circles the bottle. 6 seconds.
   ```

3. Watch the result in the player.



Ask for Gemini Omni by name to use it instead of the default model. With **Zero Data Retention only** on, yours or your organization's, new videos always use Gemini Omni. It takes up to 10 reference images or a reference video (people, objects, places, a style) for the clip to follow, and Bearly picks it on its own when you give either. It makes 720p or 1080p clips of 4 to 15 seconds (up to 10 with a first and last frame) in 16:9 or 9:16. Reference media and a start frame can't go in the same clip.

```text
/video Use Gemini Omni: the woman in the first photo walks through the market in the second photo at dusk. 9:16, 8 seconds.
```

**What you get:** a video card with your prompt in italics, followed by the model name, length, resolution, and **Audio**. The player has **Play video** / **Pause video**, **Mute video** / **Unmute video**, and **Download video**, which saves an MP4.

**Options:**

- **Length:** 4 to 15 seconds. The default is 5.
- **Resolution:** standard 768p by default, or 2K, which costs more; with Gemini Omni, 720p or 1080p. Edit Video takes only 16:9 and 9:16 clips, so make a clip you plan to edit in one of those shapes.
- **Shape:** 16:9 by default, 9:16, or 1:1. With a start image, the default model keeps the image's shape. Gemini Omni makes 16:9 or 9:16 only, and picks one from your description when you don't say.
- **Sound:** every video includes generated sound.

**Limits:**

- One video per answer; a second asks **Make another video?** first. See [Per-reply limits](https://bearly.ai/docs/manual/capabilities/permissions.md#per-reply-limits).
- With the default model, a start image can be at most 2.5 times as wide as it is tall, or 2.5 times as tall as it is wide. Bearly refuses a wider or taller image before it starts, so crop or pad it first.
- If Bearly closes, reloads or loses its connection while MiniMax H3 is making a video, open the same chat again within an hour, on the web or in the desktop app. The video appears in the reply, and you aren't charged again. After about an hour it can't be recovered.
- A failed attempt isn't retried on another model. When Bearly knows why a request failed, it explains the cause—for example, "This video was blocked by the model's safety filters. Try a different prompt or remove explicit details.", "Gemini Omni can't add speech when it's given a reference video. Remove the video or the spoken lines and try again.", "Your plan can’t make videos right now.", "Your organization's or your own privacy settings don't allow this video model.", "This video request was cancelled.", or a specific input limit. For provider outages or timeouts where retrying can work, you'll see "The video model could not finish this request. Try again later."

## Edit Video

Edit Video changes a short clip you attach or one Bearly made, and saves the result as a new clip.

**Use it when:** you want to change an existing short clip by describing the edit, instead of generating a new video.

**You need:** any plan; usage is counted by the second. Admin control: **Video**.



1. Attach the clip, or pick one already in the chat with `@`.

   ```text
   /edit-video Turn the harbor clip into a snowy winter morning. Keep the boats and camera move the same.
   ```

2. Watch the new clip — it's badged **Edited**, and your source stays unchanged.



**Options:** resolution is 1080p by default, or 720p. The edited clip is 16:9 or 9:16, like its source.

**Sound:** Gemini Omni makes the sound again to match the source, so it's close but not an exact copy. A silent MP4 or MOV clip stays silent. If you need the exact original sound, or none, say so: with a code tool such as Run Python on, Bearly can put it back or remove it after the edit.

**Privacy:** Gemini Omni keeps no data, so Edit Video works with **Zero Data Retention only** on, yours or your organization's, and in an incognito chat with **Video** on. It isn't available with **EU-hosted models only** on. If your organization's model policy blocks Gemini Omni, nothing is sent and the reply gives the reason.

**Limits:** the source clip must be 1 to 15 seconds long, measured exactly, so a 15.1-second clip is too long. Each side must be 240 to 3840 pixels, and files over 50 MB are refused. The clip must be 16:9 or 9:16: one that's slightly off can lose up to 2% at its edges, and Bearly asks whether to crop or add bars to any other shape. It checks all this before it starts, and a clip that doesn't fit is refused without counting usage. Stopping an edit before its clip arrives costs nothing. Once the clip has started to arrive, it counts for about as much as the finished edit would. If the source video can't be found, Bearly says "Couldn't find the video to edit. Try uploading it again."

## Text to speech

Bearly can read any text answer aloud and make downloadable voice recordings in Voice Studio.

### Read aloud

Under any answer that's all text, select the speaker icon (**Read aloud**) to hear it in a standard voice. To use your own choice of voice and delivery instead, turn on **Use for Read Aloud** in Voice Studio. If your organization's model policy doesn't allow that voice engine, Read aloud uses the first engine it allows; if it allows none, a notice reads **Read Aloud isn't available** with the reason.

### Voice Studio

Voice Studio is where you write a script, pick a voice, direct the delivery, and record takes. It appears in the chat as a panel headed **Voice** ("Make audio from this chat").

**Use it when:** recording a video voiceover, a podcast intro, an audiobook passage, an announcement, a calm wind-down script, or listening to your own draft to catch problems.

**You need:** any plan; samples, takes, and comparisons all count as usage. Admin control: **Text to speech** (under **Media & Creativity**). The same control turns off **Read aloud**.



1. Type `/say` with the text, or ask Bearly to read something aloud — Bearly records a first take and opens the studio. Ask for the studio without giving any text and it opens without recording. `/tts` and `/texttospeech` work too.

   ```text
   /say Welcome to the quarterly update. Three things changed this quarter, and all three are good news.
   ```

2. Pick what you're making under "What are you making?": **Video voiceover**, **Podcast intro**, **Audiobook**, **Proofread by ear**, **Announcement**, or **Wind-down** — each preset picks an engine, three suggested voices, and a delivery.
3. Edit the script — the box reads "Write a script, or start from the conversation above…". **Use reply** and **Use my message** fill it from the chat. A counter shows the characters and an estimated length.
4. Choose a voice under **Cast** — select ▶ on a card to hear it read your opening line. Suggested voices are marked with a dot. With the **AssemblyAI** engine, each card shows its language; pick one in the language of your script. AssemblyAI speaks 25 languages and takes no delivery direction, so the delivery box is hidden.
5. Direct the delivery — type it ("Direct the delivery, e.g. warm and unhurried") or pick "Warm and calm", "Bright and upbeat", "Clear and measured", "Dramatic", or "Whispered".
6. Select **Generate** (or press <kbd>⌘</kbd> <kbd>Enter</kbd> in the script box, <kbd>Ctrl</kbd> <kbd>Enter</kbd> on Windows and Linux) for one take, or **Compare 3** to record the script in your chosen voice and two others at once; after you pick a preset, those are its three suggested voices. When the studio is collapsed, **Hear this reply** records the latest answer.



**What you get:** takes in a player that highlights words as they play, with **Download audio**. Older takes are under **Earlier takes**. Each take is also saved as an audio file in the chat (`.wav` or `.mp3`), so later steps can use it. A long script is read in parts and saved as one recording.

Rarely, a reading comes out too large for one file. It's then saved as numbered parts. A reading you asked for in the chat shows a player for each part, and the studio shows it as one take with "This reading was saved as 2 files because it was too long for one. Play them in order." Select **Part 1 of 2** or **Part 2 of 2** to choose which part plays; **Download audio** saves the selected part. If a part is later deleted from the chat, the others keep their numbers and the studio says, for example, "Part 2 of this reading was deleted."

**Limits:** a recording can be up to about 22,500 characters of English (about 7,500 in Chinese, Japanese or Korean), roughly 30 minutes of audio. Longer text is refused before anything is recorded or charged, with "Text this long would make more than about 30 minutes of audio. Split it into shorter parts." If the voice service fails partway through a long reading, the part already read is kept and the studio says "Only the first N of M characters were read aloud. Shorten the text or split it into parts."; when you asked in the chat, Bearly tells you the audio stops early and can read the rest. Voice Studio appears on the latest text-to-speech result in the chat; earlier results show a plain player. The word highlighting uses estimated timing. A failed recording isn't retried automatically; when a recording you asked for in the chat fails, you'll see "The audio could not be created." In read-only chats you get plain players only. The studio's model switch picks the voice engine: **Fast**, **Studio**, **OpenAI**, or **AssemblyAI**.

When your organization's model policy doesn't allow the engine you picked, **Generate** shows "Your organization's model policy doesn't allow _engine_. Choose another speech model." With **Zero Data Retention only** on, **Fast** shows "_Engine_ doesn't meet your Zero Data Retention only setting. Choose another speech model." When no engine is allowed at all, the studio shows "Your organization's model policy doesn't allow any speech model, so audio can't be created." or, with Zero Data Retention only on, "No speech model that meets your Zero Data Retention only setting is available, so audio can't be created." When your organization requires Zero Data Retention only, the messages name it instead: "Your organization allows only Zero Data Retention models, and _engine_ isn't one. Choose another speech model." and "Your organization allows only Zero Data Retention models, and none of them is available for speech, so audio can't be created." Speech you ask for in the chat, and an unedited studio, use the first allowed engine instead of the default when the default isn't allowed.

## Sound effects

Sound effects makes a short sound or ambience from a description: a door creaking, rain on a tin roof, a crowd cheering in a stadium. Each take is an MP3 saved in the chat.

**Use it when:** you need a sound for a video, a game, a slide, or a podcast, or room tone and ambience under a voiceover.

**You need:** any plan; each sound counts as usage. Admin control: **Text to speech** (under **Media & Creativity**).

**How to use it:**

1. Describe the sound in the chat: the source, the action, and the setting.

   ```text
   Make a 6-second sound of a heavy wooden door creaking open in a stone hall, then a crow caws outside.
   ```

2. Ask for variations to get up to 3 takes of the same description at once, or select **Make variations** on the card.

   ```text
   Make 3 versions of rain on a tin roof, 10 seconds each.
   ```

**What you get:** a **Sound effect** card with your description, a player for each take with a waveform, and **Download**. **Make variations** (or **More versions**) asks for 3 more takes; **Edit prompt** puts the description in the message box so you can change it. When every take is in the chat's files, the card says **Saved to Files**; a take you delete shows "This take is no longer in Files."

**Limits:** 1 to 30 seconds per take (6 by default), up to 3 takes per request, and descriptions up to 400 characters. Sound effects and ambience only: not music, songs, or speech; use [Text to speech](#text-to-speech) for a voice. The first sound after a quiet spell can take about 2 minutes while the sound model starts, and the reply shows "Warming up the sound model, about 2 minutes"; the wait itself isn't charged. When [**EU-hosted models only**](https://bearly.ai/docs/manual/privacy-and-security.md#eu-hosted-models-only) is on (your personal setting or your organization's), sound effects are refused before running—and rechecked before a warm-up retry—because they have no EU-hosted route; if your organization's policy turns off **Text to speech**, the reply says which policy refused it. A failed sound isn't retried automatically.

**Combines with:** [Make Video](#make-video) and [Edit Video](#edit-video) for a clip's soundtrack, and [Text to speech](#text-to-speech) for a voiceover with ambience underneath.

## Transcribe

Transcribe turns speech in audio and video files into text with speaker labels and timestamps, and saves a subtitle file you can reuse.

**Use it when:** you have an interview, lecture, podcast, voice memo, or recorded call as a file and want quotes, a summary, action items, or subtitles.

**You need:** any plan. Admin control: **Transcription** (under **Media & Creativity**).



1. Attach one or more audio or video files — Bearly can transcribe several in one request.
2. Type `/transcribe`, or just ask about what was said — Bearly transcribes before it summarizes or answers questions about a recording.

   ```text
   /transcribe Transcribe the attached interview and name the speakers if you can tell who they are.
   ```

3. Read the transcript in the viewer — switch between **Captions** and **Table**, adjust **Density**, and type names for the speakers in the boxes under the transcript. Press play to follow along ("Play to begin").



**What you get:** a transcript viewer, with previous and next buttons when you sent several files, and **Download subtitles**, which saves `AudioSubtitles.srt`. Bearly also saves each transcript in the chat as a subtitle file named after the original, such as `interview transcript.srt` for `interview.mp3`, so later messages and tools can read it. Bearly suggests speaker names from what's said in the recording, and you can change them. When a recording has two or more speakers, each line of the saved transcript and of **Download subtitles** starts with the speaker's name, such as `Dana: Thanks for joining.`, or **Speaker B** when no name is known.

**Limits:** each attachment can be up to 1000 MB (100 MB in an end-to-end encrypted chat). Transcription has separate processing limits; compress or split a recording if it is too large to process. There's no language picker. If some files fail you'll see "Some assets could not be transcribed". Asking about the same file again reuses its transcript. When an admin has turned off **Transcription**, Bearly tells you it can't listen to the recording in that chat.

For live recording with a running transcript, use [Meetings](https://bearly.ai/docs/manual/capabilities/meetings.md).

## View Media

View Media lets Bearly look at images, watch video files, and see the pages of a PDF as images, including files from much earlier in a long conversation.

**Use it when:** checking a generated video for mistakes, describing a chart screenshot, reading a whiteboard photo, comparing two product images, or checking a diagram, chart, or scanned page in a PDF.

**You need:** any plan.



1. Type `/analyze-media` (**View Media**) and say which file, picking it with `@` if the chat has several, or just ask Bearly to look.

   ```text
   /analyze-media Watch the demo video and list every moment where the on-screen text doesn't match the voiceover, with timestamps.
   ```



**What you get:** a written answer about what's in the image, video, or PDF pages.

**Limits:** Bearly watches up to 10 minutes of video per look and takes longer videos in sections. When it can't watch a video directly, it samples timestamped frames and pairs them with a transcript. View Media can't listen to audio-only files; for those Bearly uses [Transcribe](#transcribe). For PDFs, it looks at up to 4 pages per look in total, the first page unless you name others, and says which pages it hasn't seen; a password-protected PDF has to be unlocked first. To read a PDF's text rather than look at it, Bearly uses the [document tools](https://bearly.ai/docs/manual/capabilities/documents.md).

## Controls and model settings

- Organization admins turn these tools on or off with **Images**, **Video**, **Text to speech**, and **Transcription** under **Media & Creativity**. See [Organizations](https://bearly.ai/docs/manual/organizations.md).
- An organization's **Model access** policy covers the image, video, text-to-speech, and transcription models too. A deny-list applies to them, and a provider group in it covers the image, video, speech, and transcription models that provider serves. An allow-list limits one of these tools only when it names one of that tool's models; allow-lists that name only chat models leave all four available. See [Organizations](https://bearly.ai/docs/manual/organizations.md).
- **Image, video and speech models** in a policy turns off whole companies or single models for these four tools and dictation. Bearly then uses a model that's on, and the image card lists only those. See [Organizations](https://bearly.ai/docs/manual/organizations.md#the-policy-editor).
- **Zero Data Retention only** applies to text to speech as well as chat models: Read aloud and Voice Studio use only the **Studio**, **OpenAI** and **AssemblyAI** engines, which have zero data retention. It also covers image, video, and transcription models, and transcription keeps working with it on. See [Privacy and security](https://bearly.ai/docs/manual/privacy-and-security.md).
- An organization can require **Zero Data Retention only** for everyone on its managed domain. It covers the same image, video, speech, and transcription models, and its refusals start "Your organization allows only Zero Data Retention models". See [Zero Data Retention for an organization](https://bearly.ai/docs/manual/organizations.md#zero-data-retention).
- [Routines](https://bearly.ai/docs/manual/capabilities/routines.md) can't generate images or video, run text to speech, or transcribe.

## Try this

Each recipe runs in one chat.

### Product shot to a narrated video in one MP4

You get a product image, an animated clip made from it, a recorded voiceover, and one MP4 with both.

**Why it works:** every result is a file in the chat. Make Video takes the generated image as its start frame, Voice Studio saves the narration as an audio file, and Run Python can merge the two with ffmpeg, which the sandbox includes.

**You need:** any plan. Admin controls **Images**, **Video**, **Text to speech**, and **Run Python**.



1. Make the image.

   ```text
   /image A matte black water bottle on wet stone, rain in the air, moody product photography.
   ```

2. Animate it — check the video's length badge before you write the script.

   ```text
   /video Animate the bottle image into an 8-second video with a slow push-in and rain sounds.
   ```

3. Record the voiceover — pick **Video voiceover** in Voice Studio and **Generate** until a take fits.

   ```text
   /say Rain or shine, it keeps your water cold for twenty-four hours.
   ```

4. Merge them.

   ```text
   /python Put the latest voiceover onto the video as one MP4. Lower the video's own sound under the voice. Keep the length of the video.
   ```



**Swap in:** skip the image and describe the whole shot in `/video` when you need a set shape, such as 16:9 for a presentation (an animated image keeps the image's shape); **Combine images** to place the product in a room before animating; **Edit Video** to change the scene before merging.

**If it stalls:** each Python run stops after 60 seconds, so keep the clip short and the resolution standard. If the voice runs longer than the video, shorten the script and record a new take.

### Burn subtitles into a video

You get your video with captions drawn onto the picture, ready for platforms that play muted.

**Why it works:** Transcribe saves the transcript as an `.srt` subtitle file in the chat, and Run Python can pass both the video and that file to ffmpeg.

**You need:** any plan. Admin controls **Transcription** and **Run Python**.



1. Attach the video and transcribe it — Bearly saves the transcript as an `.srt` file in the chat.

   ```text
   /transcribe Transcribe the attached clip.
   ```

2. Burn in the captions.

   ```text
   /python Burn the transcript .srt for this clip into the video as white captions with a dark outline at the bottom. Return an MP4.
   ```



**Swap in:** a clip from Make Video instead of your own; **Download subtitles** to upload captions to a video platform separately instead of burning them in.

With two or more speakers, the captions include each speaker's name. To leave them out, add "without speaker names" to the second prompt.

**If it stalls:** long or high-resolution videos may be too heavy for one Python run; trim the clip first or split it into parts.

### Turn a podcast episode into a 60-second spoken recap

You get a short summary of the episode's main points, recorded in a voice you choose.

**Why it works:** Transcribe saves the episode's text in the chat, Bearly summarizes from it, and text to speech records the summary as a take.

**You need:** any plan. Admin controls **Transcription** and **Text to speech**.



1. Attach the episode and ask.

   ```text
   Transcribe the attached episode, write a 60-second summary of the three main arguments, and read it aloud in a warm podcast-host voice.
   ```

2. Adjust in Voice Studio — pick **Podcast intro**, then **Compare 3** to record the summary in its three suggested voices, and **Download audio** on the take you like.



**Swap in:** a meeting from [Meetings](https://bearly.ai/docs/manual/capabilities/meetings.md), where **More actions** → **Add to chat…** brings its transcript into the chat so you can skip transcribing; [email](https://bearly.ai/docs/manual/capabilities/email-and-text.md) the audio to yourself.

**If it stalls:** attached files can be up to 1000 MB; transcription has separate processing limits; for a longer episode, export a smaller audio-only copy first.

### Watch a generated clip and fix what's wrong

You get a corrected clip after Bearly reviews its own video.

**Why it works:** View Media lets Bearly watch any video in the chat, and Edit Video works on 16:9 and 9:16 clips of 1 to 15 seconds and up to 50 MB. A clip Bearly makes in one of those shapes fits.

**You need:** any plan. Admin control **Video**.



1. Make the clip with `/video`.
2. Ask for a review and a fix.

   ```text
   Watch the clip and list anything inconsistent, such as objects that change or appear from nowhere. Then fix the worst one with Edit Video.
   ```

3. Compare the original and the clip badged **Edited**.



**Swap in:** your own phone video, as long as it's 16:9 or 9:16, 1 to 15 seconds, and up to 50 MB; ask for a new clip with `/video` when the problem is the whole shot.

**If it stalls:** if Edit Video says the clip is too long, even at 15.1 seconds, trim it to 15 seconds or less with Run Python first. If it says the clip's shape doesn't fit, as a square one doesn't, crop it or add bars with Run Python, or make the clip again in 16:9 or 9:16.

## Related

- [Remove an image background](/tools/background-remover)
- [Upscale an image](/tools/image-upscaler)
- [Restore an old photo](/tools/old-photo-restoration)
- [Combine images](/tools/combine-images)
- [Turn an image into a prompt](/tools/image-to-prompt)

- [Record and use meetings](https://bearly.ai/docs/manual/capabilities/meetings.md)
- [Talk to Bearly: dictation and voice calls](https://bearly.ai/docs/manual/chat/voice.md)
- [Analyze data and run code](https://bearly.ai/docs/manual/capabilities/data-and-code.md)
- [Creative recipes](https://bearly.ai/docs/manual/combine/creative-recipes.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Make Pages and edit in Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md)
- [Next: Record and use meetings](https://bearly.ai/docs/manual/capabilities/meetings.md)
- [Related: Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md)
- [Related: Approvals, permissions, and Full access](https://bearly.ai/docs/manual/capabilities/permissions.md)
- [Related: Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md)
- [Related: Work with files and documents](https://bearly.ai/docs/manual/capabilities/documents.md)
