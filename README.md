# Financial Control Platform

A comprehensive personal finance management application that helps you track income, expenses, and maintain budgeting discipline.

## Features

- 🔐 Secure user authentication with Supabase
- 💰 Income and expense tracking
- 📊 Budget categorization (needs vs wants)
- 💡 Purchase affordability checker
- 🎯 Emergency fund tracking
- 📈 Real-time financial status dashboard
- 🔒 Data isolation per user with Row Level Security

## Tech Stack

- **Frontend**: React 18, TailwindCSS
- **Backend**: Supabase (PostgreSQL + Auth)
- **Hosting**: Vercel
- **Icons**: Lucide React

## Quick Start

### Local Development

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create `.env.local` with your Supabase credentials:
   ```
   REACT_APP_SUPABASE_URL=your_supabase_url
   REACT_APP_SUPABASE_ANON_KEY=your_anon_key
   ```

4. Start the development server:
   ```bash
   npm start
   ```

5. Open http://localhost:3000

### Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions to Vercel.

## Database Setup

Run the SQL schema in `supabase-schema.sql` in your Supabase SQL Editor to create all necessary tables and Row Level Security policies.

## Project Structure

```
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── App.js              # Main application (Supabase version)
│   ├── App.localStorage.js # Legacy localStorage version
│   ├── index.js            # React entry point
│   └── supabaseClient.js   # Supabase configuration
├── supabase-schema.sql     # Database schema
├── vercel.json             # Vercel configuration
├── DEPLOYMENT.md           # Deployment guide
└── package.json            # Dependencies
```

## License

MIT
