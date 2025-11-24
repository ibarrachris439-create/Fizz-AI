# Fizz - Complete Export Guide

## Quick Start
Your complete Fizz application is packaged in `fizz-export.tar.gz` (198KB).

Extract it:
```bash
tar -xzf fizz-export.tar.gz
cd fizz-export
npm install
```

---

## Environment Variables Required

### Required for All Installations:
```
NODE_ENV=production
PORT=5000
DATABASE_URL=postgresql://user:password@host:port/dbname
OPENAI_API_KEY=sk-...
```

### Required for Authentication (Google Sign-In):
```
VITE_REPLIT_AUTH_URL=http://localhost:5000/api/auth
REPLIT_AUTH_URL=http://localhost:5000/api/auth
```

### Required for Stripe (Payment Processing):
```
STRIPE_SECRET_KEY=sk_live_...
VITE_STRIPE_PUBLIC_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Optional Features:
```
# Ad Networks (only for landing page)
VITE_EFFECTIVEGATE_AD_SLOT=your_slot_id
VITE_ADSTERRA_BANNER_ID=your_banner_id
```

---

## Database Schema

### Tables
1. **users** - User accounts and subscriptions
2. **conversations** - Chat conversations
3. **messages** - Chat messages with reactions, pinning, editing
4. **custom_personas** - User-created AI personas
5. **sessions** - Auth session storage

### Key Fields
- `users.plan`: "free" | "plus" | "pro"
- `users.stripeCustomerId`: Links to Stripe customer
- `users.memory`: JSONB array for AI personal memory
- `messages.reactions`: JSONB array of {emoji, userId}
- `messages.isPinned`: "true" or "false" (text)
- `messages.parentMessageId`: For conversation branching

---

## Deploying on Your New Platform

### Option 1: Vercel/Netlify (Frontend) + Node.js Backend
```bash
# Frontend (client/src)
npm run build

# Backend (server/index.ts)
Deploy as Node.js API with DATABASE_URL and API keys
```

### Option 2: Docker Deployment
```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD npm start
```

### Option 3: Full-Stack Platform (Fly.io, Railway, Render)
- Set DATABASE_URL, OPENAI_API_KEY, STRIPE_SECRET_KEY
- Run: `npm run dev` (development) or `npm start` (production)
- Server runs on PORT (default 5000)

---

## Project Structure

```
fizz-export/
├── client/
│   └── src/
│       ├── pages/          # React pages (chat, landing, etc)
│       ├── components/     # Reusable UI components
│       ├── lib/           # Utilities, query client, auth
│       └── index.css      # Tailwind + custom colors
├── server/
│   ├── routes.ts          # All API endpoints
│   ├── storage.ts         # Database operations
│   ├── index.ts           # Express server setup
│   └── vite.ts            # Vite dev server
├── shared/
│   └── schema.ts          # Database schemas + Zod validation
├── package.json           # Dependencies
├── tsconfig.json          # TypeScript config
└── vite.config.ts         # Vite bundler config
```

---

## Key API Endpoints

### Authentication
- `GET /api/auth/user` - Get current user
- `GET /api/login` - Google Sign-In
- `POST /api/logout` - Sign out

### Chat
- `POST /api/messages` - Send message (SSE streaming)
- `GET /api/messages/:conversationId` - Get messages
- `PATCH /api/messages/:id` - Edit message
- `GET /api/conversations` - List conversations
- `POST /api/conversations` - Create conversation

### Personas
- `GET /api/personas` - List AI personas
- `POST /api/custom-personas` - Create custom persona
- `GET /api/custom-personas` - List user's custom personas

### Subscriptions
- `GET /api/subscription-status` - Check user plan
- `POST /api/create-checkout-session` - Start Stripe checkout
- `GET /api/customer-portal` - Access Stripe customer portal

### Debate Mode
- `POST /api/debate` - Stream debate between 2 personas

---

## Critical Configuration Files

### `vite.config.ts`
- Frontend + backend bundling on same port
- Auto-reload on changes
- Already configured - don't modify

### `drizzle.config.ts`
- Database migration settings
- Uses Neon PostgreSQL driver

### `tailwind.config.ts`
- Dark mode with CSS variables
- Custom color system with HSL values

### `tsconfig.json`
- Path aliases: `@/` = client/src, `@shared/` = shared, etc.

---

## AI Model Used
**GPT-4o-mini** for all AI responses (optimized for speed)
- Chat completions
- Follow-up suggestions
- Debate mode
- Custom persona interactions

---

## Styling System
- **Tailwind CSS** + shadcn/ui components
- **Dark mode**: CSS classes + localStorage
- **Colors**: HSL custom properties in `index.css`
- **Typography**: Inter font via Google Fonts

---

## Payment Integration (Stripe)
1. Create Stripe account and products:
   - Fizz Plus: $4.99/month
   - Fizz Pro: $14.99/month
2. Set `STRIPE_SECRET_KEY` and `VITE_STRIPE_PUBLIC_KEY`
3. Configure webhook: `/api/webhook` for subscription updates
4. Update `.env` with your Stripe price IDs in `server/routes.ts`

---

## Database Migration

From Replit Neon → Your Platform:

```bash
# Export from Neon:
pg_dump -h [neon-host] -U [user] -d [db] > backup.sql

# Import to new PostgreSQL:
psql -h [new-host] -U [user] -d [new-db] < backup.sql
```

Then run Drizzle migrations:
```bash
npm run db:push
```

---

## Performance Tips
✅ Plain text streaming (no Markdown re-parsing)
✅ 60fps token batching for smooth UI
✅ Lazy loading for non-critical pages
✅ React Query for intelligent caching

---

## Support
All source code is included. Key files to customize:
- `shared/personas.ts` - AI persona system prompts
- `client/src/index.css` - Colors and styling
- `client/src/pages/chat.tsx` - Chat UI
- `server/routes.ts` - All backend logic

Good luck with your new platform! 🚀
