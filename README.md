# IA FoodBoost - Starter

Minimal starter repo for the IA FoodBoost project.

## Quickstart (local)
1. Copy `.env.example` to `.env` and fill the variables.
2. `npm install`
3. `npm run dev` (runs Next.js dev server)
4. Start worker: `npm run worker` in another terminal

## What is included
- Next.js minimal pages: index, planos (placeholder)
- API routes: /api/webhooks/hotmart, /api/activate, /api/upload (stub)
- Worker: worker/worker.js that shows how to process a BullMQ job calling Replicate (stub)
- lib stubs: db, mailer, ia-client

This repo is a starter. Replace environment variables and implement real DB storage / S3 uploads for production.
