# Page Builder Studio
**AI-powered landing page builder — deploy to Vercel in 10 minutes**

---

## What This Is
A web app that takes a client brief (brand name, offer, target customer, etc.), lets you choose sections and a theme, then uses Claude AI to generate a complete, production-quality HTML landing page — which you can preview and download.

---

## How to Deploy (Step by Step)

### Step 1 — Get Your Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign in or create a free account
3. Click **API Keys** in the left sidebar
4. Click **Create Key**, give it a name like "Page Builder"
5. Copy the key — it starts with `sk-ant-...`
6. **Keep this private — never share it or commit it to GitHub**

---

### Step 2 — Create a Vercel Account
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub, Google, or email (free)

---

### Step 3 — Deploy the App

**Option A — Drag & Drop (Easiest, no GitHub needed)**
1. Go to [vercel.com/new](https://vercel.com/new)
2. Scroll down to **"Or deploy from your local project"**
3. Drag the entire `pagebuilder` folder onto the page
4. Vercel will detect the project and start deploying
5. When prompted, accept the default settings and click **Deploy**

**Option B — Via GitHub (Recommended for ongoing updates)**
1. Create a new private repo on [github.com](https://github.com)
2. Upload all files in this folder to the repo
3. Go to [vercel.com/new](https://vercel.com/new)
4. Click **Import** next to your GitHub repo
5. Accept defaults and click **Deploy**

---

### Step 4 — Add Your API Key (Critical)
After deploying, you must add your Anthropic API key:

1. In your Vercel dashboard, open your project
2. Go to **Settings** → **Environment Variables**
3. Click **Add New**
4. Set:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (your key from Step 1)
   - **Environments:** Check all three (Production, Preview, Development)
5. Click **Save**
6. Go to **Deployments** → click the three dots on your latest deployment → **Redeploy**

Your app is now live at `https://your-project-name.vercel.app`

---

## Project Structure

```
pagebuilder/
├── public/
│   └── index.html        ← The full React app (all UI + logic)
├── api/
│   └── generate.js       ← Serverless function (holds API key securely)
├── vercel.json           ← Routing config
├── package.json          ← Project metadata
└── README.md             ← This file
```

---

## How the API Key Security Works

The browser **never** sees your API key. Here's the flow:

```
Browser (index.html)
    ↓  POST /api/generate  { model, messages }
Vercel Serverless Function (api/generate.js)
    ↓  adds x-api-key header from environment variable
Anthropic API
    ↓  returns generated HTML
Vercel Function
    ↓  forwards response
Browser → displays preview
```

Your key lives only in Vercel's encrypted environment variables.

---

## Updating the App

**If you used GitHub:** Edit `public/index.html`, push to GitHub, Vercel auto-deploys.

**If you used drag & drop:** Re-drag the updated folder to Vercel → it creates a new deployment.

---

## Costs

| Service | Cost |
|---------|------|
| Vercel hosting | Free (Hobby plan) |
| Anthropic API | ~$0.015–$0.04 per page generated |
| Domain (optional) | ~$10–$15/year |

A Claude Sonnet generation at 8,000 tokens costs roughly **$0.02–$0.04** per page.

---

## Custom Domain (Optional)

1. In Vercel dashboard → **Settings** → **Domains**
2. Add your domain (e.g. `pagebuilder.yourdomain.com`)
3. Follow the DNS instructions — takes 5–10 minutes to go live

---

## Troubleshooting

**"ANTHROPIC_API_KEY is not configured"**
→ You haven't added the environment variable. See Step 4.

**"API error 401"**
→ Your API key is wrong or expired. Generate a new one at console.anthropic.com.

**"API error 529" or "overloaded"**
→ Anthropic is temporarily busy. Wait 30 seconds and try again.

**Page generates but shows blank preview**
→ Try clicking "Regenerate" — occasionally the model returns incomplete HTML.

**Vercel build fails**
→ Make sure you're uploading the whole folder (not just individual files). The `vercel.json` must be at the root.

---

## Questions?
Built for Clarity & Clients internal use. Contact your team for support.
