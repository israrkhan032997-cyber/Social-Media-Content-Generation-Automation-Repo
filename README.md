# Devsil Post Studio

AI social media automation for Devsil. A user writes one short description of what happened, chooses a full poster or an uploaded photo, and the system designs, checks and publishes the post to Facebook, Instagram and LinkedIn.

![stack](https://img.shields.io/badge/n8n-workflow-EA4B71) ![stack](https://img.shields.io/badge/Gemini-AI-4285F4) ![stack](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-2FBFC9)

## How it works

1. The frontend (`index.html`) sends the description, post style, platforms and an optional photo to an n8n webhook.
2. n8n reads the description with Gemini, designs a layout for every platform size, and renders it to an image (HCTI).
3. Code checks every design for overlap, cut text and readability. A failed check is fixed and re-run. A bad post is never published.
4. For uploaded photos, the poster uses the full photo with a liquid glass card and a glass logo badge, placed away from faces.
5. Captions are written per platform, then published through the Meta Graph API and the LinkedIn API.
6. The frontend polls a status webhook and shows the real poster images and captions.

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | Single-file frontend (login, composer, previews, history) |
| `n8n/devsil-social-automation.json` | The n8n workflow, secrets removed |
| `netlify.toml` | Static hosting config |

## Platform sizes

| Platform | Size |
|---|---|
| LinkedIn | 1200 x 627 |
| Facebook | 1200 x 630 |
| Instagram | 1080 x 1350 |
| X | 1600 x 900 (paused) |

## Setup

### 1. n8n
1. Import `n8n/devsil-social-automation.json`.
2. Create credentials and select them on the nodes: `Gemini API Key` (Header Auth, name `x-goog-api-key`), `HCTI API` (Basic Auth), `Meta Graph Token` and `LinkedIn Token` (Header Auth, name `Authorization`, value `Bearer <token>`).
3. Fill the **Config** node: `studioKey` (a long random password), `facebookPageId`, `instagramUserId`, `linkedinAuthorUrn`, `logoUrl`.
4. Keep `publishEnabled` set to `false` until previews look right, then set it to `true`.
5. **Publish** the workflow. Production webhooks only work when it is published.

Webhook paths: `devsil-poster-post` (POST) and `devsil-poster-status` (GET).

### 2. Frontend
Deploy `index.html` to any static host (Netlify, GitHub Pages, Cloudflare Pages). On the login screen enter your n8n address and the `studioKey`.

## Security

- No keys, tokens or passwords are stored in this repository.
- The access key is typed at login and kept only in the browser session.
- Keep platform tokens in n8n credentials only.
- Rotate any token that was ever pasted into chat, email or a public place.

## License

Internal Devsil project.
