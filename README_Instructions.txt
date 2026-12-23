===========================================
PANNA PREDICTION DASHBOARD — DEPLOYMENT GUIDE
===========================================

FILES:
  - index.html — Complete dashboard (single file, all data + code included)
  - v21_all.js — Data file (backup, used by dashboard_client.html)
  - dashboard_client.html — Dashboard code (uses v21_all.js separately)

DEPLOYMENT OPTIONS:
  Option A: Single file (simplest)
    Just upload index.html to GitHub and connect via Vercel.

  Option B: Two files (for easier data updates)
    Upload dashboard_client.html + v21_all.js to GitHub.

==================================
SUPABASE SETUP (Required for multi-device data sync)
==================================

1. Create a Supabase project at https://supabase.com
2. Go to SQL Editor and run this SQL:

   CREATE TABLE market_data (
     id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     market TEXT NOT NULL,
     date TEXT NOT NULL,
     op INTEGER NOT NULL,
     cp INTEGER NOT NULL,
     jd INTEGER,
     created_at TIMESTAMPTZ DEFAULT NOW(),
     UNIQUE(market, date)
   );

   -- Enable Row Level Security
   ALTER TABLE market_data ENABLE ROW LEVEL SECURITY;

   -- Allow all operations with anon key (simple setup)
   CREATE POLICY "Allow all" ON market_data
     FOR ALL USING (true) WITH CHECK (true);

3. Get your credentials from Project Settings > API:
   - Project URL (looks like https://xxxx.supabase.co)
   - anon/public key

4. In index.html, replace these two lines near the top:
   const SUPABASE_URL = 'YOUR_SUPABASE_URL';
   const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';

   With your actual values:
   const SUPABASE_URL = 'https://xxxx.supabase.co';
   const SUPABASE_ANON_KEY = 'eyJhbGciOi...your-key-here';

==================================
GITHUB + VERCEL DEPLOYMENT
==================================

1. Create a GitHub repository (e.g., "panna-dashboard")
2. Upload index.html to the repo
3. Go to https://vercel.com and import the GitHub repo
4. Deploy — Vercel will give you a URL like https://panna-dashboard.vercel.app

==================================
HOW TO USE — DATA INPUT
==================================

1. Go to "Data Input" tab
2. Enter daily results for each market:
   - Select market, enter date, Open Panna, Close Panna, Jodi
   - Click "Add" for each market
   - OR use "Bulk Input" to enter all 14 markets at once
3. After entering ALL markets for a day, click "Recalculate All Predictions"
4. This will:
   - Run the full scoring engine on new data
   - Update backtest hit/miss for new entries
   - Update day-by-day view
   - Update backtest stats
   - Generate next-day predictions
5. Check Predictions tab for updated next-day predictions

==================================
DATA STORAGE
==================================

With Supabase configured:
  - Data is stored in cloud database
  - Works across all devices and browsers
  - Multiple users can add data

Without Supabase (fallback):
  - Data is stored in browser localStorage
  - Only works on the same device/browser
  - Data is lost if browser data is cleared

==================================
NOTES
==================================

- 220 valid pannas = 120 SP + 90 DP + 10 Triple
- The scoring engine runs entirely in the browser (no server needed)
- Predictions use the same algorithm and weights as the main system
- XXX in data means market was closed (holiday) — skip those days
