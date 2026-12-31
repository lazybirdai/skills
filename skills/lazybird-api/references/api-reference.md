# Lazybird API Reference

The Lazybird API turns text or SSML into MP3 speech, and builds voiceover and video projects that it renders to video, audio and subtitle files. It also clones voices from audio samples, designs voices from text descriptions, and manages and publishes your voices. Its job routes run everything else its GPUs make: video clips, talking-head clips, stills, songs, transcripts and word timings.

- Base URL: `https://api.lazybird.app/v2` (`/v1` is frozen for existing integrations: it keeps the older voice object, one unpaged list of the first 1,000 library voices and the deprecated `/personal-voices` endpoints. Use `/v2` in new code.)
- OpenAPI 3.1 spec: https://www.lazybird.app/openapi.json
- Human docs: https://www.lazybird.app/docs/api-reference
- Usage draws from the same monthly credits as Lazybird Studio: one credit per character of input text. The renders are paid out of video credits, a balance of their own (one credit is one second of an `avatar` clip at 720p); a song is paid out of the character credits, at 20 a second.

## Contents

- [Authentication](#authentication)
- [Get an API key by email](#get-an-api-key-by-email)
- [Account and upgrade](#account-and-upgrade)
- [Voices](#voices)
- [Generate speech](#generate-speech)
- [SSML](#ssml)
- [Code examples](#code-examples)
- [Long scripts](#long-scripts)
- [Clone a voice](#clone-a-voice)
- [Design a voice](#design-a-voice)
- [Edit, publish, preview and delete a voice](#edit-publish-preview-and-delete-a-voice)
- [Projects and video](#projects-and-video)
- [Jobs: clips, stills, songs and readings](#jobs-clips-stills-songs-and-readings)
- [Errors](#errors)

## Authentication

Send the API key on every request except `GET /status`, `GET /voices` (the public list) and `/auth/*`:

```http
X-API-Key: YOUR_API_KEY
```

Fallback, only for clients that cannot set headers: `?api_key=YOUR_API_KEY`.

Users create keys at https://www.lazybird.app/platform (API Keys), or get one through the email flow below. Apps load the key from their own config or secret store. Keep keys on the server. Never put them in browser code, mobile apps, public repositories or logs.

## Get an API key by email

Use this when the user has no key. It needs only an email address and no web login. Ask the user which email to use.

```http
POST /auth/request-code
Content-Type: application/json

{"email":"you@example.com"}
```

- Returns `202 { "sent": true, "expiresInSeconds": 600 }`, whether or not an account exists.
- Disposable email domains get `400`.
- One code per email per minute and five per hour. Extra requests get `429` with `Retry-After`.

The user reads the 6-digit code from their inbox. You can read it yourself if you have inbox access. Then:

```http
POST /auth/verify-code
Content-Type: application/json

{"email":"you@example.com","code":"123456","keyName":"my agent"}
```

- Returns `{ "apiKey", "userId", "email", "isNewAccount" }`. A new account starts on the free plan.
- Codes expire after 10 minutes and work once. Five wrong attempts cancel the code.
- One account per inbox: `you+tag@example.com` is the same inbox as `you@example.com`. When that inbox already has an account under another address, you get `409 { "error", "email" }`, where `email` is the address the account is under. Request a code for that address and use it instead.
- Each verification creates a new key, and existing keys keep working.
- Give the key to the user to store in their app's config or secret store. Don't write it into code.
- `keyName` is optional, up to 100 characters.

## Account and upgrade

```http
GET /me
X-API-Key: YOUR_API_KEY
```

```json
{
  "userId": "abc",
  "email": "you@example.com",
  "plan": { "tier": "free", "name": "Free", "isPaid": false },
  "credits": { "used": 1200, "limit": 3000, "extraCredits": 0, "remaining": 1800 },
  "videoCredits": {
    "priority": { "used": 0, "limit": 0, "remaining": 0, "resetsAt": "2026-12-01T00:00:00.000Z" },
    "offpeak": { "used": 12, "limit": 30, "remaining": 18 }
  },
  "voiceCreations": { "used": 2, "limit": 3, "remaining": 1, "resetsAt": "2026-11-04T00:00:00.000Z" }
}
```

- `tier` is `free`, `creator`, `pro`, `max`, or `legacy` for older plans.
- The free plan has 3,000 credits to start, granted once at sign-up and never refilled (so `credits` has no `resetsAt`), and no commercial usage rights. Paid plans refill each month and include commercial rights.
- 1 credit = 1 character. Monthly plan credits are used first, then purchased `extraCredits`, which never expire.
- `videoCredits` pay for media jobs, one balance per pool: `priority` starts the job now, `offpeak` waits for an idle GPU. Check the pool you intend to submit to before a big run. Both reset at the start of the UTC month; a free account's `offpeak` is a one-time grant and reports no `resetsAt`.
- `voiceCreations` is the voice clones left in the current 30-day window, absent when the plan doesn't limit them.

Upgrade:

```http
POST /checkout
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{"plan":"pro","interval":"monthly"}
```

- Returns `{ "checkoutUrl": "https://..." }`. `plan` is `creator`, `pro` or `max`, and `interval` is `monthly` or `yearly`.

Buy extra credits once, with or without a plan:

```http
POST /checkout
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{"creditsUsd":10}
```

- Extra credits need a plan. Price per 1M credits: 20 USD on Creator, 5 USD on Pro or Max. Pay any whole number of US dollars from 10 to 1,000.
- Pay-as-you-go credits without a plan are for personal use; plans include commercial rights.
- Give the URL to the user to pay in a browser. The plan applies as soon as payment completes, and the same key keeps working.
- Pricing: https://www.lazybird.app/pricing

## Voices

### List voices

```http
GET /voices
```

- Public: no key needed. With a key, your own voices come back too.
- Returns `{ "myVoices": [...], "library": [...], "totals": { "myVoices": 0, "library": 580 } }`: your voices (private clones, voices you published and the clones teammates shared with your team; your own carry `"mine": true`) and the public library (your published voices included), each up to `limit` voices. `totals` counts the matching voices in each section.
- Filter and search on the server instead of downloading the library:

| Parameter | Notes |
|---|---|
| `q` | Search words; a voice matches when each word appears in its name, description (in any language) or labels |
| `language` | A locale such as `en-US`, or a language such as `en` for all of its locales. Matches the primary locale only. |
| `gender` | `female` or `male` |
| `labels` | Comma-separated; a voice must carry all of them |
| `sort` | `recommended` (default, also when searching), `trending` (most uses in the last 7 days), `usage` (most uses of all time), `recent` (newest first) or `name` (A to Z) |
| `limit` | Voices per section, 1 to 100. Default 100. |
| `section` | `myVoices` or `library`: return only that section, one page at a time |
| `cursor` | The previous page's `nextCursor`, together with `section` |

```http
GET /voices?language=en-US&gender=female
GET /voices?labels=Character
GET /voices?q=narrator
GET /voices?section=myVoices
X-API-Key: YOUR_API_KEY
```

Order: both sections follow `sort` exactly, and voices that tie are ordered by `id`, so the order stays the same from page to page. Voices the caller starred in the Studio carry `"favorite": true` but keep their place.

Paging: add `section`. While more voices match, the response has `nextCursor`; send it back as `cursor` with the same filters and sort. The last page has none. A malformed cursor, one from another sort, or one whose voice was removed returns `400`; start again from the first page.

Every voice, cloned voices included, can speak every supported language through `settings.locale`, so for a language without many native voices, any voice you like works.

### Voice object

```json
{
  "id": "tgJ2Hes6DauwTg8kFrRPLN",
  "displayName": "Elyssia",
  "description": "YouTube Host",
  "language": "en-US",
  "gender": "female",
  "labels": ["News", "Narrator", "Female", "Young Adult"],
  "styleList": [],
  "previewText": "Hey everyone, I'm Elyssia.",
  "previewUrl": "https://cdn.lazybird.app/.../preview.mp3",
  "avatar": "https://cdn.lazybird.app/.../avatar.jpg",
  "scope": "global",
  "published": false
}
```

| Field | Notes |
|---|---|
| `id` | Pass as `voiceId`. Treat it as opaque: copy it from `GET /voices`, never build it from a name. Voices cloned before the unified voice list also accept their legacy `pv:` id. |
| `displayName`, `description` | Name, plus the character, show or use case for community voices |
| `descriptions` | `description` in other languages, keyed by language code, e.g. `{ "vi": "…", "ja": "…" }`. Use `description` for a language that isn't there. Present only on voices that have translations. |
| `names` | `displayName` in other languages, keyed by language code, e.g. `{ "ja": "ずんだもん" }`. Use `displayName` for a language that isn't there. Present only on voices that have them. |
| `language` | Primary BCP-47 locale, e.g. `en-US`, `ja-JP` |
| `detectedLanguage` | Language heard in the voice's sample, as a bare code such as `vi`. `language` wins when both are set. |
| `detectedLocale` | Accent heard in the voice's sample, such as `en-GB`, when it is clear |
| `gender` | `female`, `male` or `unknown` |
| `labels` | Tags such as `Character`, `Celebrity`, `Narrator`, `Female`, `Child` |
| `styleList` | Values accepted by `settings.style`. It's empty for most voices. |
| `previewText`, `previewUrl` | The line the preview speaks, and the MP3 to audition the voice |
| `avatar` | Absolute image URL |
| `scope` | `global` (built-in), `community` (published by a user) or `user` (a private clone) |
| `published`, `mine` | Whether a user published the voice to the library, and whether the caller owns it |
| `favorite` | `true` when the caller starred the voice in the Studio |
| `official`, `featured` | Official Lazybird voices, and voices featured in the voice library |
| `popular`, `trending` | The 10 most used voices of all time, and of the last 7 days |
| `createdAt` | When the voice was added (ISO 8601) |
| `ownerNickname`, `ownerUserId` | The creator's name and user ID, when the creator has a public profile |
| `stats` | `usageCount` (all time) and `usageCount7d` (last 7 days) on library voices; `popularRank` and `trendingRank` for the top 10 |

Fields without a value are left out. Every voice endpoint returns this shape.

A published voice also has a public page: `https://www.lazybird.app/voices/{id}`.

### Get one voice

```http
GET /voices/{voiceId}
```

Returns `{ "voice": { ... } }` for any public voice or one of your own private voices.

## Generate speech

```http
POST /generate-speech
Content-Type: application/json
```

| Field | Type | Required | Notes |
|---|---|---:|---|
| `voiceId` | string | Yes | Voice `id` from `/voices` |
| `text` | string | One of | Plain text. Special characters are escaped for you. |
| `ssml` | string | One of | SSML document, see [SSML](#ssml) |
| `settings` | object | No | See below |
| `phone` | string | No | `pcm` or `mulaw`: an 8 kHz mono WAV for phone systems (voicemail, phone menus) instead of an MP3. `mulaw` is G.711 µ-law. |
| `timestamps` | boolean | No | Time every word of the speech. On unless `false`; the words come back only with `Accept: application/json`. |

Send exactly one of `text` and `ssml`, and not an empty one; anything else is a `400`. So is any field not listed here, in the body or in `settings`.

Settings (all optional):

| Field | Type | Notes |
|---|---|---|
| `speed` | number | `1` is normal. `0.8` is slower, `1.2` faster. Must be greater than `0`. |
| `pitch` | number | `1` is the default. Must be greater than `0`. |
| `volume` | number | `1` is the default. `0` or greater (`0` is silent). |
| `style` | string | A value from the voice's `styleList`, e.g. `cheerful`, `sad`, `whispering`. Other values are ignored, together with `styleIntensity`. |
| `styleIntensity` | number | Strength of `style`. `1` is the default; the closest level the voice has is used. |
| `locale` | string | Language and accent to speak in, for any voice, as a locale with a region, e.g. `es-ES`, `ja-JP`. A bare `es` is a `400`. |
| `instruction` | string | How the speech is acted, in a few words, e.g. `whispering, nervous`. Never spoken. Up to 200 characters; brackets are dropped, and one without words is a `400`. |
| `effect` | string | A sound effect on the finished speech: `robot`, `deep`, `monster`, `echo` (a large hall), `radio` (a walkie-talkie) or `phone` (a phone call). Leave it out for plain speech. |

Success: `200`, `Content-Type: audio/mpeg`, body = MP3 bytes; with `phone`, `Content-Type: audio/wav` and WAV bytes. Failure: a JSON error (see [Errors](#errors)). Always check the status before writing the body to a `.mp3` file.

Send `Accept: application/json` and the answer is a JSON body instead — the one way to get the word timings, since an audio file has nowhere to carry them:

```json
{
  "audioUrl": "data:audio/mpeg;base64,SUQzBAAAAAA...",
  "duration": 1.68,
  "timestamps": [
    { "text": "Hello", "start": 0.08, "end": 0.42 },
    { "text": "from", "start": 0.42, "end": 0.66 },
    { "text": "Lazybird.", "start": 0.66, "end": 1.44 }
  ]
}
```

`audioUrl` is the same audio as the file answer, as a `data:` URL; `duration` is its length in seconds, and `start` and `end` are seconds from the start of the audio.

```http
POST /generate-speech
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{
  "voiceId": "tgJ2Hes6DauwTg8kFrRPLN",
  "text": "Hola, este audio usa una configuración regional en español.",
  "settings": { "locale": "es-ES", "speed": 0.95 }
}
```

Give the request a long timeout (120–300 s), check the status code first, then save the response body as the `.mp3` file.

## SSML

Only a small, strict subset is accepted. Anything else returns `400 Invalid SSML: ...`.

| Element | Rules |
|---|---|
| `<speak>` | Required root element |
| `<break time="..."/>` | Must be empty. `time` is a number followed by `ms` or `s`, greater than 0 and at most `60s`. Without `time` it defaults to 1s. No other attributes. |
| `<phoneme alphabet="ipa" ph="...">word</phoneme>` | `alphabet` must be `ipa`, and `ph` must be non-empty. The content must be plain text and non-empty. |
| `<sub alias="...">word</sub>` | Says `alias` in place of the word. `alias` must be non-empty, and no other attributes. The content must be plain text and non-empty. |

`<prosody>`, `<emphasis>`, `<say-as>`, `<voice>`, `<audio>`, `<p>`, `<s>` and `<lang>` are **not** supported. For rate, pitch and volume, use `settings`.

The document must be valid XML: escape `&` as `&amp;`, and `<` and `>` in text as `&lt;` and `&gt;`. Inside JSON, escape the double quotes around attributes:

```json
{
  "voiceId": "tgJ2Hes6DauwTg8kFrRPLN",
  "ssml": "<speak>Welcome back. <break time=\"700ms\"/> Today we talk about <phoneme alphabet=\"ipa\" ph=\"ˈkæʃ\">cache</phoneme> design.</speak>"
}
```

Building the JSON with a library (`json.dumps`, `JSON.stringify`) avoids quoting mistakes.

## Code examples

Python (standard library only):

```python
import json, urllib.request

# api_key: load it from your app's config or secret store; never hard-code it.
def lazybird_tts(api_key: str, text: str, voice_id: str, out_path: str, settings: dict | None = None) -> None:
    body = {"voiceId": voice_id, "text": text}
    if settings:
        body["settings"] = settings
    req = urllib.request.Request(
        "https://api.lazybird.app/v2/generate-speech",
        data=json.dumps(body).encode(),
        headers={"X-API-Key": api_key, "Content-Type": "application/json"},
        method="POST",
    )
    # urlopen raises HTTPError on 4xx/5xx; e.read() holds the JSON error
    with urllib.request.urlopen(req, timeout=300) as resp, open(out_path, "wb") as f:
        f.write(resp.read())

lazybird_tts(api_key, "Hello from Lazybird.", "tgJ2Hes6DauwTg8kFrRPLN", "hello.mp3")
```

Node.js 18+:

```js
import { writeFile } from "node:fs/promises";

// apiKey: load it from your app's config or secret store; never hard-code it.
async function lazybirdTts(apiKey, text, voiceId, outPath, settings) {
  const res = await fetch("https://api.lazybird.app/v2/generate-speech", {
    method: "POST",
    headers: { "X-API-Key": apiKey, "Content-Type": "application/json" },
    body: JSON.stringify({ voiceId, text, settings }),
    signal: AbortSignal.timeout(300_000),
  });
  if (!res.ok) throw new Error("Lazybird " + res.status + ": " + (await res.json()).error);
  await writeFile(outPath, Buffer.from(await res.arrayBuffer()));
}

await lazybirdTts(apiKey, "Hello from Lazybird.", "tgJ2Hes6DauwTg8kFrRPLN", "hello.mp3");
```

For browser apps, call your own backend endpoint, which calls Lazybird with the key. Never call Lazybird from the browser with the key.

## Long scripts

- There is no hard length cap, but generation time grows with length. In one test, 3,000 characters took ~45 s and returned ~4 minutes of audio. Use long timeouts (120–300 s).
- For long narration, split the script into chunks of up to ~3,000 characters on paragraph or sentence boundaries. Generate the chunks in order, or a few in parallel, then concatenate them:

Join the parts in order with any audio editor or with ffmpeg's concat demuxer (one `file` line per part, then `ffmpeg -f concat`).

- Keep the same `voiceId` and `settings` for every chunk so they sound consistent.
- Cost is one credit per character, so check `GET /me` → `credits.remaining` first.

## Clone a voice

```http
POST /voices
```

Creates a private cloned voice from a clean 10–30 second recording of one speaker, with no music or background noise. A sample shorter than 3 seconds is rejected.

Only clone a voice that is the user's own, or whose speaker agreed to it (see the [Acceptable Use Policy](https://www.lazybird.app/acceptable-use)). Ask the user to confirm this before cloning a real person's voice, then send `rightsConfirmed: true`. It is recorded on the voice. Never clone a voice to impersonate someone or mislead listeners.

Upload a file as multipart (`name` and `sample`, MP3, WAV or OGG, up to 20 MB):

```http
POST /voices
X-API-Key: YOUR_API_KEY
Content-Type: multipart/form-data

name=Narrator, rightsConfirmed=true, sample=<the audio file>
```

Or send JSON with a publicly reachable `sampleUrl`:

```http
POST /voices
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{"name":"Narrator","sampleUrl":"https://example.com/sample.wav","rightsConfirmed":true}
```

- Send `sample` or `sampleUrl`, not both.
- `rightsConfirmed` is optional, but send it once the user has confirmed they may clone the voice. A voice the user designed with `POST /voices/design` is theirs to clone.
- Returns `201 { "voice": { ... } }`, with `scope: "user"` and `published: false`.
- Each cloned voice uses a voice slot: 3 on free, 10 on creator, unlimited on pro and max. There is also a monthly creation cap (3 on free, 50 on creator). Hitting either returns `422`. Deleting a voice frees its slot but not the monthly creation.
- Generate with it like any other voice: `"voiceId": voice.id`. To speak another language, set `settings.locale`.

## Design a voice

```http
POST /voices/design
```

Generates a brand-new voice from a description of who is speaking, and returns a sample of it speaking `text`. The description itself is never spoken.

| Field | Required | Notes |
|---|---:|---|
| `description` | Yes | Up to 500 characters: age, gender, pitch, energy, accent, emotion |
| `text` | Yes | Up to 1000 characters, the line the sample says |
| `language` | No | Locale of `text`, e.g. `en-US`. It's detected when omitted. |
| `seed` | No | 0–2147483647. Omit it for a new random voice. |

```http
POST /voices/design
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{"description":"A calm, deep-voiced middle-aged British man, warm documentary narrator","text":"Deep in the forest, the old oak has stood for three hundred years."}
```

```json
{ "sampleUrl": "https://cdn.lazybird.app/users/.../voice-design-....mp3", "seed": 1257365475, "duration": 4.2 }
```

- Each design costs credits equal to the length of `text`, with a minimum of 50.
- Designing does **not** create a voice or use a slot. Let the user audition `sampleUrl`, and try again without `seed` for a different voice.
- The same `seed`, description and text reproduce the same voice.
- To keep a design, clone it: `POST /voices {"name":"Narrator","sampleUrl":"<sampleUrl>"}`.

## Edit, publish, preview and delete a voice

These work on your own voices only.

Edit: send only the fields to change.

```http
PATCH /voices/abc123
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{"name":"Narrator","description":"Deep, calm narrator","labels":["Narrator","Male"],"language":"en-US","avatarUrl":"https://example.com/avatar.png"}
```

| Field | Notes |
|---|---|
| `name` | Display name |
| `description` | Short text on the voice card, such as the character or show |
| `labels` | Replaces all labels. Allowed: `Male`, `Female`, `Child`, `Young Adult`, `Adult`, `Elder`, `Narrator`, `Audiobook`, `Podcast`, `Character`, `Celebrity`, `Streamer`, `Advertising`, `Anime`, `ASMR`, `Customer Service`, `Documentary`, `Education`, `Horror`, `Kids`, `Meditation`, `News`, `Sleep`, `Storytelling`, `Trailer`, `Calm`, `Deep`, `Energetic` |
| `language` | Locale such as `en-US` or `es-MX`. `""` clears it. Changing it clears the preview clip. |
| `avatarUrl` | Public PNG, JPEG or WebP URL |

- To upload a local avatar, send multipart with an `avatar` file (up to 5 MB). Text fields can go in the same form, with `labels` comma-separated: `-F "avatar=@avatar.png" -F "labels=Narrator,Male"`.
- Avatars are cropped to 200×200. Send a file or `avatarUrl`, not both.
- Unknown fields are rejected with `400`.
- Returns `{ "voice": { ... } }`. Edits to a published voice show up publicly right away.

Replace the sample a voice is cloned from, keeping its id:

```http
PUT /voices/{voiceId}/sample
```

```http
PUT /voices/abc123/sample
X-API-Key: YOUR_API_KEY
Content-Type: multipart/form-data

sample=<the audio file>, rightsConfirmed=true
```

- Send `sample` (multipart, MP3/WAV/OGG up to 20 MB) or JSON `{"sampleUrl":"https://..."}`, under the same rules as cloning: one speaker, 10–30 seconds, 3 seconds at the very least.
- `rightsConfirmed` is required when the voice is published, because everyone using it hears the new sample.
- The voice keeps its id, name, settings and page; speech made from then on uses the new sample, and the preview clip is cleared.
- Counts as one voice creation against the monthly limit, but takes no extra slot. Returns `{ "voice": { ... } }`.

Publish or unpublish:

```http
POST /voices/{voiceId}/publish
POST /voices/{voiceId}/unpublish
```

- Publishing adds the voice to the public library (`scope: "community"`), where anyone can find and use it, and gives it a page at `https://www.lazybird.app/voices/{voiceId}`.
- Set the name, description, labels, language and avatar first, because that is what people see.
- Unpublishing makes the voice private again.
- Both return `{ "voice": { ... } }`.

Preview clip:

```http
POST /voices/{voiceId}/preview
```

- Returns `{ "previewUrl": "https://...mp3", "duration": 4.2 }`, the voice speaking its `previewText`.
- The first call renders the clip, charged to the voice owner's credits. Later calls return the stored clip, without `duration`.

Delete:

```http
DELETE /voices/{voiceId}
```

Returns `{ "deleted": true }` and frees the voice slot. The voice's processed sample, preview clip and avatar are deleted too.

## Projects and video

A project is a voiceover script, optionally on a video canvas with pictures, video clips, text, shapes, music and animations. It is what the Lazybird Studio edits, so a project made through the API opens there too (`projectUrl`). Speech uses the same credits as `/generate-speech`.

The flow: `POST /projects` → `PATCH /projects/{projectId}` with changes → `POST /projects/{projectId}/speech` → `POST /projects/{projectId}/preview` to look at the picture → `POST /projects/{projectId}/exports`, poll the export → `POST /projects/{projectId}/share`.

### Create, list, read, duplicate, delete

```http
POST /projects                          {"name": "Product launch ad"}   → 201 { project }
GET /projects   (query: q, limit, cursor)   → { projects, total, nextCursor? }
GET /projects/{projectId}                → the whole project
POST /projects/{projectId}/duplicate     {"name"?}                       → 201 { project }
DELETE /projects/{projectId}
```

- A project summary has `id`, `name`, `kind` (`audio`, or `video` once it has a picture), `voiceIds`, `firstLine`, `version`, `thumbnailUrl`, `projectUrl`, `createdAt`, `updatedAt`. `limit` is 1–100 (default 20); send `nextCursor` back as `cursor`.
- A new project has one empty voiceover block.
- `GET /projects/{projectId}` returns the voiceover in order (each block's `id`, `start`, `duration`, voice, settings, pauses, `text` and `speech` state), the voices it uses, the canvas, tracks, timeline blocks (elements, video, images, audio), animations, styles, variables and uploads. `speech` is `has speech`, `speech being made`, `needs speech`, `speech failed` or `empty`. When speech stopped because the account ran out of credits, the read has `outOfCredits` with a `message` and an `upgradeUrl`.

### Change a project

```http
GET /projects/change-schema     (no key needed)
GET /projects/video-guide?topic=pieces
PATCH /projects/{projectId}     {"changes": [ ... ]}
```

`GET /projects/change-schema` returns `{ description, changes, guide }`: the JSON Schema of every change and a guide to building the picture and sound (the shape of every block, animation, canvas, style, font and variable, with examples and timing craft). Read the guide before the first `add_block`. `GET /projects/video-guide` returns `{ topics, guide }`: with `topic`, the guide for one kind of video or one part of it (`pieces` lists every ready-made look and piece).

`changes` is a list of up to 200, applied in order, all or none:

| Actions | What they change |
|---|---|
| `update_project` | `project`: `name`, details, master volume, `autoGenerate` (make speech after each edit) |
| `insert_voiceover`, `update_voiceover`, `move_voiceover`, `delete_voiceover` | Voiceover blocks (`text` up to 5,000 characters, or `ssml`; `voiceId`; `voiceSettings` `speed`/`pitch` 0.5–1.5, `volume`, `style`; pauses before and after) and pauses (`pause` in seconds). Place with `after` or `before`, else at the end. |
| `add_block`, `update_block`, `delete_block` | Text, shapes, SVG, images, video clips and audio on the timeline |
| `add_animation`, `update_animation`, `delete_animation` | Animations and transitions |
| `set_canvas` | `width`, `height` (even, 16–4096), `fps` (24, 25, 30, 60), `background` |
| `set_style`, `delete_style`, `set_font`, `delete_font`, `set_variable`, `delete_variable` | Style classes, uploaded fonts and editable variables |
| `set_script`, `delete_script` | `script`: `{id, code}`, custom JavaScript with GSAP that only the video export runs (not the Studio preview); see the guide's "Custom scripts" |

Give a new item a `ref`; later changes in the same request use the ref as its id. A two-voice dialogue:

```json
{"changes": [
  {"action": "insert_voiceover", "ref": "q", "text": "Ever wished your videos could talk?", "voiceId": "VOICE_A"},
  {"action": "insert_voiceover", "ref": "a", "after": "q", "text": "Now they can, in any voice you like.", "voiceId": "VOICE_B"},
  {"action": "insert_voiceover", "after": "a", "pause": 0.4}
]}
```

The response has `changed`, a `summary`, `ids` (each ref's new id), `speechBlockIds` (speech already being made, with `autoGenerate`) and `needSpeechBlockIds`. Blocks whose text, voice or settings change need speech again.

### Make speech

```http
POST /projects/{projectId}/speech   {"blockIds"?: [...], "regenerate"?: true}   → 202 { requested }
```

Makes speech for every block that needs it, or only `blockIds`; `regenerate: true` also redoes blocks that have speech. Poll `GET /projects/{projectId}` every few seconds until no block is `speech being made`. Then each block has its `start` and `duration`: time the picture to them.

### Speech as a file

```http
POST /projects/{projectId}/speech/file   {"blockIds": [...]}   → { url, expiresAt, seconds, blocks }
```

A link to the blocks' own speech as one mp3, for anything that wants a URL rather than bytes — a player, a lipsync service, a download. Name up to 50 blocks: they come out in the project's own order, with its silences between them, whatever order you list them in, and a block that still needs speech is made first, which spends the credits making it would have spent.

```json
{
  "url": "https://api.lazybird.app/speech-files/v1/7f3c….mp3?token=…",
  "expiresAt": "2026-12-18T09:12:44.000Z",
  "seconds": 11.84,
  "blocks": [
    {"blockId": "intro", "start": 0, "duration": 4.32},
    {"blockId": "offer", "start": 5.32, "duration": 6.52}
  ]
}
```

The link carries its own access, so whoever holds it fetches the file without an API key of their own, and it works with `Range` requests. It lasts 30 days, and every fetch gives the file another 30 — speech someone is still playing never goes away under them. `blocks` says where each block landed in the file, measured on the audio itself, so captions and cuts line up with what is said.

### Render an export

```http
POST /projects/{projectId}/preview   {"times": [0.5, 3, 7.2]}               → { frames, problems }
POST /projects/{projectId}/exports   {"type": "video", "format": "mp4"}   → 202 {"export": {...}}
GET /projects/{projectId}/exports                                         → { exports }
GET /projects/{projectId}/exports/{exportId}                              → {"export": {...}}
```

| `type` | `format` | Options |
|---|---|---|
| `video` | `mp4`, `mov`, `webm` | `width` and `height` together (even, 16–4096) to render at another size; the canvas's by default. `webm` leaves the canvas's background see-through, and so does `mov` with `"transparent": true` |
| `audio` | `mp3`, `wav`, `ogg` | `phone` (`pcm` or `mulaw`) with `wav`: an 8 kHz mono WAV for phone systems |
| `transcript` | `txt`, `docx`, `srt`, `vtt` | `srt` and `vtt` are timed subtitles |

- `allowMissingSpeech: true` exports even though some blocks have no speech (they are silent). Without it, every block needs speech, and a video needs a picture: otherwise the export is refused with a message saying what's missing.
- An export has `id`, `projectId`, `type`, `format`, `resolution`, `phone`, `status`, `url`, `projectVersion`, `createdAt`, `updatedAt`. `status` is `exporting`, then `completed` (with `url`) or `failed`. Files are kept for 90 days, then `expired` without a `url`. `projectVersion` is the project `version` it rendered.
- Each account renders a few exports at a time and a limited length of output a day, counted in seconds of the rendered file, with video counted apart from audio; a transcript counts only toward exports at a time. Past either: `429` with `Retry-After` (also `retryAfterSeconds` in the body). Wait; don't retry in a loop.
- Video export includes 5 min a day on Free and 20 min on paid plans; past that, 1 video credit per 10 s of video, taken at the start and refunded if the export fails. Short of credits: `422`, `code` `video_credits_limit`, with `upgradeUrl`. Audio and transcripts are free.
- Custom scripts: exporting needs a verified email and at least 1 video credit. Each second of video may use 40 s of computing and 10 s of waiting (+1 min to start) for free; each second over costs 1 video credit. A render with no new frame for 30 s, or whose overrun reaches the credits left, is stopped; a render its scripts freeze or crash fails and pays for the time it used. The failed export says why in `error`.

### Upload media

```http
POST /projects/{projectId}/uploads/from-url        {"url", "name"}                            → 201 { upload }
POST /projects/{projectId}/uploads                 {"fileName", "type", "size"}               → 201 { upload, uploadUrl, uploadFields }
POST /projects/{projectId}/uploads/{uploadId}/finalize                                        → { upload }
GET /projects/{projectId}/uploads                                                             → { uploads }
```

- `from-url` copies a stock result or another Lazybird file (`cdn.lazybird.app`, Pexels or Pixabay URLs). Other sites are refused (`400 Unsupported asset URL`): download the file and upload it.
- A local file: `POST .../uploads` with `type` `image`, `video` or `audio` and `size` in bytes. Then POST a multipart form to `uploadUrl`, without the API key: each of `uploadFields` as a field, in order, then the file as `file`. The form works for an hour. Then `finalize`.

```http
POST <uploadUrl>
Content-Type: multipart/form-data

one field for each entry of uploadFields, in order, then the file as "file"
```

- A file is up to 100 MB, and uploads share the plan's storage. On the free plan every asset, uploaded or made, is kept for 90 days.
- An upload has `id`, `name`, `type`, `source` (`upload`), `url`, `status`, `projectId`, `thumbnailUrl`, `duration` (video, audio), `width` and `height` where known, `size`. Use its `url` in `add_block`.

### Assets

```http
GET /assets?projectId=&type=&source=&q=&limit=&cursor=                                        → { assets, total, nextCursor? }
```

- Every file the account has, newest first, in one list: its uploads (`source: upload`), the clips, stills and songs its jobs made (`generated`), and its finished video and audio exports (`export`). Each is shaped like an upload, with its `source`.
- `projectId` lists one project's own: its uploads and its exports. Made media belongs to the account, not a project.
- `type` is `image`, `video` or `audio`, or several apart by commas (`image,audio`); `q` matches words in the name (a made clip's name is its prompt, an export's its project's name). `limit` is 1–100 (default 20); send `nextCursor` back as `cursor` for the next page.
- `status` is `ready`, or `expired` once its file is gone: any of a Free plan's assets, or an export, after 90 days.
- A finished job names its asset as `assetId`, and so does a finished video or audio export. A job made in the Studio for a project (the agent's, or a piece's take) also names it as `projectId`.

### Stock media and music

```http
GET /stock/images   (query: q, page)   → { results }
GET /stock/videos   (query: q, page)   → { results }
GET /music   (query: q, instrumental, minDuration, maxDuration, page, limit)   → { tracks }
GET /stock/icons    (query: q, kind=icon|logo, color, page)   → { results }
POST /websites      { "url" }   → a public page's pictures, logo, words, colours and typefaces (30 an hour)
POST /timing        { "url", "find": "beats"|"cuts", "start"?, "duration"? }   → { beats } or { cuts }
```

- Each stock result has its preview and a `block` ready for `add_block`: give it a `startTime` (and a `duration`). Its URL can be used directly, or copied into the project with `from-url`.
- Music `limit` is 1–25 (default 10); durations are in seconds. Each track has `title`, `artist`, `duration` and `cdnUrl`: use it as the audio block's URL, with `intrinsicDuration` set to the track's length. Keep music well under the voice.

### Share

```http
POST /projects/{projectId}/share   → { url }
```

A link anyone can open to watch or listen, the same each time. It plays the latest MP4 (or MP3 for a voiceover) while that export matches the project, otherwise a live preview: export after the last change to share the finished file.

### Team API keys

A team API key calls only what its scopes allow: `projects:read`, `projects:write` and `exports` for projects, `jobs` for the job and avatar routes, next to `speech`, `voices:read` and `voices:write`. Personal keys can call everything.

## Jobs: clips, avatars, stills, songs and readings

Everything the GPU workers make besides speech is one resource. `kind` names the work, `input` is what that kind takes, and the job is answered the moment it is queued — a render is never waited on in a request.

```http
POST /jobs                                    {"kind", "input", "pool"?}   → 202 { job }
GET /jobs   (query: kind, status, limit, cursor)   → { jobs, nextCursor? }
GET /jobs/{jobId}                                                          → { job }
DELETE /jobs/{jobId}                                                       → { job }   (cancels it)
```

### Kinds

| `kind` | What it makes | `input` | Costs |
|---|---|---|---|
| `video` | A clip from the words, or from the picture they bring to life | `prompt`, `imageUrl`? (the frame it opens on; with none the words alone make it, on `width`+`height`'s shape, 16:9 otherwise), `seconds`? (up to 60, its pinned audio's length or 5 otherwise; a clip with `pinnedAudioUrl`, `speech`, `lastFrameUrl` or `pinnedFrames` runs at most 10), `lastFrameUrl`?, `pinnedAudioUrl`? or `speech`? (`{projectId, blockIds}`), `pinnedFrames`? (`[{imageUrl, seconds}]`), `sound`? (on unless turned off), `resolution`? (`480p`\|`720p`\|`1080p`), `model`? (`h3`\|`h3-lite`), `addons`? (`[{name: "motion"}]`, `[{name: "dance"}]`, `[{name: "realism"}]`, any of them together) | On `h3`: 1 video credit a second at `720p` and `1080p`, half at `480p`. On `h3-lite`: half of that |
| `avatar` | One of your avatars speaking a clip | `avatarId` (from `/avatars`), what it says — `text` (+ `voiceId`?, the avatar's own voice otherwise; charged as speech), `audioUrl` or `speech` (`{projectId, blockIds}`), `firstFrame`? (`{stillId}`, one of the avatar's `stills`, `{imageUrl}`, a picture of the same person, or `{jobId}`, an earlier clip to carry on from), `instructions`? (≤50 `{instruction, seconds \| start+end, words?}`), `pinnedFrames`? (≤16 `{start, end, stillId \| imageUrl?, instruction?, words?}`, ≤10 s each, no overlaps), `resolution`? (`480p`\|`720p`\|`1080p`), `addons`? (`[{name: "realism"}]`, on by itself for a real photo's avatar when the clip has no `instructions` or `pinnedFrames`; `[]` turns it off) | 0.5 video credits a second at `480p`, 1 at `720p`, 2 at `1080p`, as long as what it says |
| `avatar-setup` | An avatar, from a picture of the person (`POST /avatars` submits it) | `name`, `imageUrl` | 10 credits |
| `image` | A still, from a prompt and any reference pictures | `prompt`, `imageUrls`? (up to 4, referred to as "image 1", "picture 2"), `width`+`height`?, `addons`? (`[{name: "realism"}]`) | 3 credits |
| `music` | A song, from a style and lyrics, or an instrumental | `style`, `lyrics` (`[verse]`/`[chorus]` sections); `instrumental: true` for no vocals (`lyrics` optional: section tags alone, or none) | 10 voice credits a second delivered, up to 300 s |
| `map` | A silent clip of an animated map: the globe, then stop to stop with the route drawn, down to the last one's streets | `stops` (1–10 `{lat, lng, label?, zoom?}`, in order), `seconds`? (4–60, 12 otherwise), `width`+`height`?, `style`? (`dark`\|`light`), `color`?, `route`? | 10 **voice** credits a second |
| `3d` | A silent clip of a three.js scene you write, drawn on a GPU | `script` (an ES module, see the **lazybird-video** skill), `files`? (≤20 `{name, url}`), `seconds`? (≤60, 5 otherwise), `width`+`height`?, `transparent`? (a see-through background, in a WebM) | 10 **voice** credits a second |
| `image-cutout` | A picture without its background: a person, an animal, a product | `imageUrl` | 100 **voice** credits |
| `video-cutout` | A video without its background, its sound kept, in a see-through WebM | `videoUrl` (≤60 s) | 10 **voice** credits a second |
| `voice-change` | A recording said again in another voice, its timing and delivery kept | `audioUrl`, `voiceId`, `singing`? | 10 **voice** credits a second, ≤300 s |
| `stems` | A recording pulled apart: the voices, and everything else | `audioUrl` | 2 **voice** credits a second, ≤1 h |
| `speakers` | Who speaks when | `audioUrl`, `speakers`? | free |
| `transcript` | Speech to text, with word timings | `audioUrl`, `language`?, `timestamps`? (words are timed unless `false`) | 2 **voice** credits a second |
| `timings` | Word timings for text you already have | `audioUrl`, `text`, `language`? | free |
| `faces` | The faces in a picture, with boxes | `imageUrl` | free |
| `safety` | Whether a picture is safe to publish | `imageUrl` | free |
| `language` | The languages a clip is spoken in, likeliest first | `audioUrl` | free |

How a kind is rendered — the model, the steps, the quality setting — is Lazybird's to pick and to keep tuning, so `input` takes the fields above and nothing else: an unknown one is a `400`.

- Media URLs (`imageUrl`, `audioUrl`, `imageUrls`, `pinnedAudioUrl`) are public links the workers fetch: a project upload's `url`, a `/stock/*` or `/music` result, a `/generate-speech` file you hosted, or any other public URL.
- `speech` on a `video` or `avatar` job is the account's own voiceover instead of an `audioUrl`: `{"speech": {"projectId": "…", "blockIds": ["intro", "offer"]}}`. The blocks' takes are used as they are, in the project's order and with its silences between them, and a block that still needs speech is made first — nothing to export, host or hand over. The job comes back with its `speech`, saying where each block landed in what was said, so captions and cuts line up with the clip.
- On an `image` or `video` job, `width` and `height` go together or not at all. Leave them out and the render keeps the source picture's aspect. On a `video` job they are the shape of a clip made from the words alone: a clip that opens on `imageUrl` comes out on that picture's shape, and asking for both is refused.
- `resolution` on a `video` or `avatar` job is the size it is delivered at: `480p`, `720p` (the default) or `1080p`. It names the clip's short side, and the long side follows the shape of the picture it came from — a 16:9 picture is 854×480, 1280×720 or 1920×1080, an upright one 480×846, 720×1280 or 1080×1920. The clip arrives at the resolution it asked for whatever went in, so you never get back a size you did not ask for.
- `model` on a `video` job is what it is made on: `h3` (the default) gives sharper detail and smoother motion; `h3-lite` is quicker and costs half as much: half a video credit a second at `720p` and `1080p`, a quarter at `480p`.
- `addons` on a `video` job steers it on top of its model, each as `{name}`: `{name: "motion"}` for people moving naturally through spins, turns and full-body action, `{name: "dance"}` for dancing, `{name: "realism"}` for a real photo's natural skin and candid look instead of the glossy one; any of them together. An `avatar` or `image` job takes `{name: "realism"}` too.
- Each resolution is rendered at its own size rather than one render written out three ways, so the rate follows what it takes to make. Nothing renders above 720p: a larger picture is kept whole as the reference it is, and the render runs on a copy cut to size. `1080p` takes those frames through an upscaler on the way out, so the clip carries real detail at the size it is delivered at rather than being stretched to it, at the `720p` rate. `480p` is drawn on a canvas of its own size, a fraction of the pixels, and costs half the `720p` rate.
- An avatar made from a picture smaller than we render at is drawn at that picture's size and taken up to the resolution asked for on the way out. It still arrives at that resolution; the picture simply has less detail to carry into it.
- Asking for the same `video`, `image` or `music` twice is two tries at it, charged twice. The same `avatar` job again is the clip you already have, charged once.
- The renders spend video credits, which are their own balance, not the characters speech uses. `pool` picks which: `priority` (rented GPUs that start the job now) or `offpeak` (our own GPUs while they are idle, with no promise about when it starts). Left out, the job goes to priority when its credits cover it and to off-peak when they don't; the job's `pool` says which. Out of credits in the pool named, or in both when none is, is a `422` with an `upgradeUrl`.
- A song is the exception: it spends the credits speech spends, 10 characters for every second of music. `pool` still picks the GPUs it runs on. A song's length is its own, so while it is written it holds what the longest one costs (3,000) and gives back what it didn't deliver. Fewer than that left is a `422` with an `upgradeUrl`.
- A job is charged on what it delivered: the clip's own seconds, the song's own length, the one still. A clip never costs more than it held when it started. A job that fails or is cancelled costs nothing.

### The job object

```json
{
  "id": "4nR2bXq...", "kind": "video", "status": "completed", "pool": "priority",
  "input": { "prompt": "the logo spins", "imageUrl": "https://cdn.lazybird.app/..." },
  "output": { "url": "https://cdn.lazybird.app/...mp4", "seconds": 6, "width": 832, "height": 480 },
  "credits": 6, "createdAt": "2026-01-09T10:02:11.000Z", "updatedAt": "2026-01-09T10:04:52.000Z"
}
```

- `status` is `queued`, then `running`, then one of `completed`, `failed` and `cancelled`. A finished job stays as it finished.
- `output.url` is the file the render, still or song landed in, for those four kinds. The readings answer in `output.data`: `transcript` and `timings` give the text and its word timings, `faces` the boxes it found, `safety` `nsfw` with its score, `language` the languages it heard, best first. A finished `avatar` or `video` clip also has `output.lastFrameUrl`, its last frame as a picture, for the next clip to open on (`firstFrame: {jobId}`, or a `video` job's `imageUrl`).
- `error` says why a failed job failed. `credits` is what it was charged.
- `GET /jobs` lists your own jobs, newest first: filter with `kind` and `status`, page with `limit` (1–100) and the response's `nextCursor` as `cursor`.

### Being told when a job is done

Jobs are not polled. Every change to one — queued, running, and how it ended — is published on your realtime channel, so a client is told the moment its render lands:

```js
// Server-side (Node, with the `ws` package): the key travels in a header, never in the URL.
// apiKey comes from your app's own config
import WebSocket from "ws";
const headers = { "X-API-Key": apiKey };
const { userId } = await (await fetch("https://api.lazybird.app/v2/me", { headers })).json();
const socket = new WebSocket("wss://api.lazybird.app/ws", { headers });
socket.on("open", () => socket.send(JSON.stringify({ type: "subscribe", channels: ["user:" + userId] })));
socket.on("message", (data) => {
  const { type, message } = JSON.parse(data.toString());
  if (type !== "message" || message.type !== "media_job_updated") return;
  const job = message.job;        // the whole job, as POST /jobs returned it
  if (job.status === "completed") console.log(job.id, job.output.url);
});
```

Keep API keys out of browsers: a browser `WebSocket` can't set headers, so connect from your server.

The channel also carries `project_export_updated` for renders of a project. `GET /jobs/{jobId}` is there for a client that can't hold a socket open (a script, a serverless function): read the job once the work is likely done, not in a tight loop.

### Avatars

An `avatar` job names someone made first, so the people an account has speak are a list it holds rather than a face sent with every render.

```http
POST /avatars                {"name", "imageUrl", "pool"?}                 → 202 { avatar, job }
GET /avatars                                                               → { avatars }
GET /avatars/{avatarId}                                                    → { avatar }
DELETE /avatars/{avatarId}                                                 → { deleted }
```

Making one is a job like any render — the picture is stored and the avatar's first rest stills are rendered — so `POST /avatars` answers with the queued job (an `avatar-setup` kind) and the avatar, already on the account with `status` `pending` and that job's `jobId`. It turns `preparing` and then `ready` once the job lands, goes away if the job fails or is cancelled, and deleting it while pending cancels the job.

```json
{
  "avatar": {
    "id": "9Rk4mTp...", "name": "Maya",
    "imageUrl": "https://cdn.lazybird.app/users/.../maya-3f2a91c0d4.jpg",
    "status": "ready", "stillsReady": 3,
    "stills": [{ "id": "Xq2vB8...", "imageUrl": "https://cdn.lazybird.app/users/.../maya-still-0.png" }, ...],
    "createdAt": "2026-01-09T10:02:11.000Z", "updatedAt": "2026-01-09T10:02:11.000Z"
  }
}
```

- `imageUrl` is a public link to a picture of that person, up to 20 MB, and only of someone whose likeness the account may use. It is copied into the account's own storage as the avatar is made, and the avatar's `imageUrl` is that copy: the link you sent can change afterwards without changing the avatar.
- Making an avatar costs **10 video credits**, out of the off-peak pool unless `pool` says otherwise. They buy the avatar, not one render: the stored picture, and the rest stills its clips are pinned to — rendered, filled in and kept up to date for free for as long as the account keeps it.
- `status` is `pending` while the job making it runs (no `imageUrl` yet, and it can't speak), `preparing` while those first stills render and `ready` once it has them, and `stillsReady` counts them. An avatar speaks from the moment it exists: `preparing` is about how varied a long clip looks, not whether it renders. A clip pins a still every 30 s at its quietest frames, so a long one renders more first — 3 to begin with, up to 10, free.
- A clip opens on one of the avatar's `stills`, picked at random, and takes turns with the others from there. `firstFrame` picks the shot instead: `{"stillId": "…"}`, one of the avatar's `stills` (each has an `id` it keeps), after which the clip takes turns with the other stills as usual; or `{"imageUrl": "…"}`, a public link to a picture of the same person, up to 20 MB, copied into your storage for this clip. The clip stays on that picture — the avatar's stills are of its own shot — and comes out on its shape. Or `{"jobId": "…"}` carries on from an earlier `avatar` or `video` job of yours: the clip opens on that one's last frame (its `output.lastFrameUrl`), so scenes cut together without a jump. When that job was a clip of the same avatar on its own stills, this one keeps taking turns with them; otherwise it stays on that frame. The job's `firstFrameUrl` is the picture it opens on, from the moment it is queued; a still the clip renders first is there once the avatar's `stills` list it.
- `instructions` direct the acting, up to 50 of them: `{"instruction": "smiles warmly", "seconds": 0.5}` at a moment, or `start` and `end` over a stretch, with `words` — the words it falls on — to place it on what is said. `pinnedFrames` hold up to 16 stretches to a frame, none overlapping and none longer than 10 seconds: the clip is cut at `start` and `end` and comes back to that frame at both, so a gesture in between lands and settles where you want it. A pin names `stillId`, one of the avatar's stills, or `imageUrl`, a picture of the same person — the opening shot otherwise — and may carry an `instruction` and `words` for what happens in between. A direction that starts after the clip ends is a 400.
- `DELETE` lets an avatar go, picture and all; the clips already made from it stay. A deleted avatar is not refunded, and the picture can't be swapped — a new face is a new avatar.
- An account keeps up to 100 avatars and makes up to 10 a minute. The `jobs` scope covers these routes.

## Errors

Errors are JSON:

```json
{ "error": "Invalid Input: Voice not found", "name": "InputError", "details": { "voiceId": "nope" } }
```

| Status | Meaning | What to do |
|---|---|---|
| `400` | Invalid input: unknown `voiceId`, unsupported SSML, missing or unknown field, invalid `cursor`, wrong or expired login code | Fix the request using `error` and `details`. Don't retry unchanged. |
| `401` | Missing or invalid API key | Check the key the app sends in `X-API-Key`, or create a new one |
| `403` | The key is good, but this account cannot reach that project, voice or job — it belongs to someone else | Don't retry, and don't tell the user their key is broken. Check the id. |
| `422` | Plan limit: out of credits, no free voice slot, storage full, or feature not on the plan | `GET /me` to confirm, then tell the user. Give them `upgradeUrl` when the body has one, or offer `POST /checkout`. |
| `429` | Too many requests, too many exports at once, or today's render length used up | Wait `Retry-After` seconds, then retry |
| `5xx` | Server error | Retry with exponential backoff, up to 2–3 times |

`GET /status` (no key) returns `{ "status": "ok" }` when the service is up.
