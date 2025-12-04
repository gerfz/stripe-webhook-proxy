# Stripe Webhook Proxy

**Problem Solved**: Supabase Edge Functions require an `apikey` header for authentication, but Stripe webhooks can't send custom headers. This proxy adds the required header before forwarding to Supabase.

**Time to Deploy**: ~5 minutes  
**Cost**: Free  
**Result**: Stripe webhooks will work with your Supabase Edge Function

## ⚡ Quick Deploy to Railway (Recommended - Easiest)

Railway is the easiest option - no deployment protection to worry about!

1. **Go to Railway**: https://railway.app
2. **New Project** → **Deploy from GitHub repo** (or **Empty Project** → upload files)
3. **If using GitHub**: Connect repo and Railway auto-detects Node.js
4. **If uploading**: 
   - Upload the `stripe-webhook-proxy` folder
   - Railway will auto-detect it's Node.js
5. **Set Environment Variables** in Railway dashboard:
   - `SUPABASE_ANON_KEY` = Your Supabase anon key (get from Supabase dashboard)
   - `SUPABASE_WEBHOOK_URL` = `https://tdaphliwtyqffhwuxtfx.supabase.co/functions/v1/stripe-webhook` (optional, has default)
6. **Railway auto-deploys** and gives you a URL like: `https://your-project.railway.app`
7. **Update Stripe webhook URL**:
   - Go to: https://dashboard.stripe.com/test/webhooks
   - Edit your webhook endpoint
   - Change URL to: `https://your-project.railway.app/webhook`
   - Save

**Done!** Your webhooks will now work.

---

## Alternative: Deploy to Vercel (Requires Disabling Protection)

1. **Install Vercel CLI** (if not installed):
   ```bash
   npm i -g vercel
   ```

2. **Get your Supabase Anon Key**:
   - Go to: https://supabase.com/dashboard/project/tdaphliwtyqffhwuxtfx/settings/api
   - Copy the **anon/public** key (starts with `eyJ...`)

3. **Deploy**:
   ```bash
   cd stripe-webhook-proxy
   vercel
   ```
   - Follow the prompts (create new project, etc.)

4. **IMPORTANT: Disable Deployment Protection**:
   - Go to: https://vercel.com/dashboard
   - Select your project: `stripe-webhook-proxy`
   - Go to **Settings** → **Deployment Protection**
   - **Disable** deployment protection (or add an exception for `/api/webhook`)
   - This is required because Stripe webhooks can't authenticate with Vercel's protection

5. **Set Environment Variables**:
   ```bash
   vercel env add SUPABASE_ANON_KEY production
   # Paste your anon key when prompted
   
   vercel env add SUPABASE_WEBHOOK_URL production
   # Enter: https://tdaphliwtyqffhwuxtfx.supabase.co/functions/v1/stripe-webhook
   ```

6. **Deploy to Production**:
   ```bash
   vercel --prod
   ```

7. **Get your proxy URL**:
   - After deployment, Vercel will give you a URL like: `https://your-project.vercel.app`
   - Your webhook endpoint will be: `https://your-project.vercel.app/api/webhook`

8. **Update Stripe Webhook URL**:
   - Go to: https://dashboard.stripe.com/test/webhooks
   - Edit your webhook endpoint
   - Change URL to: `https://your-project.vercel.app/api/webhook`
   - Save

## Alternative: Deploy to Railway/Render (Easier - No Deployment Protection)

These services don't have deployment protection, making them perfect for webhooks:

### Railway (Recommended Alternative)

1. **Go to Railway**: https://railway.app
2. **New Project** → **Deploy from GitHub repo**
3. **Connect your repository** (or upload the `stripe-webhook-proxy` folder)
4. **Set Environment Variables** in Railway dashboard:
   - `SUPABASE_ANON_KEY` = Your Supabase anon key
   - `SUPABASE_WEBHOOK_URL` = `https://tdaphliwtyqffhwuxtfx.supabase.co/functions/v1/stripe-webhook`
5. **Railway will automatically deploy** and give you a public URL like: `https://your-project.railway.app`
6. **Update Stripe webhook URL** to: `https://your-project.railway.app/webhook`

### Render (Alternative)

1. **Go to Render**: https://render.com
2. **New** → **Web Service**
3. **Connect your repository** or upload files
4. **Settings**:
   - Build Command: (leave empty, or `npm install`)
   - Start Command: `node server.js`
5. **Set Environment Variables**:
   - `SUPABASE_ANON_KEY`
   - `SUPABASE_WEBHOOK_URL` (optional)
6. **Deploy** and get your URL
7. **Update Stripe webhook URL** to: `https://your-project.onrender.com/webhook`

**Advantage**: No deployment protection to disable!

## Alternative: Deploy to Netlify

1. Create a `netlify.toml`:
   ```toml
   [build]
     functions = "."
   
   [[redirects]]
     from = "/*"
     to = "/.netlify/functions/index"
     status = 200
   ```

2. Create `netlify/functions/index.js` (same code as `index.js`)

3. Deploy to Netlify and set environment variables in Netlify dashboard

## Alternative: Simple Express Server

If you prefer to host your own server:

```bash
npm install express
node server.js
```

Then deploy to Railway, Render, or any Node.js hosting.

## Testing

After deployment, test the webhook:
1. Make a test payment
2. Check Stripe Dashboard → Webhooks → Recent deliveries
3. Should see `200 OK` instead of `401`

## Environment Variables

- `SUPABASE_ANON_KEY`: Your Supabase anon/public key
- `SUPABASE_WEBHOOK_URL`: Your Supabase webhook function URL (defaults to the correct one)

