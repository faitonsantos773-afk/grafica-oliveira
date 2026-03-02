# grafica-oliveira

A Next.js application for Gráfica Oliveira with Vercel Speed Insights integration.

## Features

- ⚡️ Next.js 14 with App Router
- 📊 Vercel Speed Insights for performance monitoring
- 🎨 TypeScript support
- 🧹 ESLint configuration

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun package manager

### Installation

```bash
# Install dependencies
npm install

# Run the development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Speed Insights

This project includes Vercel Speed Insights to track real-world performance metrics. The `<SpeedInsights />` component is integrated in the root layout (`app/layout.tsx`).

### What's Tracked

Speed Insights automatically tracks:
- Core Web Vitals (LCP, FID, CLS, INP)
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)

### Viewing Analytics

After deploying to Vercel:
1. Go to your Vercel dashboard
2. Select your project
3. Click the "Speed Insights" tab
4. View real-time performance data

## Deployment

Deploy to Vercel with one click:

```bash
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments on push.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights](https://vercel.com/docs/speed-insights)
- [Vercel Deployment](https://vercel.com/docs)
