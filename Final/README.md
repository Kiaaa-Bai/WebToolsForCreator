# Final: Bullet Comments, on the Chrome Web Store

Bullet Comments brings danmaku (弹幕) to YouTube: comments that fly across the video at the exact second
they were written. For the final I took my midterm prototype and shipped it as a public Chrome extension.

![Bullet comments flying over a dance practice video, with the input bar under the player](images/flying.jpg)

- Install: [Bullet Comments on the Chrome Web Store](https://chromewebstore.google.com/detail/gacaaegfhljciojlicadennhmfkeklld)
- Demo video (37 s): [youtu.be/D4Z7TVNc4a8](https://youtu.be/D4Z7TVNc4a8)
- Final idea presentation: [Figma, "Final Proposal" page](https://www.figma.com/design/4qaVwwIuXPhrC230nQzizE/Webtools?node-id=42-2)
- Final presentation (Dec 8): [Figma, "Final Presentation" page](https://www.figma.com/design/4qaVwwIuXPhrC230nQzizE/Webtools?node-id=52-2)
- Code: [github.com/Kiaaa-Bai/Danmu](https://github.com/Kiaaa-Bai/Danmu)
- Midterm documentation: [Midterm/README.md](../Midterm/README.md)

## 1. Who it's for

Me first. I learn a lot from YouTube tutorials, and before that I learned the same way on Bilibili, where
bullet comments keep you company and point out mistakes right where they happen. Then everyone who
watches YouTube and reads the comments while they watch.

The people who tested it are in [User testing](#5-user-testing-dec-1).

## 2. The workflow

How people react to a moment in a YouTube video today:

1. Watch, see something worth saying.
2. Scroll down to the comments, type "5:58 this part", post.
3. Everyone else has to scroll down, find that comment, and jump back to 5:58 to see what it means.

The comment and the moment it's about live in two different places. With Bullet Comments:

1. Watch, see something worth saying.
2. Type under the player, press Enter.
3. Everyone who reaches that second sees it fly across the video.

## 3. What I proposed (Nov 17)

[Final idea presentation](https://www.figma.com/design/4qaVwwIuXPhrC230nQzizE/Webtools?node-id=42-2):
an iPhone app (Expo, React Native, the YouTube player in a WebView) that reuses the extension's timeline,
lanes, timestamp parsing and Firebase, plus a new feature from midterm user testing: every bullet comment
is also posted to YouTube as a normal timestamped comment.

I built the Chrome extension side first and shipped it, including the auto-posting. The iPhone app is
still a next step.

## 4. What I built

![The Chrome Web Store page: Bullet Comments – Danmaku & Time-Synced Comments](images/store-page.png)

Since the midterm:

- **Also post to YouTube.** A switch in the settings: sign in with Google once, and each bullet comment
  is also posted under the video as "1:52 your text". It comes back as a timestamped comment and is
  shown once, not twice. This was the most requested thing in midterm user testing.
- **Public on the Chrome Web Store** since November 24, with a name, an icon, a privacy policy and store
  screenshots. Google verified the sign-in (OAuth) on November 27.
- **52 languages**: the extension and its store listing in every language Chrome supports.
- **The YouTube API key moved to a server** (a Firebase Cloud Function), so it isn't shipped inside the
  extension, after a review of the whole codebase.
- **A promo video**, posted on my social accounts.

![Settings panel with "Also post to YouTube comments"](images/also-post-to-youtube.png)

### How it works

![Under the hood: YouTube comments with a time and your bullet comment both land on the 1:52 mark of the timeline, then fly when the video reaches 1:52](images/how-it-works.png)

1. **Comments with a time.** A Cloud Function reads up to 500 of a video's YouTube comments and picks
   out the ones with a time in them ("1:52 this part"). They are never stored, because of YouTube's API
   rules.
2. **You type at 1:52.** Your comment is saved in Firestore as `{ videoId, t: 112, text }` and sent live
   to everyone watching the same video.
3. **The video hits 1:52, both fly.** Every frame, the extension reads the video's current time and
   sends out the comments whose second has just passed, each in a free lane so they don't overlap.

WXT, TypeScript, Manifest V3, Firebase (Firestore, anonymous Auth, Cloud Functions), YouTube Data API.
448 unit tests.

## 5. User testing (Dec 1)

Three classmates tried the published extension in class:

| <img src="images/tester-ivan.png" width="180" alt="Ivan Abogado"> | <img src="images/tester-devlyn.png" width="180" alt="Devlyn Kornegay"> | <img src="images/tester-jerome.png" width="180" alt="Jerome Huang"> |
| :---: | :---: | :---: |
| Ivan Abogado | Devlyn Kornegay | Jerome Huang |

- **It worked.** Most people got through it without help.
- **Danmaku was the confusing part.** Many didn't know what bullet comments are. They thought it was a
  live chat and didn't realise their comment is saved at that second for everyone who watches later.
- **They asked to post to YouTube too**, so the same comment also shows up in the comment section. I
  added it (the switch above).

Open questions I'm bringing to the final presentation: how likely would you be to actually use it, and
would you recommend it to a friend?

## 6. Reflection


What I'm proudest of is that it's real. It isn't a class demo: it's on the Chrome Web Store and anyone
can install it.

Shipping took much more than the code. A public extension needed a privacy policy, Google's review of the
sign-in, a review of the store listing, YouTube's branding rules (no "YouTube" in the name) and a request
for more API quota, which is still waiting.

User testing showed me that the idea itself needs explaining. People who grew up with Bilibili or
Niconico get danmaku right away; people who didn't read it as live chat. The store page and the first run
need to show that a comment stays at its second.

The empty-platform problem from the midterm feedback is still the main one. Timestamped YouTube comments
mean a video isn't empty on day one, but getting people to write their own bullet comments is next.

## Next

- Explain danmaku on first use: show that your comment stays at that second for later viewers.
- The iPhone app from the proposal.
- More YouTube API quota (requested Nov 27), then read more than 500 comments per video.
- Moderation (report, hide spam) as more people use it.

## AI use

Built with Claude Code (Anthropic, Claude Opus 5.5), as in the midterm: design, code, tests, store
listing, translations and this document were written in conversation with the AI.
