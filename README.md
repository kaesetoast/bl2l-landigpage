# BL2L Landing Page

A minimal landing page (website, email, profile picture) with styling inspired by bucketlist2life.com. Deployable to Vercel.

## Setup

1. **Profile image**: Add a `profile.jpg` in this folder, or change the `src` in `index.html` to your image path or URL.
2. **Content**: Edit `index.html` and replace:
   - Name and tagline
   - Website URL and label
   - Email address
   - Footer name

## Deploy to Vercel

**Option A – Vercel CLI**

```bash
npm i -g vercel
cd ~/Projects/bl2l-landingpage
vercel
```

**Option B – Git + Vercel**

1. Push this folder to a Git repo (GitHub, GitLab, or Bitbucket).
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Leave build settings as default (no build command; root directory `.`).
4. Deploy.

Vercel will serve `index.html` at the root and any other static files (e.g. `profile.jpg`) as-is.
