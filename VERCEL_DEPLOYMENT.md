# Fizz - Vercel Deployment Guide

## Deployment Architecture

**Frontend (React):** Vercel  
**Backend (Express API):** Vercel Serverless Functions  
**Database:** Neon PostgreSQL  
**Payments:** Stripe  
**Auth:** Google Sign-In

---

## Step 1: Prepare Your Repository

```bash
# Initialize git repository (if not already done)
git init
git add .
git commit -m "Initial Fizz commit"

# Create on GitHub
# Then push: git remote add origin <your-repo>
# git push -u origin main
```

---

## Step 2: Convert to Vercel Structure

Create `api/` folder for serverless functions:

```bash
mkdir -p api
```

Create `api/index.ts` (your Express server as a serverless function):

```typescript
import express from "express";
import { createViteServer } from "vite";

const app = express();

// Import your routes
import { setupRoutes } from "../server/routes";

// Setup all routes
setupRoutes(app);

// Export for Vercel
export default app;
```

Update `vercel.json`:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "/api/index.ts"
    }
  ],
  "functions": {
    "api/**/*.ts": {
      "runtime": "nodejs18.x",
      "memory": 1024,
      "maxDuration": 30
    }
  }
}
```

---

## Step 3: Setup Vercel Project

### Option A: Using Vercel CLI
```bash
npm i -g vercel
vercel login
vercel
# Follow prompts, select your repo
```

### Option B: Using Vercel Dashboard
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Configure project settings (see below)

---

## Step 4: Environment Variables on Vercel

In Vercel Dashboard → Settings → Environment Variables, add:

### **Production:**
```
NODE_ENV=production
DATABASE_URL=postgresql://user:password@host/database
OPENAI_API_KEY=sk-...
VITE_STRIPE_PUBLIC_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
VITE_EFFECTIVEGATE_AD_SLOT=your_slot
VITE_ADSTERRA_BANNER_ID=your_banner
```

### **Preview (Optional):**
```
NODE_ENV=development
DATABASE_URL=postgresql://test_user:password@host/test_db
OPENAI_API_KEY=sk-...
VITE_STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
```

---

## Step 5: Database Setup

### Using Neon (PostgreSQL)
1. Create account at [neon.tech](https://neon.tech)
2. Create new project/database
3. Copy connection string: `postgresql://user:password@host/database`
4. Add as `DATABASE_URL` in Vercel

### Run Migrations:
```bash
npm run db:push
```

Or post-deploy (after first deployment):
```
vercel env pull .env.local
npm run db:push
```

---

## Step 6: Stripe Webhook Setup

1. Go to [Stripe Dashboard](https://dashboard.stripe.com)
2. Developers → Webhooks → Add Endpoint
3. **Endpoint URL:** `https://your-domain.vercel.app/api/webhook`
4. **Events to send:**
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
5. Copy webhook secret → Set as `STRIPE_WEBHOOK_SECRET` in Vercel

---

## Step 7: Custom Domain (Optional)

In Vercel Dashboard → Domains:
1. Add your domain (e.g., fizzai.net)
2. Update DNS records from your registrar
3. Vercel auto-provisions SSL

---

## Step 8: Deploy

```bash
vercel --prod
```

Or push to main branch (auto-deploys if set to production).

---

## File Structure for Vercel

```
fizz-export/
├── api/
│   └── index.ts          # Express server as serverless function
├── client/
│   └── src/              # React frontend
├── server/
│   ├── routes.ts         # API route handlers
│   ├── storage.ts        # Database operations
│   └── ...
├── shared/
│   └── schema.ts         # Database schemas
├── public/               # Static assets
├── vercel.json           # Vercel configuration
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.ts
```

---

## Key Configuration Files

### `vite.config.ts` - Update build output:
```typescript
export default defineConfig({
  build: {
    outDir: 'dist',
    emptyOutDir: true,
  },
})
```

### `package.json` - Build scripts:
```json
{
  "scripts": {
    "dev": "tsx server/index.ts",
    "build": "vite build && tsc --noEmit",
    "db:push": "drizzle-kit push",
    "start": "node api/index.ts"
  }
}
```

---

## Deployment Checklist

- [ ] GitHub repository created and pushed
- [ ] Vercel project linked
- [ ] All environment variables set
- [ ] Database (Neon) connected and migrations run
- [ ] Stripe products created with correct price IDs
- [ ] Stripe webhook configured
- [ ] Custom domain added (optional)
- [ ] First deploy successful
- [ ] Test sign-in with Google
- [ ] Test chat functionality
- [ ] Test payment flow (with test Stripe keys first)

---

## Troubleshooting

### Build fails
```bash
# Clear cache and rebuild
vercel env pull .env.local
npm install
npm run build
```

### Database connection error
- Verify `DATABASE_URL` is correct
- Check Neon IP whitelist allows Vercel IPs
- Run: `npm run db:push` to ensure schema exists

### Stripe webhook not firing
- Verify endpoint URL is correct
- Check Stripe webhook secret matches
- View webhook logs in Stripe Dashboard

### Frontend not loading
- Check `vite.config.ts` build output
- Verify static assets in `public/` folder
- Check browser console for errors

---

## Performance Tips

- Use Vercel Analytics to monitor performance
- Enable automatic image optimization
- Set cache headers in `vercel.json`
- Use serverless function regions closest to users

---

## Post-Deployment

1. **Monitor:** Vercel Dashboard → Analytics
2. **Logs:** `vercel logs` or Dashboard → Functions
3. **Updates:** Push to main branch (auto-deploys)
4. **Rollback:** Dashboard → Deployments → Promote previous version

---

## Support

If deployment fails, check:
1. Vercel build logs: Dashboard → Deployments → Build logs
2. Runtime logs: Dashboard → Functions
3. Database: Can you connect locally? (`psql $DATABASE_URL`)
4. Environment variables: All set in Vercel? No typos?

Your Fizz app is now ready for Vercel! 🚀
