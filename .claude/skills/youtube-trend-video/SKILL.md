---
name: youtube-trend-video
description: Research current YouTube trends, select a topic, create an original video package and video with connected tools, then upload and publish it to YouTube. Use when asked to make a trend-based YouTube video or automate this workflow.
---

# YouTube Trend-to-Video

Turn a current trend into a sourced, original YouTube video and publish it using the user's connected tools. Do not claim a step succeeded unless its tool reports success.

## Defaults

- Market: India; language: Hindi, unless the user specifies otherwise.
- Audience: general audience unless specified.
- Publish: public, as requested for this workflow. Use the connected YouTube upload tool's public visibility setting.
- If a required connector, permission, or output is unavailable, stop at that step and explain exactly what is missing. Do not fabricate trend data, video files, or upload confirmations.

## Workflow

1. **Check capabilities.** Inspect available tools for current web/trend research, video creation/rendering, and YouTube upload. Confirm the uploader can publish to the intended channel. Never ask the user to paste credentials; use the integration's OAuth/secret manager.
2. **Research current trends.** Search recent trend signals relevant to the selected market and language. Use at least two independent, reputable sources where possible, record publication dates and links, and distinguish measured evidence from inference. Do not describe a topic as trending based on stale evidence. For each candidate, assess current interest, audience fit, competition/saturation, and whether reliable sources support a useful video.
3. **Choose and verify.** Select the strongest suitable topic. Cross-check important factual claims against primary or reputable sources. Avoid topics where a rushed treatment could spread harmful misinformation or make unsupported claims. If no reliable trend signals are available, say so and ask whether to proceed with an evergreen topic.
4. **Create original material.** Develop a distinct angle, then write an original script, title options, description, relevant tags/hashtags, captions, and a scene-by-scene storyboard. Include source links for factual claims in the description or production notes. Do not copy another creator's script, footage, thumbnail, or distinctive branding; do not imitate a real person's voice or likeness. Use properly licensed, user-provided, or generated assets, and flag any material whose rights are unclear.
5. **Generate and inspect the video.** Use the connected media tool to create/render the video from the script and storyboard. Check that the returned file exists, has usable audio/video, and matches the requested format and language. If the tool cannot render a video, provide the finished production package but do not claim a video file exists.
6. **Publish.** When a valid rendered file and authorized YouTube uploader are available, upload it with the prepared title, description, tags, language, and public visibility. Apply any required synthetic/altered-content disclosure when the content qualifies under YouTube's current rules. Do not bypass YouTube limits, copyright checks, or account restrictions. Capture the uploader's confirmed video URL/ID and status.
7. **Report.** Summarize the trend and evidence, link the finished video if created, and report the exact upload status and URL if published. Clearly list any incomplete steps and their required integration/setup.

## Output expectations

Before video generation, present a compact production brief containing the chosen topic, trend evidence with dates/links, target audience, video format/duration, title, and script/storyboard. Continue automatically through generation and public upload when the configured tools support it; do not stop for approval solely to repeat the user's requested publish action. Ask a focused question only if an essential choice is missing and cannot be reasonably defaulted.
