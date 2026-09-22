# CodeCrew Contact Form Backend — Implementation Guide

## Overview

A minimal contact form backend for the CodeCrew Software website. Receives form submissions via POST, validates input, sends notification emails via Resend, and returns JSON responses. Deployed as a Cloudflare Worker — edge-distributed, zero maintenance, permanently free at expected volumes.

**This is intentionally tiny.** ~60 lines of Worker code + a Vue form component. Resist the urge to over-engineer it.

---

## Architecture

```
[Website — GitHub Pages]                 [Cloudflare Edge]
┌──────────────────────┐                ┌──────────────────────────┐
│  ContactForm.vue     │                │  codecrew-form-worker     │
│  (Astro island)      │── POST JSON ──▶│  (~60 lines of JS)        │
│                      │◀── JSON ───────│                            │
└──────────────────────┘                └──────────────────────────┘
                                                  │
                                                  │ HTTPS (Resend API)
                                                  ▼
                                        ┌──────────────────────┐
                                        │  Resend               │
                                        │  → hello@codecrew.ca │
                                        └──────────────────────┘
```

### What This Does

1. Accepts `POST /` with JSON `{name, email, message}`
2. Validates all fields (presence, email format, length)
3. Sends a formatted email via Resend API to your notification address
4. Sets `reply-to` to the submitter's email so you can reply directly
5. Returns `{success: true}` or `{error: "reason"}`

### What This Does NOT Do

- Store submissions in a database (add Cloudflare KV later if needed)
- Rate limit (add Cloudflare rate limiting rule later if spam appears — free tier includes 1 rule)
- Provide an admin dashboard
- Handle file uploads
- Send auto-reply emails to the submitter
- CAPTCHA (add Cloudflare Turnstile later if needed — free)

---

## Cost

| Service | Free Tier | Your Expected Usage |
|---------|-----------|---------------------|
| Cloudflare Workers | 100,000 requests/day | ~0-10/day |
| Resend | 100 emails/day, 3,000/month | ~0-10/day |
| **Total** | **$0 CAD/month** | |

You will not hit these limits unless your contact form goes viral.

---

## Prerequisites

1. **Cloudflare account** (you already have one)
2. **Resend account** — sign up at [resend.com](https://resend.com) (free)
3. **Domain verified in Resend** — add the DNS records Resend provides for `codecrew.ca`
4. **Node.js 18+** installed locally (for Wrangler CLI)

---

## Setup Steps

### Step 1: Resend Configuration

1. Go to [resend.com](https://resend.com) → Sign up / Log in
2. **Domains** → Add `codecrew.ca` → Add the 3 DNS records (SPF, DKIM, DMARC) to your Cloudflare DNS
3. Wait for verification (usually minutes, sometimes up to an hour)
4. **API Keys** → Create a new key:
   - Name: `codecrew-contact-form`
   - Permission: **Sending access** only
   - Domain: `codecrew.ca` (restrict to this domain)
5. Copy the API key — you'll need it in Step 3

### Step 2: Create the Worker Project

```bash
npm create cloudflare@latest codecrew-form-worker -- --type=hello-world --lang=js
cd codecrew-form-worker
```

### Step 3: Configure the Worker

```toml
# wrangler.toml
name = "codecrew-form-worker"
main = "src/index.js"
compatibility_date = "2025-01-01"

[vars]
ALLOWED_ORIGIN = "https://codecrew.ca"
NOTIFICATION_EMAIL = "hello@codecrew.ca"
FROM_EMAIL = "CodeCrew Contact Form <noreply@codecrew.ca>"

# RESEND_API_KEY is set as a secret (Step 4), never in this file
```

### Step 4: Set the Resend API Key as a Secret

```bash
npx wrangler secret put RESEND_API_KEY
# Paste your Resend API key when prompted
```

This stores the key encrypted in Cloudflare — it never appears in your code or config files.

### Step 5: Implement the Worker

```javascript
// src/index.js
export default {
  async fetch(request, env) {
    // CORS preflight
    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders(env.ALLOWED_ORIGIN) });
    }

    // Only accept POST
    if (request.method !== 'POST') {
      return jsonResponse({ error: 'Method not allowed' }, 405, env.ALLOWED_ORIGIN);
    }

    try {
      const body = await request.json();
      const { name, email, message } = body;

      // Validate
      if (!name?.trim() || !email?.trim() || !message?.trim()) {
        return jsonResponse({ error: 'All fields are required' }, 400, env.ALLOWED_ORIGIN);
      }
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        return jsonResponse({ error: 'Invalid email address' }, 400, env.ALLOWED_ORIGIN);
      }
      if (name.length > 200 || email.length > 200 || message.length > 5000) {
        return jsonResponse({ error: 'Input too long' }, 400, env.ALLOWED_ORIGIN);
      }

      // Send via Resend
      const res = await fetch('https://api.resend.com/emails', {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${env.RESEND_API_KEY}`,
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          from: env.FROM_EMAIL,
          to: [env.NOTIFICATION_EMAIL],
          reply_to: email.trim(),
          subject: `Contact: ${name.trim().substring(0, 100)}`,
          text: `Name: ${name.trim()}\nEmail: ${email.trim()}\n\nMessage:\n${message.trim()}`,
        }),
      });

      if (!res.ok) {
        console.error('Resend error:', await res.text());
        return jsonResponse({ error: 'Failed to send message' }, 500, env.ALLOWED_ORIGIN);
      }

      return jsonResponse({ success: true }, 200, env.ALLOWED_ORIGIN);

    } catch (err) {
      console.error('Worker error:', err);
      return jsonResponse({ error: 'Internal error' }, 500, env.ALLOWED_ORIGIN);
    }
  },
};

function corsHeaders(origin) {
  return {
    'Access-Control-Allow-Origin': origin,
    'Access-Control-Allow-Methods': 'POST, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type',
    'Access-Control-Max-Age': '86400',
  };
}

function jsonResponse(data, status, origin) {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      'Content-Type': 'application/json',
      'Access-Control-Allow-Origin': origin,
    },
  });
}
```

### Step 6: Deploy

```bash
npx wrangler login    # One-time browser auth (you may already be logged in)
npx wrangler deploy   # Deploys to codecrew-form-worker.<your-subdomain>.workers.dev
```

The Worker is now live. Note the URL it prints — you'll need it for the frontend.

### Step 7: Test

```bash
# Should return {"success": true} and deliver an email
curl -X POST https://codecrew-form-worker.<your-subdomain>.workers.dev \
  -H "Content-Type: application/json" \
  -H "Origin: https://codecrew.ca" \
  -d '{"name":"Test User","email":"test@example.com","message":"Hello from curl"}'
```

---

## Optional: Custom Subdomain

If your domain's DNS is on Cloudflare, you can route `form.codecrew.ca` to the Worker:

1. Cloudflare Dashboard → Workers & Pages → `codecrew-form-worker` → Settings → Triggers
2. Add Custom Domain: `form.codecrew.ca`
3. Cloudflare handles the DNS record and SSL automatically

Otherwise the default `codecrew-form-worker.<your-subdomain>.workers.dev` URL works fine.

---

## Frontend Component

This Vue component is used as an Astro island on the website's contact section.

```vue
<!-- src/components/interactive/ContactForm.vue -->
<template>
  <form @submit.prevent="handleSubmit" class="space-y-6 max-w-lg mx-auto">
    <div>
      <label for="cf-name" class="block text-sm font-medium text-gray-300 mb-1">
        Name
      </label>
      <input
        id="cf-name"
        v-model="form.name"
        type="text"
        required
        maxlength="200"
        autocomplete="name"
        class="w-full rounded-lg bg-white/5 border border-white/10 px-4 py-3
               text-white placeholder-gray-500 focus:border-cyan-400 focus:ring-1
               focus:ring-cyan-400 transition-colors"
        placeholder="Your name"
      />
    </div>

    <div>
      <label for="cf-email" class="block text-sm font-medium text-gray-300 mb-1">
        Email
      </label>
      <input
        id="cf-email"
        v-model="form.email"
        type="email"
        required
        maxlength="200"
        autocomplete="email"
        class="w-full rounded-lg bg-white/5 border border-white/10 px-4 py-3
               text-white placeholder-gray-500 focus:border-cyan-400 focus:ring-1
               focus:ring-cyan-400 transition-colors"
        placeholder="you@example.com"
      />
    </div>

    <div>
      <label for="cf-message" class="block text-sm font-medium text-gray-300 mb-1">
        Message
      </label>
      <textarea
        id="cf-message"
        v-model="form.message"
        required
        rows="5"
        maxlength="5000"
        class="w-full rounded-lg bg-white/5 border border-white/10 px-4 py-3
               text-white placeholder-gray-500 focus:border-cyan-400 focus:ring-1
               focus:ring-cyan-400 transition-colors resize-y"
        placeholder="Tell us about your project..."
      />
    </div>

    <button
      type="submit"
      :disabled="status === 'sending'"
      class="w-full rounded-lg bg-cyan-500 px-6 py-3 font-semibold text-black
             hover:bg-cyan-400 disabled:opacity-50 disabled:cursor-not-allowed
             transition-all duration-200 hover:shadow-lg hover:shadow-cyan-500/25"
    >
      {{ buttonText }}
    </button>

    <p v-if="status === 'success'" class="text-green-400 text-sm text-center">
      Message sent! We'll be in touch soon.
    </p>
    <p v-if="status === 'error'" class="text-red-400 text-sm text-center">
      Something went wrong. Please email us directly at
      <a href="mailto:hello@codecrew.ca" class="underline">hello@codecrew.ca</a>.
    </p>
  </form>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'

// UPDATE THIS to your Worker URL or custom domain
const WORKER_URL = 'https://codecrew-form-worker.<your-subdomain>.workers.dev'

const form = reactive({ name: '', email: '', message: '' })
const status = ref('idle') // idle | sending | success | error

const buttonText = computed(() => {
  const labels = { idle: 'Send Message', sending: 'Sending...', success: 'Sent!', error: 'Send Message' }
  return labels[status.value]
})

async function handleSubmit() {
  status.value = 'sending'
  try {
    const res = await fetch(WORKER_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: form.name, email: form.email, message: form.message }),
    })
    if (res.ok) {
      status.value = 'success'
      form.name = ''
      form.email = ''
      form.message = ''
    } else {
      status.value = 'error'
    }
  } catch {
    status.value = 'error'
  }
}
</script>
```

### Astro Usage

```astro
---
import ContactForm from '../components/interactive/ContactForm.vue';
---
<section id="contact">
  <h2>Let's Build Something Great</h2>

  <p>
    Email us directly at
    <a href="mailto:hello@codecrew.ca">hello@codecrew.ca</a>
    or use the form below.
  </p>

  <ContactForm client:idle />
</section>
```

Using `client:idle` means the form HTML renders server-side immediately (visible, styled, looks complete) and the JavaScript hydrates once the browser is idle. Users won't notice.

---

## If Spam Becomes a Problem (Add Later)

These are all free and can be layered on incrementally. Don't add them upfront — wait until there's an actual problem.

### Option 1: Cloudflare Rate Limiting
- Workers free tier includes 1 rate limiting rule
- Dashboard → Security → WAF → Rate Limiting Rules
- Configure: 10 requests per minute per IP to the Worker URL

### Option 2: Cloudflare Turnstile (CAPTCHA)
- Free, privacy-respecting, better UX than reCAPTCHA
- Add the Turnstile widget to the Vue form (invisible or managed mode)
- Validate the token in the Worker before sending the email
- Docs: https://developers.cloudflare.com/turnstile/

### Option 3: Honeypot Field
- Add a hidden form field that real users won't fill in
- If it has a value, silently reject the submission
- Zero cost, zero user friction, stops basic bots

---

## Updating & Redeploying

```bash
cd codecrew-form-worker
# Make changes to src/index.js
npx wrangler deploy    # Live in ~5 seconds
```

To update environment variables:
```bash
# Public vars: edit wrangler.toml and redeploy
# Secrets: npx wrangler secret put RESEND_API_KEY
```

To view logs:
```bash
npx wrangler tail    # Streams live logs from the Worker
```

---

## File Listing

For reference, the complete project is just these files:

```
codecrew-form-worker/
├── src/
│   └── index.js           # The entire Worker (~60 lines)
├── wrangler.toml           # Configuration + public env vars
├── package.json            # Just wrangler as a dev dependency
└── .gitignore              # node_modules, .wrangler
```

The `package.json` is minimal:

```json
{
  "name": "codecrew-form-worker",
  "private": true,
  "scripts": {
    "dev": "wrangler dev",
    "deploy": "wrangler deploy"
  },
  "devDependencies": {
    "wrangler": "^4"
  }
}
```
