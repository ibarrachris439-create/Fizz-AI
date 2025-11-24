# Fizz Design Guidelines

## Design Approach
**Reference-Based Hybrid**: Drawing from Apple's minimalist aesthetic and ChatGPT's clean interface patterns. Apple's design language provides the visual foundation (subtle depth, generous spacing, refined typography), while ChatGPT informs the chat interaction patterns.

## Typography

**Primary Font**: SF Pro Display (Apple) or Inter (web alternative) via Google Fonts
- Hero Headline: text-5xl/text-6xl, font-bold, tracking-tight
- Section Headers: text-3xl/text-4xl, font-semibold
- Feature Titles: text-xl, font-semibold
- Body Text: text-base/text-lg, font-normal, leading-relaxed
- Chat Messages: text-sm/text-base, font-normal
- Pricing: text-5xl for prices, text-sm for details

**Secondary Font**: SF Pro Text or system-ui for UI elements and smaller text

## Layout System
**Spacing Scale**: Tailwind units of **4, 6, 8, 12, 16, 20, 24**
- Section padding: py-20 (desktop), py-12 (mobile)
- Component spacing: gap-8 or gap-12
- Container max-width: max-w-7xl for sections, max-w-4xl for chat
- Grid gaps: gap-6 or gap-8

## Core Components

### Landing Page Structure (6 sections)

**1. Hero Section** (h-screen)
- Full-viewport hero with gradient background
- Centered content: Large headline + subheadline + dual CTA buttons
- Buttons with backdrop-blur-xl bg-white/10 treatment
- Floating preview of chat interface (subtle shadow, rounded-2xl)

**2. Features Grid** (3 columns desktop, 1 mobile)
- Icon + Title + Description cards
- Subtle border, rounded-xl, p-8
- Icons: 24px Heroicons outline style

**3. Chat Demo Section**
- Full-width interactive preview or static screenshot
- Showcase conversation flow with sample messages
- Highlight key features (streaming, context awareness)

**4. Pricing Cards** (3 columns)
- Elevated cards with rounded-2xl, shadow-lg
- Free tier: Basic border
- $7 Premium: Subtle highlight border
- $15 Pro: Bold accent border + "Most Popular" badge
- Each card: Plan name, price (large), 5-6 bullet benefits, CTA button
- Consistent card height with flexbox

**5. Social Proof / Stats**
- 3-column stat display
- Large numbers (text-4xl) + descriptive labels
- Clean dividers between stats

**6. Footer**
- Two-column layout: Brand info + Quick links
- Newsletter signup inline
- Social icons (subtle, 20px)

### Chat Interface Structure

**Main Layout**
- Sidebar (w-64, fixed): Conversation history, new chat button, settings
- Main chat area: Full height, max-w-4xl centered
- Input at bottom: Fixed position, subtle elevation

**Message Components**
- User messages: Right-aligned, bg-gray-100, rounded-2xl, px-4 py-3
- AI messages: Left-aligned, full-width, py-4
- Avatar icons: 32px circles
- Timestamp: text-xs, subtle opacity

**Input Area**
- Rounded-full text input with shadow-sm
- Send button integrated (right side)
- Auto-expanding textarea (max 5 lines)
- Subtle border focus state

## Visual Treatment

**Glassmorphism**: Use sparingly for hero CTAs and navigation
- backdrop-blur-xl
- bg-white/10 or bg-black/10
- border border-white/20

**Shadows**: Subtle, layered depth
- Cards: shadow-sm to shadow-lg
- Chat input: shadow-md
- Pricing cards: shadow-xl

**Borders**: Thin, subtle (1px)
- border-gray-200 for light mode
- rounded-xl to rounded-2xl consistently

**Spacing Rhythm**
- Sections: py-20 to py-32
- Cards: p-6 to p-8
- Buttons: px-6 py-3

## Images

**Hero Image**: Full-width abstract gradient or AI-themed illustration behind hero content
- Position: Background with overlay
- Treatment: Subtle blur or gradient overlay for text legibility

**Feature Icons**: Use Heroicons (outline style) - not images
**Chat Interface**: Optional screenshot or live preview showing sample conversation

## Animations
**Minimal Motion**:
- Fade-in on scroll for sections (subtle, once)
- Hover lift on pricing cards (translate-y-1)
- Streaming text effect for AI responses in chat
- No parallax, no continuous animations

## Navigation
- Sticky header with blur background (backdrop-blur-md)
- Logo left, nav links center, CTA button right
- Mobile: Hamburger menu (slide-in drawer)

This creates a professional, Apple-inspired experience that feels premium while maintaining ChatGPT's conversational simplicity.