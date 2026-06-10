# Paws & Pals Admin Setup Guide

## Dashboard Integration with Supabase

The admin dashboard is now integrated with Supabase to fetch real pending verification data from your database.

### Setup Instructions

#### 1. Configure Supabase Credentials

Open `config.js` and add your Supabase credentials:

```javascript
const CONFIG = {
    SUPABASE_URL: 'https://your-project.supabase.co',
    SUPABASE_ANON_KEY: 'your-anon-key-here'
};
```

**How to find your credentials:**
1. Go to [supabase.com](https://supabase.com)
2. Sign in to your project
3. Navigate to **Settings** → **API**
4. Copy your **Project URL** and **Anon Key**
5. Paste them in `config.js`

#### 2. Database Requirements

The dashboard expects the following columns in your `profiles` table:
- `id` (UUID)
- `username` (text)
- `full_name` (text)
- `verificationStatus` (text) - should be set to `'pending'` for pending verifications
- `created_at` (timestamp)

**Optional fields** (for enhanced verification display):
- `email` (if available)
- `id_front_url` (for ID verification)
- `id_back_url` (for ID verification)

#### 3. Current Query

The dashboard fetches users with pending verifications using this query:

```sql
SELECT id, username, full_name, created_at, verificationStatus
FROM profiles
WHERE verificationStatus = 'pending'
ORDER BY created_at DESC
```

#### 4. Testing the Dashboard

1. Open `dashboard.html` in your browser
2. Check the browser console (F12) for any errors
3. The pending verifications table should populate automatically
4. You can:
   - **View** - See user details
   - **Approve** - Mark user as verified (updates `verificationStatus` to `'verified'` and `isVerified` to `true`)
   - **Reject** - Mark user as rejected (updates `verificationStatus` to `'rejected'`)

#### 5. Fallback Demo Mode

If Supabase is not configured, the dashboard will automatically use demo data. This is useful for:
- Testing the UI before setting up credentials
- Developing offline
- Demo purposes

### Notes

- The dashboard uses **Supabase's Anon Key** (public key), which is safe to include in client-side code
- Row Level Security (RLS) policies should be configured in Supabase if sensitive data is present
- The application currently fetches **user verifications only**. To include pet verifications, you would need to join with the `pets` table

### Future Enhancements

- Add pet verification support
- Add filters and search functionality
- Add bulk approval/rejection
- Add verification history and audit logs
- Add document viewing (ID front/back images)

### Troubleshooting

**Dashboard shows "Loading pending verifications..." but doesn't load:**
- Check your browser console for errors (F12)
- Verify your Supabase credentials in `config.js` are correct
- Ensure your Supabase project allows public access with the Anon Key

**No pending verifications appear:**
- Verify you have users in the `profiles` table with `verificationStatus = 'pending'`
- Check Supabase console to confirm data exists

**Approval/Rejection buttons don't work:**
- Ensure Row Level Security (RLS) policies allow updates from the Anon Key
- Check browser console for specific error messages
