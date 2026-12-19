# Random avatars (male / female)

Used when the user picks **Random Avatars** in step 6. Generate one illustrated avatar per character as an inline SVG, so the page stays a single offline file. Do not use photos.

## Rules

- Each character gets **one** avatar: a male or a female variant.
- Assign the gender at random unless the user named it for that character. Tell the user the assignment and allow changes.
- Use a different background color for each character, drawn from a soft palette (for example `#f77062`, `#c471ed`, `#12c2e9`, `#00b09b`, `#f7971e`, `#3a7bd5`).
- Keep the avatar in a circle sized to the chat's avatar slot (28 to 40 px).
- Give each avatar a `title` with the character's name for accessibility.

## Building blocks

Each avatar is a 64 x 64 SVG with four layers: background circle, shoulders, head, and hair. Vary only the hair and shoulders by gender. Use the same face shape for both, so the set reads as one family.

- **Male:** short hair (a flat-topped cap), a slightly squarer jaw, shoulders with a collar.
- **Female:** longer hair falling past the ears, a softer rounded face, shoulders with a scoop neckline.

## Template

Replace `{{BG}}`, `{{SKIN}}`, `{{HAIR}}`, `{{SHIRT}}`, and `{{NAME}}` with the values for each character.

Male:

```svg
<svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="{{NAME}}">
  <circle cx="32" cy="32" r="32" fill="{{BG}}"/>
  <path d="M10 64 C10 46 20 42 32 42 C44 42 54 46 54 64 Z" fill="{{SHIRT}}"/>
  <path d="M27 40 h10 v6 q-5 4 -10 0 z" fill="{{SKIN}}"/>
  <ellipse cx="32" cy="26" rx="13" ry="15" fill="{{SKIN}}"/>
  <path d="M19 24 C19 10 45 10 45 24 L45 19 C42 13 22 13 19 19 Z" fill="{{HAIR}}"/>
  <circle cx="27" cy="27" r="1.6" fill="#222"/>
  <circle cx="37" cy="27" r="1.6" fill="#222"/>
  <path d="M27 34 q5 4 10 0" stroke="#222" stroke-width="1.6" fill="none" stroke-linecap="round"/>
</svg>
```

Female:

```svg
<svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="{{NAME}}">
  <circle cx="32" cy="32" r="32" fill="{{BG}}"/>
  <path d="M10 64 C10 46 20 42 32 42 C44 42 54 46 54 64 Z" fill="{{SHIRT}}"/>
  <path d="M26 40 h12 v8 q-6 5 -12 0 z" fill="{{SKIN}}"/>
  <ellipse cx="32" cy="26" rx="12" ry="14" fill="{{SKIN}}"/>
  <path d="M18 28 C14 10 50 10 46 28 L48 44 C44 40 42 32 40 24 L24 24 C22 32 20 40 16 44 Z" fill="{{HAIR}}"/>
  <circle cx="27" cy="27" r="1.6" fill="#222"/>
  <circle cx="37" cy="27" r="1.6" fill="#222"/>
  <path d="M28 34 q4 3 8 0" stroke="#222" stroke-width="1.6" fill="none" stroke-linecap="round"/>
</svg>
```

## Use in the page

- Put each SVG in the `.av` slot, or as an `<img src="data:image/svg+xml;utf8,...">` with the SVG URL-encoded.
- The header stack and each incoming message use the same avatar for the same character.
- Preview the avatars once in the browser before delivering, and check that male and female variants are clearly different.
