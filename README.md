# Personal Website

A minimal personal portfolio showcasing backend development projects.

## Deploy to Cloudflare Pages

### Option 1: Direct Upload (Quickest)

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create**
2. Select **Pages** → **Upload assets**
3. Name your project (e.g., `koki-dev`)
4. Drag and drop the contents of this folder (or upload `index.html`)
5. Click **Deploy site**

Your site will be live at `https://your-project-name.pages.dev`

### Option 2: Git Integration (Recommended for updates)

1. Push this repo to GitHub
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create**
3. Select **Pages** → **Connect to Git**
4. Select your repository
5. Configure build settings:
   - **Build command**: (leave empty)
   - **Build output directory**: `/` or `.`
6. Click **Save and Deploy**

Every push to `main` will auto-deploy.

### Custom Domain (Optional)

1. In your Pages project, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter your domain and follow DNS instructions

## Local Development

Simply open `index.html` in a browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or use any local server
python -m http.server 8000
```

## Structure

```
.
└── index.html    # Single-file website with embedded CSS/JS
```

## Tech Stack

- Pure HTML/CSS/JS (no build step)
- [Mermaid.js](https://mermaid.js.org/) for architecture diagrams
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) + [Outfit](https://fonts.google.com/specimen/Outfit) fonts

