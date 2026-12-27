# Cloudflare Free Agent

A persistent AI chat agent built on the Cloudflare Agents SDK. It uses **Workers AI** (no OpenAI/Anthropic API key), **SQLite-backed Durable Objects**, WebSockets, and a browser chat UI.

> Adapted from Cloudflare's official [Agents Starter](https://github.com/cloudflare/agents-starter).

## Features

- Persistent conversations backed by a Durable Object.
- Streaming chat with automatic WebSocket reconnection.
- Workers AI model, no third-party model API key.
- Image input/vision support.
- Server tools, browser-side tools, approval-gated calculations.
- Durable scheduled tasks.
- MCP server connection controls in the UI.
- GitHub Actions deploys to Cloudflare on pushes to `main`.

## Deploy

1. Create a Cloudflare account and enable Workers AI.
2. Create an API token with permission to deploy Workers and manage the required Durable Object/Workers AI resources. Use least privilege.
3. Find your Cloudflare Account ID in the dashboard.
4. In GitHub, open **Settings → Secrets and variables → Actions** and add:
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
5. Push to `main` or run the **Deploy** workflow manually.

The Worker name is `cloudflare-free-agent`; after successful deployment:

`https://cloudflare-free-agent.<your-workers-subdomain>.workers.dev`

## Run locally

Requires Node.js 22+ and a Cloudflare account because Workers AI runs remotely.

```bash
npm install
npx wrangler login
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Free-tier notes

This is designed for Cloudflare's free offerings, but **free does not mean unlimited**. Workers AI has model-specific usage allowances and account limits; Workers, Durable Objects, storage, and network usage are also subject to current quotas. Check your Cloudflare dashboard and current pricing/limits. Requests may be throttled or require an upgrade if limits are exceeded.

## Security

The deployed demo is publicly reachable. Anyone who can reach the URL may be able to use the chat and consume your AI quota. Add authentication and rate limiting before sharing it broadly. Never commit API tokens. Connect only trusted MCP servers.

## Customize

- System prompt and tools: `src/server.ts`
- Chat UI: `src/app.tsx` and `src/styles.css`
- Model: `src/server.ts` (choose one available to your Workers AI account)
- Worker name: `wrangler.jsonc`

## فارسی

### عامل هوش مصنوعی روی Cloudflare

این پروژه یک دستیار گفت‌وگومحور مبتنی بر Agents SDK کلادفلر است. برای اجرای مدل از **Workers AI** استفاده می‌کند و به کلید API سرویس‌های OpenAI یا Anthropic نیاز ندارد. تاریخچه گفتگو در Durable Objects و پایگاه داده SQLite ذخیره می‌شود.

**امکانات:** ذخیره ماندگار گفتگوها، پاسخ‌دهی جریانی و WebSocket، ارسال تصویر، ابزارهای سمت سرور و مرورگر، تأیید کاربر برای عملیات حساس، زمان‌بندی وظایف، اتصال MCP و استقرار خودکار با GitHub Actions.

**راه‌اندازی:** در تنظیمات مخزن GitHub و بخش **Secrets and variables → Actions** دو Secret با نام‌های `CLOUDFLARE_API_TOKEN` و `CLOUDFLARE_ACCOUNT_ID` اضافه کنید. سپس به شاخه `main` پوش کنید یا Workflow استقرار را دستی اجرا کنید.

**توجه:** پلن رایگان نامحدود نیست. سهمیه Workers AI و محدودیت‌های Workers و Durable Objects را در داشبورد Cloudflare بررسی کنید. پس از انتشار عمومی، هر فردی که نشانی عامل را داشته باشد ممکن است از سهمیه حساب شما استفاده کند؛ قبل از استفاده عمومی، احراز هویت و محدودسازی نرخ درخواست را اضافه کنید.

## License

MIT. See [LICENSE](./LICENSE).
