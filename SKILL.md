---
name: social-chat-ui
description: Creates an animated social-media chat mockup (WhatsApp, Instagram, Telegram, etc.) shown inside a phone or laptop frame, with typing indicators, optional fly-in animations, and optional sound effects. Use when the user wants a chat conversation turned into an animated app-style UI for marketing, social posts, or demos, or asks for a "chat UI animation", "phone chat mockup", or "WhatsApp/Instagram chat video".
---

# Social Chat UI

Turn a chat conversation into a self-contained animated HTML page that shows the chat inside a device frame. The output is a single HTML file the user can open in a browser, screen-record, or embed.

## Wizard

Ask the questions in order. Offer the defaults shown and accept "default" or a blank answer. Ask one step at a time, and keep each question short. Do not generate the output until all steps are answered or defaulted.

### Step 1: Device

Ask: **Which device? Mobile (Android / iPhone) or Laptop?**

- Default: **iPhone**
- iPhone: latest iPhone design (see `references/devices.md`)
- Android: latest Samsung Galaxy design
- Laptop: latest MacBook design
- If mobile, ask which OS (iPhone or Android) if not already stated.

### Step 2: App

Ask: **Which app? WhatsApp, Instagram, Telegram, or another?**

- Default: **Instagram**
- Use the app's chat UI conventions from `references/apps.md` (colors, bubble shape, header, input bar, read receipts).
- For an app not listed in `references/apps.md`, ask the user for a short description of its look, or use a neutral chat style and say so.

### Step 3: Chat type

Ask: **Is this a one-to-one chat or a group chat?**

- Default: **One-to-one**
- Group chats show a sender name above each incoming bubble and multiple avatars in the header.

### Step 4: Conversation script

Ask: **Do you have a conversation script, or should I write one from a title? You can also attach an image of a chat and I will transcribe it.**

- **Script provided:** use it as written.
- **Title provided:** write a short, natural conversation (5 to 10 messages) on that topic. Show it to the user before building.
- **Image attached:** transcribe the messages (sender, text, time if visible). Mention any unreadable parts and ask the user to confirm the transcript.

### Step 5: Senders and recipients

Ask: **Who is the sender, and who are the recipients?** Give names and any handle (for example, `@brand`).

- **Sender messages appear on the right** (outgoing bubbles).
- **Recipient messages appear on the left** (incoming bubbles).
- For group chats, collect every participant's name.

If the user's message conflicts with this layout (for example, they say senders are on the left), confirm before building.

### Step 6: Display pictures

Ask: **Display pictures for the recipient(s)? Options: Initials, Random Avatars, or Upload pictures.** For group chats, the choice applies to every participant.

- **Initials (default):** colored circle with the first letter of the name.
- **Random Avatars:** generate a male or female avatar for each character and use it as that character's picture. Follow `references/avatars.md`. Assign each character a male or female avatar at random, unless the user names the gender for a character. Tell the user which avatar each character got, and let them change it.
- **Upload pictures:** ask for one picture per recipient (for group chats, one per participant). Embed them as base64 data URLs or as files next to the HTML.
- Ask for the sender's picture only if the user wants it shown in the header.
- Do not use real people's photos unless the user supplies them and confirms they have permission.

### Step 7: Animation

Ask: **Which animation for chat items? Options: fly in from left to right, or no animation.**

- Default: **no animation** (bubbles fade and rise in, the typing indicator still shows)
- **Fly in left to right:** each bubble slides in from the left edge.
- **No animation:** bubbles appear immediately, with the typing indicator only.
- Device frame motion (the 3D float) is included by default; ask whether to keep it or turn it off.

### Step 8: Sound effects

Ask: **Do you want sound effects for sent and received messages?**

- Default: **no**
- If yes, use a sound that matches the chosen app's style (see `references/apps.md`). Use short original tones generated in Web Audio, or a sound file the user supplies. Do not copy a trademarked app sound. Tell the user which option you used.
- Browsers block audio until the user interacts with the page. Sound is controlled by `CONFIG.sound` and does not depend on the footer: if sound is chosen, it plays even when the footer hides every button. The first tap, click, or key press on the page unlocks audio.

### Step 9: Footer controls

Ask: **Which footer controls do you want? Options: Replay, Play with sound, Pause.** Multiple choices are allowed.

- Default: **Replay** and **Play with sound** only, if sound was chosen in step 8; otherwise **Replay**.
- **Replay:** restarts the chat from the first message.
- **Play with sound:** turns sound on (required for audio; browsers block sound until a click).
- **Pause:** pauses and resumes the chat.
- Only include controls the user picked. Hiding a control never turns off sound: if sound was chosen in step 8, it still plays. Tell the user that with no button, sound starts after their first tap or click anywhere on the page.

### Step 10: Background theme

Ask: **Background for the chat area: plain or themed?**

- Default: **Plain**. Use the app's own solid background (white for Instagram light, dark for WhatsApp and Telegram dark).
- **Themed:** a subtle pattern or gradient that suits the app, for example the WhatsApp dot wallpaper or a soft gradient. Keep it low-contrast so message text stays readable.
- Ask for a color only if the user wants a specific one.

## Build the output

1. Start from `assets/base.html`, the iPhone Instagram group-chat page. It already contains the phone frame with 3D depth, the typing indicator, the sound and footer controls, and the `CONFIG` object. Swap its styles for the chosen device and app (steps 1 and 2).
2. Replace the device frame with the one for the chosen device (`references/devices.md`). Keep the 3D depth layers from `references/devices.md`: back plate at `translateZ(-18px)`, light sweep at `translateZ(22px)`, screen at `translateZ(12px)`, and the wider 24-degree float. A page without these looks flat, so check for them before delivering.
3. Replace the header, bubble colors, fonts, and input bar with the chosen app's styles (`references/apps.md`).
4. Fill `CONFIG` with:
   - `contactName`, `contactInitials`, `dateLabel`
   - `messages`: each item has `from` (`"me"` for sender on the right, `"them"` for recipient on the left), `text`, `time`, `delay`, `typing`
   - for group chats, add `senderName` to each incoming message
   - `animation`: `"fly-left-to-right"` or `"none"`
   - `sound`: `true` or `false` (sound plays whenever this is `true`, regardless of `footer`)
   - `avatars`: `"initials"`, `"random"` (male or female SVG per character), or `"upload"`
   - `footer`: the list of chosen controls, for example `["replay", "sound", "pause"]`
   - `background`: `"plain"` or `"themed"`
   - Sound is an on/off choice in the config. The page still needs one user gesture before audio plays.
5. Make sure the sound chain works: when `sound` is `true`, the page must unlock audio on the first pointer or key press (the `onFirstGesture` listener in `base.html`) and restart the chat then, so the first messages sound. Do not make sound depend on a footer button. Only the footer's `sound` button, if present, toggles it.
6. Save as one HTML file named after the campaign, for example `social-chat-<app>-<device>.html`. Keep all CSS and JS inline so the file works offline.
7. Check that the inline script has no syntax errors (for example with `node --check` on the extracted script).
8. Tell the user the file path, what options you used, and what you could not verify (for example, the visual layout until it is opened in a browser).

## Rules

- Do not use real people's photos, logos, or trademarked sounds unless the user supplies them and confirms they have permission.
- Keep message text as the user wrote it, except for spelling fixes that you call out.
- Do not add tracking, external scripts, or network calls to the output file.
- Keep the output usable offline.
