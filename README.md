# Phinance Assessment

Questionario operativo per Phinance Partners con dashboard analytics.

## Stack
- **Frontend**: Single HTML file (vanilla JS, no framework) in `/public/index.html`
- **Backend**: Vercel Serverless Function in `/api/responses.js`
- **Database**: Supabase (PostgreSQL)

## Environment Variables (set in Vercel)
- `SUPABASE_URL` = `https://tzfddwztxzvembwgntgh.supabase.co`
- `SUPABASE_ANON_KEY` = `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InR6ZmRkd3p0eHp2ZW1id2dudGdoIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzMxNDkxOTIsImV4cCI6MjA4ODcyNTE5Mn0.64GjC2QlJdk3A9JudMMaI-vRmqtDsBhGzSsR0GCf7lI`

## Deploy to Vercel
1. Push to GitHub
2. Import project in Vercel
3. Set environment variables
4. Deploy
