# social-chat-ui

An agent skill that turns a chat conversation into a self-contained animated HTML page. The chat plays inside a device frame (iPhone, Android, or MacBook) with a 3D tilt, typing indicators, optional fly-in animation, optional sound effects, and footer controls.

Marketing teams can use it to make app-style chat clips for posts, demos, and campaigns.

## Demo

The base template, `assets/base.html`, is an iPhone frame showing an Instagram group chat. It is recorded below as an animated GIF. The GIF has no sound. In the HTML page, sound starts only after you click **Play with sound**.

![Instagram group chat in an animated iPhone frame](assets/base-demo.gif)

## What the skill asks

When you invoke the skill, it asks these questions in order. Defaults are in brackets.

1. Device: iPhone, Android, or Laptop [iPhone]
2. App: Instagram, WhatsApp, Telegram, or other [Instagram]
3. Chat type: one-to-one or group [one-to-one]
4. Script: your script, a title to generate from, or a chat image to transcribe
5. Senders and recipients (sender on the right, recipients on the left)
6. Display pictures: Initials [default], Random Avatars (male or female avatar per character), or Upload pictures
7. Animation: no animation [default] or fly in from left to right
8. Sound effects: no [default] or yes (original tones made with Web Audio)
9. Footer controls: Replay, Play with sound, Pause
10. Background: plain [default] or themed

The output is one HTML file with all CSS and JavaScript inline. It works offline.

## Files

| Path | What it is |
| --- | --- |
| `SKILL.md` | The skill instructions and the wizard steps |
| `assets/base.html` | Base page: iPhone frame, Instagram group chat, sound, and footer controls |
| `assets/base-demo.gif` | Recording of the base page used in this README |
| `references/devices.md` | Device frame notes and the required 3D depth layers |
| `references/apps.md` | Visual conventions for Instagram, WhatsApp, and Telegram |
| `references/avatars.md` | SVG templates for male and female random avatars |

## Using the skill

Copy the `social-chat-ui` folder into your agent's skills directory, for example:

```bash
cp -R social-chat-ui ~/.claude/skills/
```

Then ask the agent to make a chat UI animation, for example "make a WhatsApp chat clip for a product launch". It runs the wizard, builds the page from `assets/base.html`, and tells you the output file path.

## Build the base page yourself

Open `assets/base.html` in a browser, or change the `CONFIG` object at the top of its script:

- `groupName`, `dateLabel`, `senderName`, `members`
- `messages`: each item has `from` (`"me"` on the right, `"them"` on the left), `senderName` for incoming messages, `text`, `time`, `delay` (ms before the message), and `typing` (ms of typing dots)
- `animation`: `"fly-left-to-right"` or `"none"`

## Notes and limits

- **Sound:** browsers block audio until the user interacts with the page. Sound follows the `sound` setting and plays even when the footer hides its button; the first tap, click, or key press unlocks it. The sound is made in the page, not taken from any app.
- **Avatars:** the Random Avatars option uses generated SVG illustrations, not photos. Do not use real people's photos without permission.
- **Trademarks:** app names and styles are used only to describe the look. Do not copy logos or app sounds.
- **Verify in a browser:** the layout and 3D effect were checked on a recording of the base page. Check any new device or app in a browser before sharing.

## Requirements

- A modern browser (Chrome, Safari, Edge, or Firefox) to open the output page.
- Nothing else. The output has no external dependencies.
