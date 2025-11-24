# Fizz - AI Chat Assistant with Unique Features

## Overview
Fizz is an AI-powered chat application with revolutionary features NO competitor has: AI Personal Memory that improves over time, Live Collaboration Mode for teams, Conversation Branching for exploring ideas, and Auto-Generated Knowledge Base. It features 9 specialized AI personas plus unlimited custom personas, Viral Hook Generator for creators, and an Apple-inspired design. Built as a full-stack TypeScript application using React, Express, and GPT-4o with vision. Production-ready with Google Sign-In, freemium model ($0 free, $4.99 Plus, $14.99 Pro), and custom domain FizzAI.net deployment.

## User Preferences
Preferred communication style: Simple, everyday language.

## Recent Changes (November 20, 2025)

### Custom Domain Setup - FizzAI.net 🌐
- **Domain**: FizzAI.net purchased and configured
- **DNS Configuration**:
  - A Record: Points to Replit IP 34.111.179.208
  - Status: DNS propagation in progress (30-60 minutes)
  - SSL: Will auto-provision once DNS is live
- **Application Updates**:
  - All SEO metadata uses fizzai.net URLs
  - Stripe redirects configured for custom domain
  - Server automatically detects and uses custom domain in production
- **Next Steps**: 
  - Wait for DNS propagation and SSL provisioning
  - Update Stripe webhook to https://fizzai.net/api/webhook
  - Test full payment flow on live domain

### Production Deployment - LIVE ✅
- **Status**: Application deployed to LIVE MODE with real Stripe payment processing
- **Configuration**:
  - Fizz Plus: price_1SVOt04ZvMd9Y1Q0O3BtIgtG ($4.99/month) ✅
  - Fizz Pro: price_1SVOsz4ZvMd9Y1Q0TGT9Vcaa ($14.99/month) ✅
  - Account: Fizz AI (Live Mode)
  - API Keys: All 4 Replit secrets updated with live keys (sk_live_, pk_live_)
  - Status: Fully operational - 4 products, 4 prices syncing from live Stripe account
- **Live Features**:
  - Real payment processing enabled
  - Production checkout sessions
  - Customer portal for subscription management
  - Ready for real customers and revenue

### Camera & Vision Optimization for Homework
- Upgraded camera resolution to 4K (3840x2160) for maximum clarity on homework problems
- Increased JPEG quality to 95% for crystal-clear text/equation capture
- Added OpenAI "detail: high" parameter to both streaming and polling endpoints for superior OCR and equation recognition
- Enhanced system prompts with homework-specific instructions when images are detected:
  - Step-by-step solution guidance
  - Math work explanation
  - Handwritten text recognition
  - Diagram and graph analysis
- Added debug logging for image processing to troubleshoot OpenAI API interactions

## Unique Competitive Features (November 22, 2025)

### 🌿 AI Personal Memory System
- Fizz learns and remembers user preferences, learning style, goals, and communication patterns
- Responses become increasingly personalized over time
- Auto-extracts key personal insights from conversations
- **Competitive Advantage**: No other AI chat platform has this

### 🔀 Conversation Branching with Timeline Visualization
- Create alternate conversation paths instantly without losing original thread
- Explore "what-if" scenarios simultaneously
- Visual timeline shows all conversation branches
- **Competitive Advantage**: Unique branching UI that no competitor offers

### 👥 Live Collaboration Mode
- Invite teammates/friends to chat together with one AI in real-time
- Multiple users see each other typing and can vote on AI responses
- Perfect for brainstorming, team learning, creative projects
- **Competitive Advantage**: Real-time collaborative chat with AI is unique

### 📚 Auto-Generated Knowledge Base
- System automatically extracts insights, key learnings, and action items from conversations
- Builds personal wiki/knowledge base automatically
- Full-text search across all learnings
- **Competitive Advantage**: No other platform auto-generates knowledge bases

### 🚀 Viral Hook Generator
- Exclusive persona generating viral content hooks with psychology-backed strategies
- Platform-optimized (TikTok, Instagram, YouTube, LinkedIn, etc.)
- Includes expected engagement rates and content strategy

## System Architecture

### UI/UX Decisions
The design adopts a ChatGPT-style minimalist aesthetic with a black and white, grayscale color palette for both light and dark modes. Typography uses a single regular font weight (400), relying on size and spacing for hierarchy. Message bubbles are inspired by ChatGPT, with smoother rounded corners. The application is fully mobile-responsive. AI responses include message action buttons (copy, text-to-speech, rating), a ChatGPT-style typing indicator, and Markdown rendering.

### Technical Implementations

**Frontend:**
Built with React 18 and TypeScript, using Vite, Wouter for routing, and React Query for state management. UI components are developed using shadcn/ui with Radix UI primitives and Tailwind CSS, adhering to an Apple-minimalist aesthetic. Theming uses custom CSS variables and an HSL color system.

**Backend:**
Utilizes Express.js with TypeScript, providing RESTful APIs for conversation management, messages, and AI chat with Server-Sent Events (SSE) for streaming. Includes a fallback polling mechanism for restricted networks.

**Data Storage:**
Uses Drizzle ORM for type-safe database operations, targeting PostgreSQL (via Neon serverless driver) with `conversations`, `messages`, and `users` tables. Messages table includes fields for `isPinned`, `reactions` (JSONB array), `parentMessageId` (for future branching), and `editedAt` timestamp.

**Authentication:**
Handles authentication via Replit Auth using OpenID Connect (OIDC), Passport.js, and PostgreSQL for session management, supporting Google Sign-In. Unauthenticated users have message limits, while authenticated users gain full access, conversation history, and personalized features.

**Payment Processing:**
Integrated with Stripe using Stripe Checkout redirect flow for subscription management. Endpoints handle checkout session creation, customer portal access, and subscription status retrieval, with security checks.

**Feature Specifications:**
Fizz includes 8 distinct AI personas with tailored system prompts, identifying as "Fizz" and using emojis. Free users access 4 core personas (Fizz, Code Expert, Creative Writer, Teacher) with unlimited messages and image upload. Authenticated Plus users get all 8 personas plus unlimited custom personas. Features include speech-to-text input, image upload, camera capture, and clipboard paste for GPT-4o vision analysis. **Homework help is a key strength**, with specific personas trained to solve math problems, analyze diagrams, debug code, and explain scientific concepts from photos. **AI Image Generation** (Plus/Pro only) allows users to request AI-generated images via DALL-E 3, intelligently detecting requests and generating high-quality images. Pricing tiers include Free, Plus ($4.99/month), and Pro ($14.99/month), offering progressive feature sets.

**Unique Features:**
- **Personalized AI Greetings**: AI remembers and uses the user's name for a personalized experience.
- **Message Editing with AI Regeneration**: Users can edit messages and regenerate AI responses, maintaining context.
- **Message Pinning**: Pin messages to highlight important information.
- **Message Reactions**: React to messages with emoji feedback.
- **Conversation Analytics Dashboard**: Provides insights into conversation metrics.
- **Smooth Typewriter Animation**: AI responses appear with a smooth character-by-character reveal.
- **Smart Scroll Behavior**: Viewport scrolls to the first paragraph for large AI responses.
- **AI-Powered Follow-Up Suggestions**: Generates 3 contextual follow-up questions after each AI response.
- **Multi-AI Debate Mode** (Plus/Pro only): Two AI personas debate a user-defined topic.
- **Copy Entire Conversation**: Quick action to copy conversations with timestamps and speaker labels.
- **Universal Search**: Search functionality across all conversations with highlighting and navigation.
- **Keyboard Shortcuts**: Comprehensive shortcuts for power users.
- **Export to Markdown**: Download conversations as formatted Markdown files.
- **Prompt Template Library** (Plus/Pro only): Curated collection of 40+ prompt templates with variable substitution.

## External Dependencies

### AI Service Integration
- **OpenAI API**: For AI chat completions with GPT-4o.

### Third-Party Services
- **Neon Database**: Serverless PostgreSQL hosting.
- **Google Fonts**: Provides the Inter font family.
- **Stripe**: For subscription payment processing.

### UI Dependencies
- **Radix UI**: Headless component primitives.
- **Lucide React**: Iconography.
- **date-fns**: Date manipulation utilities.
- **Embla Carousel**: Carousel functionality.
- **cmdk**: Command palette components.
- **class-variance-authority**: Type-safe variant styling.
- **Tailwind CSS plugins**: PostCSS and Autoprefixer.