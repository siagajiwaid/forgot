# Forgot Password App with Vite, Bun, and Supabase

A complete password reset flow implementation using React, Vite, Bun, and Supabase.

## Features

- **Forgot Password Flow**: Request password reset via email
- **Reset Password Flow**: Set new password using secure token
- **Supabase Integration**: Uses Supabase Auth for secure password management
- **Data Logging**: Optionally logs password reset requests and completions
- **Modern UI**: Clean, responsive design with dark/light mode support

## Prerequisites

- [Bun](https://bun.sh/) installed
- [Supabase](https://supabase.com/) project created

## Setup Instructions

### 1. Install Dependencies

```bash
bun install
```

### 2. Configure Supabase

1. Create a new project in [Supabase Dashboard](https://app.supabase.com/)
2. Copy your project URL and anon key
3. Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

4. Update the `.env` file with your Supabase credentials:

```env
VITE_SUPABASE_URL=your_supabase_url_here
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

### 3. Configure Supabase Email Templates

In your Supabase Dashboard:

1. Go to **Authentication** → **Email Templates**
2. Select **Reset Password** template
3. Ensure the reset link points to: `{{ .SiteURL }}/reset-password`

### 4. Create Optional Database Tables

If you want to log password reset requests and completions, create these tables in Supabase:

```sql
-- Table for logging password reset requests
CREATE TABLE password_reset_requests (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email TEXT NOT NULL,
  requested_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Table for logging successful password resets
CREATE TABLE password_reset_logs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id),
  email TEXT NOT NULL,
  reset_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security (RLS)
ALTER TABLE password_reset_requests ENABLE ROW LEVEL SECURITY;
ALTER TABLE password_reset_logs ENABLE ROW LEVEL SECURITY;

-- Create policies (adjust as needed for your security requirements)
CREATE POLICY "Allow anonymous inserts" ON password_reset_requests
  FOR INSERT TO anon WITH CHECK (true);

CREATE POLICY "Allow authenticated inserts" ON password_reset_logs
  FOR INSERT TO authenticated WITH CHECK (auth.uid() = user_id);
```

## Running the Application

### Development Mode

```bash
bun run dev
```

The app will be available at `http://localhost:3000`

### Build for Production

```bash
bun run build
```

### Preview Production Build

```bash
bun run preview
```

## How It Works

### Forgot Password Flow

1. User enters their email on the forgot password page
2. App calls `supabase.auth.resetPasswordForEmail()`
3. Supabase sends a password reset email with a secure token
4. Request is optionally logged in `password_reset_requests` table

### Reset Password Flow

1. User clicks the reset link in their email
2. Supabase validates the token and creates a session
3. User is redirected to `/reset-password` page
4. User enters and confirms their new password
5. App calls `supabase.auth.updateUser()` to update the password
6. Reset is optionally logged in `password_reset_logs` table
7. User is signed out and redirected to login

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── ForgotPassword.jsx    # Forgot password form
│   │   └── ResetPassword.jsx     # Reset password form
│   ├── lib/
│   │   └── supabase.js           # Supabase client configuration
│   ├── App.jsx                   # Main app with routing
│   ├── App.css                   # Global styles
│   └── main.jsx                  # Entry point
├── index.html
├── vite.config.js
├── package.json
└── .env.example
```

## Customization

- **Styling**: Modify `src/App.css` to customize the appearance
- **Email Templates**: Configure in Supabase Dashboard → Authentication → Email Templates
- **Redirect URLs**: Update redirect URLs in `ForgotPassword.jsx` and Supabase settings
- **Validation**: Add additional password validation rules in `ResetPassword.jsx`

## Security Notes

- Never commit your `.env` file to version control
- Use strong password requirements in production
- Configure proper RLS policies for database tables
- Set up proper CORS and redirect URL allowlists in Supabase

## License

MIT
