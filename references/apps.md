# App chat styles

Approximate visual conventions for each app. Use them as a starting point; match the look without copying logos or icons.

## Instagram (default)

- Theme: light (white background) or dark, per the user's choice. Default light.
- Header: back arrow, circular avatar, username in bold, small "Active now" line beneath. Video and call icons at right.
- Bubbles: rounded pill (about 22 px radius). Sender bubble: purple-to-pink gradient, white text. Recipient bubble: light gray (`#efefef`), dark text.
- Timestamps: centered small gray text between groups, not per bubble.
- Read state: small circular avatar under the last seen message.
- Input bar: rounded field "Message..." with emoji, mic, and image icons.
- Sound (if enabled): short, soft "pop" for sent and a light chime for received. Generate in Web Audio.

## WhatsApp

- Theme: dark by default (`#0b141a` background), wallpaper dot pattern.
- Header: green-gray bar (`#202c33`), circular avatar, contact name, "online" or "typing…" line.
- Bubbles: square-ish corners with a small tail on the top corner. Sender: `#005c4b`. Recipient: `#202c33`.
- Timestamps: small gray text at bottom right inside each bubble.
- Read ticks: double check; blue (`#53bdeb`) when read.
- Input bar: pill field with emoji and attach icons, green send button.
- Sound (if enabled): short "tick" on sent, soft two-tone "ding" on received.

## Telegram

- Theme: light blue-tinted background (`#dfe9f3`) or dark, per the user's choice.
- Header: blue bar (`#517da2` or `#2481cc`), avatar, name, "last seen recently" or "typing…".
- Bubbles: rounded (about 14 px). Sender: light blue (`#effdde` in light, `#2b5278` in dark). Recipient: white (light) or `#182533` (dark).
- Timestamps: small text at bottom right in each bubble, with double check marks for read.
- Input bar: "Message" field with attach and emoji icons, blue send icon.
- Sound (if enabled): soft "pop" for sent and a short tap for received.

## Other apps

Ask the user for a one-line description of the look (colors, bubble shape, header style). If none is given, use a neutral chat style with rounded bubbles and say so in the summary.

## Group chats (any app)

- Show the sender's name in small colored text above the first incoming bubble of each run.
- Show a small avatar next to each incoming run.
- Header shows stacked avatars and a participant count, for example "Priya, Ravi, +3".
