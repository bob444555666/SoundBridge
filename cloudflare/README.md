# SoundBridge 2.0 backend
Cloudflare Worker: https://soundbridge-accounts-api.heyboernathan.workers.dev
D1 database: soundbridge-accounts

## Required Worker secrets / variables
Secrets: STRIPE_SECRET_KEY (live sk_live key), STRIPE_WEBHOOK_SECRET (whsec), RESEND_API_KEY.
Variables: EMAIL_FROM (e.g. SoundBridge <noreply@stone-paper-scissors.com>), APP_ORIGIN (the deployed phone website origin).
Configure these in Cloudflare Worker Settings > Variables and Secrets. Never commit credentials.

## Stripe
Configure a live webhook endpoint at /webhooks/stripe for checkout.session.completed and checkout.session.async_payment_succeeded. Premium is granted only after a verified paid webhook. CAD $3.00 one-time Checkout.
