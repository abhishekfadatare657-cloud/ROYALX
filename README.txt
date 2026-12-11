ROYALX FEATURE ADD-ON PACK
Version: 1.0.0-addon
Scope: Graphics Studio + Smart Captions & Translator only
Storage: browser-local (localStorage); no cloud sync and no video downloads

WHAT IS INCLUDED
1) graphics-studio/graphics-studio.css
2) graphics-studio/graphics-studio.js
   - Adds a Graphics Studio card to Home > Quick Access.
   - Adjustments: device image selection, direct image URL, preview, opacity,
     width/height, rotation, brightness, contrast, saturation, blur, glow,
     glow color, shadow, reset and save.
   - Drag & Drop: app-page selector, still/fixed or moving/page-attached layer,
     layer ordering, preview, size and local save.
   - Local image files are resized for practical browser storage and saved as
     data URLs in this browser's localStorage. Large images may still hit the
     browser's storage quota. Keep original images separately.

3) smart-captions/smart-captions.css
4) smart-captions/smart-captions.js
   - Adds caption controls to the app's two native video-player dialogs.
   - Loads local .VTT/.SRT subtitle files into supported HTML video elements.
   - Uses browser SpeechRecognition where available and permitted.
   - Supports saved language, subtitle size/color/background/position and delay.
   - Optional translation endpoint field; no API key or third-party service is
     bundled. The endpoint must accept POST JSON {q, source, target, format}
     and return JSON with translatedText (or translation/text).

INSTALL / CONNECT TO THE EXISTING ROYALX APP
A ZIP upload to GitHub does not run its contents. Extract the two folders into
 the root of your existing ROYALX repository so paths look like:
   /graphics-studio/graphics-studio.css
   /graphics-studio/graphics-studio.js
   /smart-captions/smart-captions.css
   /smart-captions/smart-captions.js

Then make ONLY these two integration edits in index.html:

A) Inside <head>, add:
<link rel="stylesheet" href="./graphics-studio/graphics-studio.css">
<link rel="stylesheet" href="./smart-captions/smart-captions.css">

B) Immediately after the existing app.js script tag, add:
<script src="./graphics-studio/graphics-studio.js"></script>
<script src="./smart-captions/smart-captions.js"></script>

Do not replace index.html, app.js, styles.css, manifest.json, sw.js, or any
existing data. Increment the service-worker cache/version in the existing app
only if its current caching strategy requires it; do not overwrite its cache
logic blindly. After deploying, reload once online so the new files are fetched.

IMPORTANT LIMITATIONS
- This is a feature-only add-on bundle, not a replacement app ZIP and not yet
  integrated into your live GitHub repository.
- Graphics placement is rendered as a decorative image layer on supported app
  page DOM. It cannot overlay browser chrome, DRM surfaces, or protected/cross-
  origin embedded content. Still Image uses fixed viewport positioning;
  Moving Image is attached to the selected page element.
- Browser localStorage is device/browser/origin-specific. It does not sync to a
  second phone and can be cleared by browser data cleanup. Do not use private
  browsing for persistent saves.
- Smart captions cannot universally read audio from arbitrary external-site
  players, iframes, DRM/protected media, or cross-origin embeds. It does not
  bypass DRM, capture hidden streams, or download video files.
- Browser SpeechRecognition availability and supported languages vary; it is
  commonly online rather than offline. Offline recognition/translation needs
  separately installed models and an app runtime that supports them; no such
  models are bundled here.
- Existing subtitle translation requires an endpoint you control or are
  authorized to use. The endpoint's CORS and request schema must permit this
  browser call. Hinglish transliteration is not automatically guaranteed.
- Google Images search opens externally; this add-on does not scrape results.
  Only use images you own or have permission to use.

TESTING
JavaScript syntax checked with Node.js. ZIP integrity checked after packaging.
This bundle has not been tested inside your deployed ROYALX site or on your
Android browser yet. Test on a backup branch first and retain your v1.0.0 ZIP.
