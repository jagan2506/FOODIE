# Smart Food Waste Tracker - Setup Guide

## Quick Start

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```

3. **Open in Browser**
   - Navigate to `http://localhost:5173`

## Database Setup (Supabase)

The app is configured to work with the provided Supabase instance. If you need to set up your own:

1. Create a new Supabase project
2. Run the migrations in order:
   - `20251017114947_create_food_waste_tracker.sql`
   - `20251217000000_enable_demo_access.sql`
3. Update `.env` with your Supabase URL and anon key

## Features

- ✅ Track food waste by category and amount
- ✅ View waste statistics and trends
- ✅ Get personalized tips based on waste patterns
- ✅ View and filter waste history
- ✅ Responsive design with beautiful gradients
- ✅ Real-time data with Supabase

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Database**: Supabase (PostgreSQL)
- **Deployment**: Ready for Vercel/Netlify

## Project Structure

```
src/
├── components/
│   ├── Dashboard.tsx      # Main stats and overview
│   ├── WasteForm.tsx      # Add new waste entries
│   ├── WasteHistory.tsx   # View and manage entries
│   └── TipsPanel.tsx      # Smart tips based on data
├── lib/
│   └── supabase.ts        # Database client and types
├── App.tsx                # Main app component
├── main.tsx              # App entry point
└── index.css             # Tailwind imports
```

## Demo Mode

The app currently runs in demo mode with anonymous access enabled. All users share the same data for demonstration purposes.