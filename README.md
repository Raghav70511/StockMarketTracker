# Stock Market App

AI-powered stock market tracking application with real-time alerts, interactive charts, and company insights.

## Features

- **Real-time Stock Tracking**: Interactive line and candlestick charts with historical data
- **Personalized Watchlists**: Track your favorite stocks with custom alerts
- **Smart Alerts**: Email notifications for price changes and volume spikes
- **Company Insights**: Financial data, news, analyst ratings, and sentiment analysis
- **AI-Powered Summaries**: Daily digests and earnings report notifications
- **Admin Dashboard**: Manage stocks, publish news, and monitor user activity

## Tech Stack

- **Frontend**: Next.js, TypeScript, TailwindCSS, Shadcn UI
- **Backend**: Better Auth, MongoDB, Inngest
- **APIs**: Finnhub (market data), Google Gemini (AI)
- **Email**: Nodemailer

## Prerequisites

- [Node.js](https://nodejs.org/en) (v18+)
- [Git](https://git-scm.com/)
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone https://github.com/adrianhajdin/signalist_stock-tracker-app.git
cd signalist_stock-tracker-app
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```env
NODE_ENV='development'
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# FINNHUB
NEXT_PUBLIC_FINNHUB_API_KEY=
FINNHUB_BASE_URL=https://finnhub.io/api/v1

# MONGODB
MONGODB_URI=

# BETTER AUTH
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# GEMINI
GEMINI_API_KEY=

# NODEMAILER
NODEMAILER_EMAIL=
NODEMAILER_PASSWORD=
```

4. Get your API keys:
   - [MongoDB Atlas](https://www.mongodb.com/products/platform/atlas-database)
   - [Finnhub](https://finnhub.io)
   - [Google Gemini](https://aistudio.google.com)
   - [Inngest](https://www.inngest.com)

5. Run the development server:
```bash
npm run dev
npx inngest-cli@latest dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.
