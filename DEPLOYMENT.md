# Deployment Guide - Financial Control Platform

This guide will help you deploy your Financial Control Platform to Vercel with Supabase backend.

## Prerequisites

- Node.js 16+ installed
- A Vercel account (free tier works)
- A Supabase account (free tier works)
- Git installed

## Step 1: Set Up Supabase Database

1. **Go to your Supabase project dashboard**:
   - URL: https://supabase.com/dashboard/project/juklumdtyrxjustfqhvl

2. **Run the database schema**:
   - Navigate to the SQL Editor in your Supabase dashboard
   - Copy the entire contents of `supabase-schema.sql`
   - Paste it into the SQL Editor
   - Click "Run" to execute the schema

3. **Verify tables were created**:
   - Go to the "Table Editor" tab
   - You should see these tables:
     - `user_profiles`
     - `user_settings`
     - `income_entries`
     - `expenses`
     - `debts`

4. **Configure email authentication** (Optional but recommended):
   - Go to Authentication > Settings
   - Configure your email provider or use Supabase's default
   - Set the site URL to your Vercel deployment URL (you'll get this after deployment)

## Step 2: Install Dependencies

```bash
npm install
```

## Step 3: Test Locally

```bash
npm start
```

Your app should open at http://localhost:3000

**Test the following:**
- Register a new account
- Login
- Add income entries
- Add expenses
- Check the purchase checker
- Update settings

## Step 4: Deploy to Vercel

### Option A: Using Vercel CLI (Recommended)

1. **Install Vercel CLI**:
```bash
npm install -g vercel
```

2. **Login to Vercel**:
```bash
vercel login
```

3. **Deploy**:
```bash
vercel
```

Follow the prompts:
- Set up and deploy? **Y**
- Which scope? Select your account
- Link to existing project? **N**
- What's your project's name? **financial-control-platform**
- In which directory is your code located? **.**
- Want to override settings? **N**

4. **Set environment variables**:
```bash
vercel env add REACT_APP_SUPABASE_URL
```
Paste: `https://juklumdtyrxjustfqhvl.supabase.co`

```bash
vercel env add REACT_APP_SUPABASE_ANON_KEY
```
Paste: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imp1a2x1bWR0eXJ4anVzdGZxaHZsIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjcxNDU5NjYsImV4cCI6MjA4MjcyMTk2Nn0.5jxxi_qeq6hqCCyLUHqMs1Ro5YEXnLbhFqBpxhVoLuE`

Select: **Production, Preview, and Development**

5. **Deploy to production**:
```bash
vercel --prod
```

### Option B: Using Vercel Dashboard

1. **Go to Vercel Dashboard**: https://vercel.com

2. **Import Project**:
   - Click "Add New..." > "Project"
   - Import your Git repository
   - Vercel will auto-detect it's a Create React App

3. **Configure Environment Variables**:
   - Before deploying, add these environment variables:
     - `REACT_APP_SUPABASE_URL` = `https://juklumdtyrxjustfqhvl.supabase.co`
     - `REACT_APP_SUPABASE_ANON_KEY` = `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Imp1a2x1bWR0eXJ4anVzdGZxaHZsIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjcxNDU5NjYsImV4cCI6MjA4MjcyMTk2Nn0.5jxxi_qeq6hqCCyLUHqMs1Ro5YEXnLbhFqBpxhVoLuE`

4. **Deploy**:
   - Click "Deploy"
   - Wait for build to complete

## Step 5: Update Supabase Settings

1. **Add your Vercel URL to Supabase**:
   - Go to Supabase Dashboard > Authentication > URL Configuration
   - Add your Vercel deployment URL to "Site URL"
   - Add your Vercel URL to "Redirect URLs"
   - Example: `https://financial-control-platform.vercel.app`

2. **Test email confirmations**:
   - Register a new user on your deployed app
   - Check that confirmation emails are working
   - If using Supabase's default email, check spam folder

## Step 6: Verify Deployment

Visit your deployed URL and test:

1. ✅ Register a new account
2. ✅ Receive confirmation email (if enabled)
3. ✅ Login with credentials
4. ✅ Add income and expenses
5. ✅ Data persists after logout/login
6. ✅ Purchase checker works
7. ✅ Settings update correctly

## Troubleshooting

### Build Fails

- Check that all environment variables are set correctly
- Verify `package.json` dependencies are correct
- Check build logs in Vercel dashboard

### Database Connection Issues

- Verify Supabase URL is correct
- Check that Row Level Security policies are active
- Verify the anon key is correct

### Authentication Issues

- Check Supabase email settings
- Verify redirect URLs are configured
- Check browser console for errors

### Data Not Persisting

- Verify database schema was created correctly
- Check browser console for Supabase errors
- Verify Row Level Security policies allow user access

## Architecture Overview

### Frontend (Vercel)
- React 18 with Create React App
- TailwindCSS via CDN
- Lucide React icons
- Supabase JS Client

### Backend (Supabase)
- PostgreSQL database
- Row Level Security (RLS) enabled
- Authentication with email/password
- Automatic user profile creation via triggers

### Data Structure
- `user_profiles`: User display information
- `user_settings`: Financial settings (income, emergency fund)
- `income_entries`: Income tracking
- `expenses`: Expense tracking with need/want categorization
- `debts`: Debt tracking

## Features

- ✅ Secure authentication with email verification
- ✅ Real-time data persistence
- ✅ Income and expense tracking
- ✅ Budget categorization (needs vs wants)
- ✅ Purchase affordability checker
- ✅ Emergency fund tracking
- ✅ Debt management
- ✅ Multi-user support with data isolation

## Security

- Row Level Security ensures users can only access their own data
- Environment variables keep sensitive keys secure
- Password hashing handled by Supabase Auth
- HTTPS enforced by Vercel

## Cost

With the free tiers:
- **Vercel**: Free for personal projects
- **Supabase**: Free up to 500MB database, 2GB file storage, 50,000 monthly active users

## Support

For issues or questions:
- Check Vercel documentation: https://vercel.com/docs
- Check Supabase documentation: https://supabase.com/docs
- Review application logs in Vercel dashboard
- Check database logs in Supabase dashboard
