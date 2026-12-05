# AMIIC Image Prompt Improver

A free browser tool by AMIIC AI. Type a rough image idea, pick the image tool, style and aspect ratio, and get one structured prompt back with subject, setting, lighting, camera, colors and mood. Anything the tool cannot know is marked as a [placeholder] for you to fill in.


[![Live demo](https://img.shields.io/badge/live-demo-brightgreen)](https://amiic-image-prompt-improver.pages.dev) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Screenshot](screenshot.png)

Live: https://amiic-image-prompt-improver.pages.dev

## Use it

Open the link above. No account or key needed.

- Pick a tool: Midjourney, DALL-E / ChatGPT, Stable Diffusion, or any image tool.
- Pick one of 7 styles and one of 5 aspect ratios (1:1, 16:9, 9:16, 4:3, 3:2).
- Midjourney prompts always end with `--ar <ratio>`. Stable Diffusion prompts always include a negative prompt line. Other tools get the ratio stated in the text.
- Buttons: Improve my prompt, Copy prompt, Refine again, 4 example chips, Light / Dark.

## How it works

AI mode uses the free Pollinations service (about one request every 45 seconds per person). Do not type private or sensitive text. If the service is busy or fails, a built-in template mode builds a structured prompt on your device instead. The page shows which mode made the result.

## Run it yourself

`index.html` is a single self-contained file. Open it in a browser, or host it on any static host such as Cloudflare Pages or GitHub Pages.

## Tested on

Chrome on desktop and a mobile emulation. All 140 combinations of tool, style and ratio in template mode, every option at least once in live AI mode, and every button. HTML, quotes, emoji and non-Latin text show as plain text. Not tested: real iPhone or Android browsers, Safari and Firefox, screen readers.

## Licence

MIT. See LICENSE.
