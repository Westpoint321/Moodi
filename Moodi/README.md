# moodi 🌿

AI-powered mood journaling app. Daily check-ins, streak tracking, and personalised Claude AI advice.

## What's included
- `index.html` — the complete app (landing page + mood tracker in one file)
- `vercel.json` — deployment config for Vercel

## Deploy in 5 minutes (free)

### Option 1: Vercel (recommended)
1. Create a free account at vercel.com
2. Install the Vercel CLI: `npm i -g vercel`
3. Run `vercel` inside this folder
4. Follow the prompts — your app will be live at a `.vercel.app` URL

### Option 2: Netlify drag & drop
1. Go to app.netlify.com
2. Drag the entire `moodi` folder onto the page
3. Done — live in seconds

### Option 3: GitHub Pages
1. Create a GitHub repo and push this folder
2. Go to Settings → Pages → set source to main branch
3. Your site will be at `yourusername.github.io/moodi`

## Custom domain
Once deployed on Vercel or Netlify, you can connect a custom domain like `getmoodi.app` (~$12/year on Namecheap or Porkbun).

## Collecting emails
The waitlist form is ready — to actually save emails:
1. Create a free account at Mailchimp or ConvertKit
2. Replace the `handleSignup()` function in the HTML with a fetch() call to their API
3. Or use Netlify Forms (free, zero-code) — add `netlify` attribute to the form tag

## Monetisation
- Free tier: 5 AI responses/month (tracked in localStorage)
- Pro tier: unlimited (add Stripe or Lemon Squeezy for payments)
- Suggested price: $4.99/month

## Tech stack
- Pure HTML/CSS/JS — no build tools, no dependencies
- Claude claude-sonnet-4-20250514 API for AI advice
- localStorage for free tier tracking

## Next steps
1. Deploy and share the link
2. Post in r/moodtracking, r/sideproject, r/SaaS
3. Collect 100 email signups as validation
4. Add Supabase for data persistence
5. Add Stripe for Pro payments

---
Built with Claude · not a substitute for professional mental health support
