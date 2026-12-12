# Chapter 045 - Add Audio, Video, and Embedded Content

## What you will learn

HTML can include audio, video, captions, and content rendered inside an embedded frame. Media should remain understandable and usable when sound is off, controls are operated by keyboard, or the media cannot load.

## Core idea

Use native media elements with controls. Provide captions for spoken video, a transcript when useful, and fallback text. Embedded documents should have a descriptive title and only the permissions they need.

## Examples

```html
<video controls width="640" poster="images/planting-preview.jpg">
  <source src="media/planting-demo.mp4" type="video/mp4">
  <track src="media/planting-captions-en.vtt" kind="captions" srclang="en" label="English">
  Your browser cannot play this video. Read the planting instructions below.
</video>
```

The `controls` attribute exposes playback controls. A caption track displays spoken dialogue and relevant sound information. Keep an equivalent explanation or transcript available when the visual content carries important information.

```html
<audio controls preload="metadata">
  <source src="media/garden-interview.mp3" type="audio/mpeg">
  Your browser cannot play this audio. Read the interview transcript below.
</audio>

<iframe src="schedule.html" title="Workshop schedule" loading="lazy"></iframe>
```

Audio controls let the listener choose whether to play. The iframe title explains its purpose. Only embed content that the page is intended to show, and avoid autoplaying media.

## Solved exercises

**Question:** Why are captions useful even when a video has audio controls?

**Answer:** Captions provide spoken and relevant audio information to people who cannot hear the audio, are in a quiet environment, or prefer to read it.

**Exercise:** Add an audio clip with controls and a fallback transcript link that points to a local page.

**Solution:**

```html
<audio controls preload="metadata">
  <source src="media/interview.mp3" type="audio/mpeg">
  Audio playback is unavailable.
</audio>
<p><a href="interview-transcript.html">Read the interview transcript</a></p>
```

## Solved coding challenge

**Challenge:** Mark up a short instructional video with controls, preview image, English captions, and a descriptive transcript link.

**Solution:**

```html
<figure>
  <video controls width="720" poster="images/compost-preview.jpg">
    <source src="media/compost-basics.mp4" type="video/mp4">
    <track src="media/compost-en.vtt" kind="captions" srclang="en" label="English" default>
    Video playback is unavailable. Use the transcript for the same instructions.
  </video>
  <figcaption>Learn the basic steps for starting a compost pile.</figcaption>
</figure>
<a href="compost-transcript.html">Read the compost lesson transcript</a>
```

## Recap

- Give people control over audio and video playback.
- Provide captions and equivalent text for meaningful media.
- Give embedded frames a clear title and avoid unnecessary permissions.

## References

- [MDN: Video and audio content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio)
