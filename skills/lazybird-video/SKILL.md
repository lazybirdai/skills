---
name: lazybird-video
description: Advanced motion design for Lazybird videos, through the Lazybird MCP tools or the api.lazybird.app REST API. Covers keyframes, motion paths, SVG line drawing and morphing, text split into words or letters, counters and reveals, transitions built from animations, motion blur, style classes, custom fonts and non-Latin text, variables for re-branding, 3D scenes (three.js) and animated maps, cutouts and words behind a person, and custom GSAP or canvas scripts that the export renders (particles, self-drawing charts, generative art). Also covers timing, easing and title craft. Use it alongside the lazybird-api skill, which builds the project, its blocks and its export, whenever a video needs more than placed text, footage, music and simple animations (an animated explainer, a motion-graphics ad, kinetic type, a branded template).
license: MIT
metadata:
  author: Lazybird
  version: "2.5.0"
  homepage: https://www.lazybird.app
  source: https://github.com/lazybirdai/skills
  documentation: https://www.lazybird.app/docs/api-reference
---

# Advanced Lazybird video

This skill builds on the **lazybird-api** skill's "Building a video": the work loop, canvas, media, the three kinds of block, basic animations and the export. Everything here is still `edit_project` changes. Over REST it is `PATCH /v2/projects/{projectId}` with `{"changes": [...]}`. The full schema of every change is served live by `read_video_guide`, or over REST by `GET /v2/projects/change-schema`, whose `guide` field holds it. If this skill and the live guide disagree, the live guide wins.

Tools: `read_project`, `edit_project`, `search_stock_media`, `search_music`, `add_project_file`, `search_icons`, `capture_website`, `read_timing`, `list_assets`, `start_media_job`/`get_jobs`, `share_project` and `export_project`. Look at the result with `preview_project` (REST: `POST /projects/{id}/preview`): stills at up to six moments, as the export draws them, with a list of what looks wrong. The ready-made looks and pieces, and a guide for each kind of video, are in the lazybird-api skill's "Looks, pieces and guides": use those first, and this skill for what they don't do.

## Elements in full

An element block is HTML-like: `tag`, `style` (CSS in kebab-case), `classes` (up to 16 class names from `set_style`), `attrs`, and either `text` or `children`.

**Tags:** div, span, p, h1–h6, strong, em, b, i, u, br, img, svg, g, path, circle, rect, ellipse, line, polyline, polygon, and canvas (for custom scripts).

**Attributes:**
- general: alt, title, lang, dir, aria-label, aria-hidden, role;
- media and size: src (an image URL from the project's storage), width, height;
- variables: data-var-text;
- SVG geometry: viewBox, preserveAspectRatio, d, cx, cy, r, rx, ry, x, y, x1, y1, x2, y2, points;
- SVG paint: fill, fill-rule, fill-opacity, stroke, stroke-width, stroke-linecap, stroke-linejoin, stroke-dasharray, stroke-dashoffset, stroke-opacity, clip-rule, opacity, transform.

**CSS:**
- layout: position and insets, sizes, flex and grid, padding, margin, overflow;
- colour and borders: colours and backgrounds (gradients are fine), borders, outline, border-radius, box-shadow;
- effects: opacity, visibility, transform, filter, backdrop-filter, clip-path, mix-blend-mode, object-fit;
- type: font-family, font-size, font-weight, font-style, font-variant, font-variant-numeric, line-height, letter-spacing, word-spacing, text-align, text-transform, text-decoration, text-shadow, text-overflow, white-space, word-break, overflow-wrap, vertical-align, `-webkit-text-stroke`;
- SVG: fill and stroke.

Values are plain: no `url()`, `image()`, `<`, `>`, `{`, `}`, `;`, `@`, `\` or comments. Pictures come in as image blocks, or as `img` with a stored URL. A block's own `style` never takes `transform`, `opacity` or `z-index`; use its `transform` and `z` instead. Its children may use them.

Here is an SVG path, ready for line drawing and morphing:

```json
{"action": "add_block", "ref": "swoosh", "block": {
  "type": "element", "tag": "svg", "startTime": 2, "duration": 3,
  "attrs": {"viewBox": "0 0 800 120"},
  "style": {"left": "560px", "top": "620px", "width": "800px", "height": "120px"},
  "children": [{"id": "underline", "tag": "path",
    "attrs": {"d": "M10 80 C200 20 600 20 790 70", "fill": "none", "stroke": "#ff4d4d",
              "stroke-width": "10", "stroke-linecap": "round"}}]}}
```

## Animations in full

`add_animation {animation}`: `target` (a block, or an element's child, by id or ref), `method`, `position` (seconds from the start of the target's block), `duration`, `ease`, `props`, and `fromProps` for `fromTo`. You may also give `parts`, `extras`, `keyframes` and `motionPath`. `props` is always required: send `{}` when `keyframes` or `motionPath` carry the motion. `update_animation` replaces each field you give, and `null` removes one. `delete_animation` takes the id.

- **`method`:**
  - `fromTo` needs `fromProps` and `props`;
  - `to` animates from the current values;
  - `from` animates from the given values to the current ones;
  - `set` jumps at `position`.
- **`props`:**
  - x, y, scale, scaleX, scaleY, rotation, skewX, skewY, z;
  - rotationX, rotationY, rotationZ, perspective, transformPerspective, transformOrigin;
  - opacity, visibility, autoAlpha, width, height;
  - color, backgroundColor, borderColor, borderRadius, fontSize, letterSpacing;
  - filter, clipPath, innerText, drawSVG, morphSVG.

  Numbers are pixels or degrees, and strings are plain values.
- **`ease`:**
  - `none`;
  - `power1`–`power4`, `back`, `elastic` and `bounce`, each with `.in`, `.out` or `.inOut`;
  - `circ.inOut`, `expo.in`, `expo.out`, `expo.inOut`;
  - `elastic.out(1, 0.3)`, `elastic.inOut(1, 0.3)`, `steps(1)`;
  - springs: `spring-gentle`, `spring-bouncy`, `spring-stiff`, `spring-wobbly`, `spring-heavy`.
- **`parts`** is `words`, `chars` or `children`. It runs the tween over each in turn, paired with `extras.stagger {each, from?: start|end|center|edges}`; a stagger needs parts. Words and chars split the target's own text, so target the element that holds the text, not its group. Text bound to a variable can't be split.
- **`extras`** also takes `repeat` (0–100), `yoyo`, `repeatDelay`, and `snap` (e.g. `{"innerText": 1}` rounds to whole steps).
- **`keyframes`** needs `to`: `{"keyframes": [{"percentage": 0, "props": {...}}, ..., {"percentage": 100, "props": {...}}], "easeEach"?: "..."}`. It takes 2–50 steps.
- **`motionPath`** needs `to`: `{"points": [{"x": 300, "y": -120}, {"x": 600, "y": 0}], "curviness"?: 0–3, "autoRotate"?: true}`. Points are x/y offsets, and the path starts where the target is.

```json
{"action": "add_animation", "animation": {
  "target": "underline", "method": "fromTo", "position": 0.3, "duration": 0.8, "ease": "power2.inOut",
  "fromProps": {"drawSVG": "0%"}, "props": {"drawSVG": "100%"}}}
```

**Recipes:**
- **Counter:** give the element the text `"0"`, then use `to` `{"innerText": 1250}` with `"extras": {"snap": {"innerText": 1}}`.
- **Line draw:** on a path, `fromTo` `{"drawSVG": "0%"}` → `{"drawSVG": "100%"}`.
- **Morph:** on a path, `to` `{"morphSVG": "<path data of the new shape>"}`.
- **Reveal:** `fromTo` `clipPath` from `inset(0 100% 0 0)` to `inset(0 0% 0 0)`.
- **Iris:** `fromTo` `clipPath` from `circle(0% at 50% 50%)` to `circle(75% at 50% 50%)`.
- **Punch-in or Ken Burns:** tween `scale` and `x`/`y` on a video block across its length, with `power2.inOut` or `none`.
- **Blur in:** tween `filter` from `blur(8px)` to `blur(0px)` together with `opacity`.
- **Orbit or flight:** a `motionPath` with `autoRotate`.

**Rules:**
- A block shows only within its time, so land every end state before it ends.
- Never tween `visibility` or `autoAlpha` on a block itself; fade it with `opacity`. On a child they are fine.
- Fade a block with its `effects` or with opacity tweens, not both. Don't animate a property that the block's `transition` drives while that transition runs.
- Two tweens on one property of one target must not overlap in time.

## Transitions

A block's `transition` field gives a `crossfade`, `slide`, `wipe` or `zoom` from the block that ends exactly at its start on the same track. Everything else is built from animations, and each transition should have a cause on screen:

- a card that grows past the frame into the next scene (`scale` on the card, `power3.in`);
- a colour flood of the ground in about 0.4 s while the hero stays (a full-frame shape, `clipPath` or `scaleX` from 0);
- a whip smear of 0.13–0.3 s (`x` plus `filter: blur()`, with motion blur on);
- an iris from a point (`clipPath` circle);
- a blur swap on one stage (outgoing blurs out while incoming blurs in).

Use 3–5 kinds in a video. At most a third of the seams should be hard cuts.

## Canvas, styles, fonts, variables

- **Motion blur:** `set_canvas {"motionBlur": {"shutter": 240}}`, from 0 to 720; 360 is strong. It smears fast movers along their path. Use it when things move fast or the user asks for a filmic look.
- **`set_style {style: {className, props}}`** is one class rule, used through `classes`. A second rule for the same class replaces it. `delete_style` takes the class name as its `id`. Use classes for looks shared by many elements, such as a caption style or a card.
- **`set_font {font: {family, src?, weight?, style?}}`:**
  - `weight` is "100"–"900", "normal" or "bold", and `style` is "normal" or "italic". Add one face per weight and style you use, then set `font-family` in a style. `delete_font` removes every face of the family.
  - A Google font needs only its `family` (and the `weight` you use): leave `src` out.
  - Any other font needs `src`, a font file in the account's Lazybird storage, i.e. a `cdn.lazybird.app` URL such as a font in `read_project`'s `uploads`. The public upload routes take images, video and audio only, so the user adds such a font in the Lazybird Studio.
  - Text is in DM Sans (every weight, plus italic) unless a style sets `font-family`. A family that isn't added falls back to a system font.
  - DM Sans draws Latin script only. For Cyrillic, Greek, Vietnamese, Chinese, Japanese, Korean, Arabic, Devanagari and other scripts, set a stored Noto face (e.g. Noto Sans JP) on that text.
- **`set_variable {variable: {id, type: string|color|number|boolean, label, value}}`:**
  - Variables let the user re-word and re-brand the video from the Studio.
  - Bind text with `"attrs": {"data-var-text": "<id>"}`, and write the same text as the element's `text`.
  - Use a colour or number in CSS as `var(--<id>)`.
  - For a new video, make the palette into variables (`ground`, `ink`, `accent`) and use them everywhere.
  - `delete_variable` takes the id.

## 3D scenes

A `3d` media job draws a three.js scene and lands as a clip, which goes on the timeline as any video block does: titles, captions and animations sit over it. Give the scene the ground the shot needs, or send `transparent: true` to lay it over the video: see below. Make it at the canvas's own size and for the length of its shot, up to 60 seconds.

`script` is an ES module. Its default export builds the scene once and returns the function that draws a moment of it:

```js
import { RoomEnvironment } from "three/addons/environments/RoomEnvironment.js";

export default async ({ THREE, renderer, width, height, seconds, files }) => {
  const scene = new THREE.Scene();
  scene.background = new THREE.Color("#101014");
  const pmrem = new THREE.PMREMGenerator(renderer);
  scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
  const camera = new THREE.PerspectiveCamera(35, width / height);
  const hero = new THREE.Mesh(
    new THREE.TorusKnotGeometry(1, 0.32, 240, 40),
    new THREE.MeshPhysicalMaterial({ color: "#d63010", roughness: 0.45, clearcoat: 1 }),
  );
  scene.add(hero);
  return (time) => {
    const p = time / seconds, ease = p * p * (3 - 2 * p);
    camera.position.set(0, 0.4, 10 - 3 * ease);
    camera.lookAt(0, 0, 0);
    hero.rotation.y = time * 0.5;
    renderer.render(scene, camera);
  };
};
```

- It can import from `three`, `three/addons/…` (loaders, postprocessing, text geometry), `three/webgpu` and `three/tsl`. It reaches nothing on the web: models, textures, fonts and HDRIs come in `files [{name, url}]`, and load by `files["name"]`.
- Everything moves by `time`: no clock, timer, `requestAnimationFrame` or unseeded `Math.random()`. Run a simulation once while building, into arrays, and look it up by `time`.
- `transparent: true` keeps what the scene leaves empty see-through, in a WebM: a product turning over footage, a logo over a title. Set no `scene.background`, and render straight with `renderer`: most postprocessing fills the background. For a shadow on the video itself, use a floor with `THREE.ShadowMaterial`. Exports and previews show it see-through; Safari doesn't in the Studio.
- To play a Lottie file, read the guide's `lottie` topic: it has the script.
- One hero object beats a crowd, and one camera move that ends on it beats a long orbit. Light it with an environment, a key and a rim. Keep `roughness` around 0.45 or more on metal and bloom to the brightest points, or detail burns out.
- Put words in the project's own text blocks, over the clip: they stay sharp and the user can edit them. Use 3D text only when the text is the object.
- A scene may use 3 GB of graphics memory. A script that fails costs nothing, and the job's `error` says why: fix that and send it again. Try a costly idea at 2 or 3 seconds first.

## Words behind someone, and other cutouts

A `video-cutout` job takes the background off a clip of up to 60 seconds, and an `image-cutout` job off a picture. A clip takes 10 to 20 times its length, so cut it to the seconds you need first.

- **Words behind someone:** three layers at the same time and place: the clip, the big title over it, and the clip's cutout on top, muted (`"settings": {"isMuted": true}`) and with the clip's own `fit`. Use 1 to 3 words at the height of the head and shoulders, and check in a preview that they still read.
- **Somewhere else:** lay the cutout over a picture, a colour or other footage, graded towards what is behind it.
- **A product alone:** an `image-cutout` of its photo over the brand's colour, with a soft shadow under it.
- It works best on one person clear of a plain background. Look at a few frames, and use the clip whole where hair, glass or fast motion leave marks.

## Custom scripts

Scripts cover what blocks and animations can't do on the picture itself: a particle field over footage, a chart that draws itself, generative patterns. For three.js, make a `3d` job instead. Reach for blocks and animations first. Scripts run in the export and in `preview_project`, never in the Studio or the share link's live preview: look at your script's work with `preview_project`, and tell the user they will see it once the video is exported.

- **`set_script {script: {id, code}}`:** a second `set_script` with the same id replaces the script in place, and `delete_script` takes the id. Scripts run in the order they were added, each on its own, so one that throws leaves the others running.
- **Limits:** up to 20 scripts, 50,000 characters each and 200,000 in total. The code must parse, or the change is refused.
- The code is the body of a function given these:
  - `gsap`: GSAP 3's core, without plugins. Nothing else loads: no imports, no network, no other libraries.
  - `tl`: the video's timeline. Add tweens at absolute times: `tl.to(el("dot"), {x: 400, duration: 1}, 2.5)`.
  - `el(id)`: a block or element on the picture, by its id, or by its ref from the same `edit_project` call (or the call that last set this script). Never select by `#id`, because the page's ids aren't the project's.
  - `root`: the element that holds the whole picture.
  - `duration`: the video's length in seconds.
  - `onFrame(draw)`: calls `draw(time)` with the timeline's time at every frame.
- **Draw from time alone.** Frames render out of order and on several machines, so each frame must come out the same whatever ran before it. Compute it from `time`, never from `Date.now()`, timers, `requestAnimationFrame` or state built up over earlier frames. Seed any randomness with a fixed number.
- **Drawing pixels:** in the same call as the script, add an element block holding a `canvas` child that has an `id` and `width` and `height` attributes. Then draw on `el(id)` in `onFrame`. The canvas shows only within its block's time.

```json
{"changes": [
  {"action": "add_block", "block": {"type": "element", "tag": "div", "startTime": 0, "duration": 8,
    "style": {"left": "0px", "top": "0px", "width": "1920px", "height": "1080px"},
    "children": [{"id": "sparks-canvas", "tag": "canvas", "attrs": {"width": "1920", "height": "1080"}}]}},
  {"action": "set_script", "script": {"id": "sparks", "code": "const c = el('sparks-canvas'); const g = c.getContext('2d');\nonFrame((t) => {\n  g.clearRect(0, 0, c.width, c.height);\n  for (let i = 0; i < 80; i++) {\n    const a = i * 2.39996 + t * 0.6, r = 40 + ((i * 37) % 400) + t * 30;\n    g.fillStyle = `hsl(${(i * 9) % 360} 80% 60%)`;\n    g.beginPath(); g.arc(960 + Math.cos(a) * r, 540 + Math.sin(a) * r, 4, 0, Math.PI * 2); g.fill();\n  }\n});"}}
]}
```

**What a script costs:**
- An ordinary script, even a heavy canvas or shader, renders at no extra cost. A render may use 40 seconds of computing and 10 seconds of waiting per second of video, plus a minute to start.
- Past that, each second over costs 1 video credit.
- A render stops when nothing new is drawn for 30 seconds, or when its overrun reaches the credits left. A script that freezes or crashes the page fails the export, the time it used is charged, and the failed export says why.
- An export with scripts needs at least 1 video credit left and a verified email.

## Craft

These are defaults. A reference from the user, or a beat that breaks one on purpose, wins.

**Timing**
- The voice is the clock: a visual lands on the word that says it.
- A move takes 0.3–0.6 s and is one tween.
- Exits are 40–50% shorter than their entrances, in one smooth motion.
- The next element starts when the previous one is 30–50% done. Fully sequential looks robotic; all at once looks cheap.
- Stagger letters a frame apart, words 0.06–0.12 s, list items 0.04–0.08 s.
- A line to read holds about 0.5 s plus 0.3 s per word, and the last line at least 2 s. Hold 0.3–0.75 s before a payoff.
- Contrast speeds. Shots average 1.8–3 s with motion inside them, while a demo may hold one framing for 7–10 s.

**Eases by role**
- Arrivals land on a long tail: `expo.out` or `power4.out`.
- Camera moves and colour floods ease both ways: `power2.inOut`.
- Exits and zooms that pass through the frame accelerate: `power3.in`.
- Use linear only for rotation, progress and constant speed.
- `power2.out` at 0.5 s on everything is what makes a video look generated.
- Only position and size may bounce; opacity and colour never do. Don't bounce UI.

**Titles**
- A title is 4–9% of the frame height, on one or two lines. Quiet lines are 2.5–4%. One word highlighted in the accent colour carries meaning.
- A landed title is dead still. The motion moves on to the next element, the camera or what is behind it.
- Vary the entrances: words blurring in (`blur(6px)` → 0 with opacity, 0.07 s apart, no translate); words going from light grey to ink; the whole line blurring in (8 px → 0 in 0.15 s); the letters of a name going from opacity 0.3 to 1, 0.1 s apart.
- Exit with a blur-out and fade of 0.13–0.25 s, or with the scene's move.

**Look**
- Take the palette from the brand, the user's references or the subject's own world.
- Full-screen linear gradients on dark grounds band after compression. Use a radial gradient, a solid fill, or a solid plus a local glow.
- An accent at 5% opacity disappears. Use 15–25% for atmosphere and full saturation for the focal element.
- Keep content inside the central 90% of the frame, and key text inside 80%.
- These look generated: titles that keep sliding or scaling after they land, breathing or pulsing loops standing in for motion, and every scene entering the same way.
