# StudySimplify — Stripe + Netlify Deployment Guide

## Prerequisites
- [Netlify account](https://netlify.com) (free)
- [Stripe account](https://stripe.com) (free to set up)

---

## Step 1 — Set Up Stripe

1. Go to [dashboard.stripe.com](https://dashboard.stripe.com)
2. **Get API Keys** → Settings → API keys:
   - Copy your **Publishable key** (`pk_live_...`)
   - Copy your **Secret key** (`sk_live_...`)
3. Use **Test mode** keys (`pk_test_...` / `sk_test_...`) during development

---

## Step 2 — Deploy to Netlify

### Option A: Drag & Drop (easiest)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this entire folder onto the page
3. Wait ~30 seconds for deploy

### Option B: Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify init        # connect to your Netlify account
netlify deploy --prod
```

### Option C: GitHub Integration
1. Push this folder to a GitHub repo
2. In Netlify: New Site → Import from Git → pick your repo
3. Build command: (leave blank — static site)
4. Publish directory: `public`
5. Functions directory: `netlify/functions`

---

## Step 3 — Set Environment Variables in Netlify

In Netlify dashboard → **Site Settings → Environment Variables**, add:

| Variable | Value |
|----------|-------|
| `STRIPE_SECRET_KEY` | `sk_live_...` (or `sk_test_...`) |
| `STRIPE_PUBLISHABLE_KEY` | `pk_live_...` (or `pk_test_...`) |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` (from Step 4) |

---

## Step 4 — Set Up Stripe Webhook

1. Go to [dashboard.stripe.com/webhooks](https://dashboard.stripe.com/webhooks)
2. Click **Add endpoint**
3. Endpoint URL: `https://YOUR-SITE.netlify.app/api/webhook`
4. Select these events:
   - `checkout.session.completed`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
   - `invoice.paid`
   - `invoice.payment_failed`
5. Click **Add endpoint**
6. Copy the **Signing secret** (`whsec_...`) → paste as `STRIPE_WEBHOOK_SECRET`

---

## Step 5 — Add Your Publishable Key to the Frontend

In `public/index.html`, find this line near the top of the `<script>`:
```js
const STRIPE_PK = window.STRIPE_PUBLISHABLE_KEY || 'pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY';
```
Replace `pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY` with your actual publishable key.

Or better — inject it via a meta tag in `index.html`:
```html
<meta name="stripe-pk" content="pk_live_...">
```
And in JS: `const STRIPE_PK = document.querySelector('meta[name=stripe-pk]')?.content;`

---

## Step 6 — Connect Your Custom Domain

1. Buy domain at [Namecheap](https://namecheap.com) or [Cloudflare](https://cloudflare.com)
2. In Netlify: **Domain Settings → Add Custom Domain**
3. Update your domain's nameservers to Netlify's
4. SSL certificate is provisioned automatically ✅

---

## Testing the Checkout Flow

Use Stripe test card: **4242 4242 4242 4242**
- Any future expiry date (e.g., 12/34)
- Any CVC (e.g., 123)
- Any ZIP (e.g., 10001)

To test payment failure: **4000 0000 0000 9995**

---

## Architecture Overview

```
Browser
  │
  ├── GET  /                         → public/index.html
  ├── GET  /success                  → public/success.html
  │
  ├── POST /api/create-checkout      → netlify/functions/create-checkout.js
  │         └── Creates Stripe Checkout Session
  │         └── Returns { url } → browser redirects to Stripe
  │
  ├── POST /api/webhook              → netlify/functions/webhook.js
  │         └── Verifies Stripe signature
  │         └── Updates Netlify Blobs (subscription DB)
  │
  ├── GET  /api/check-subscription   → netlify/functions/check-subscription.js
  │         └── Returns { isPro, status } from Netlify Blobs
  │
  └── POST /api/cancel-subscription  → netlify/functions/cancel-subscription.js
            └── Cancels at period end via Stripe API
```

## Subscription Database (Netlify Blobs)

Records stored by email key:
```json
{
  "email": "user@example.com",
  "customerId": "cus_xxx",
  "subscriptionId": "sub_xxx",
  "plan": "monthly",
  "status": "active",
  "trialEnd": "2024-01-15T00:00:00.000Z",
  "currentPeriodEnd": "2024-02-01T00:00:00.000Z",
  "cancelAtPeriodEnd": false,
  "updatedAt": "2024-01-08T12:00:00.000Z"
}
```
