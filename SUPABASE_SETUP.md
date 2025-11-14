# Supabase Database Setup Guide

This guide will help you set up your Supabase cloud database for the Smart Task Manager app.

## Step 1: Create a Supabase Account

1. Go to [https://supabase.com](https://supabase.com)
2. Click "Start your project"
3. Sign up with GitHub, Google, or email

## Step 2: Create a New Project

1. Click "New Project"
2. Choose your organization
3. Enter project details:
   - **Name**: task-manager (or any name you prefer)
   - **Database Password**: Create a strong password (save this!)
   - **Region**: Choose the closest region to you
4. Click "Create new project"
5. Wait for the project to be set up (this takes about 2 minutes)

## Step 3: Create the Tasks Table

1. In your Supabase dashboard, click on "SQL Editor" in the left sidebar
2. Click "New Query"
3. Copy and paste the following SQL code:

```sql
-- Create tasks table
CREATE TABLE tasks (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  priority TEXT CHECK (priority IN ('low', 'medium', 'high')) DEFAULT 'medium',
  category TEXT CHECK (category IN ('personal', 'work', 'shopping', 'health', 'other')) DEFAULT 'personal',
  due_date DATE,
  completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW()) NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc', NOW()) NOT NULL
);

-- Enable Row Level Security (RLS)
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;

-- Create policy: Users can only see their own tasks
CREATE POLICY "Users can view their own tasks"
  ON tasks FOR SELECT
  USING (auth.uid() = user_id);

-- Create policy: Users can only insert their own tasks
CREATE POLICY "Users can insert their own tasks"
  ON tasks FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Create policy: Users can only update their own tasks
CREATE POLICY "Users can update their own tasks"
  ON tasks FOR UPDATE
  USING (auth.uid() = user_id);

-- Create policy: Users can only delete their own tasks
CREATE POLICY "Users can delete their own tasks"
  ON tasks FOR DELETE
  USING (auth.uid() = user_id);

-- Create index for faster queries
CREATE INDEX tasks_user_id_idx ON tasks(user_id);
CREATE INDEX tasks_created_at_idx ON tasks(created_at DESC);

-- Create function to automatically update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = TIMEZONE('utc', NOW());
  RETURN NEW;
END;
$$ language 'plpgsql';

-- Create trigger to call the function
CREATE TRIGGER update_tasks_updated_at
  BEFORE UPDATE ON tasks
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

4. Click "Run" to execute the SQL
5. You should see "Success. No rows returned" - this is expected!

## Step 4: Get Your API Keys

1. In your Supabase dashboard, click on "Settings" (gear icon) in the left sidebar
2. Click on "API" in the settings menu
3. You'll see two important values:
   - **Project URL**: Looks like `https://xxxxxxxxxxxxx.supabase.co`
   - **anon public key**: A long string starting with `eyJ...`

## Step 5: Configure Your App

1. In the `client` folder of your project, create a file named `.env`
2. Add the following content (replace with your actual values):

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

**Important**: Replace `your-project-id.supabase.co` and `your-anon-key-here` with the values from Step 4!

## Step 6: Enable Email Authentication

1. In Supabase dashboard, go to "Authentication" in the left sidebar
2. Click on "Providers"
3. Make sure "Email" is enabled (it should be by default)
4. For development, you can disable "Confirm email" under "Email" settings
   - Go to Authentication > Settings
   - Scroll to "Email Auth"
   - Toggle off "Enable email confirmations" (for testing only)

## Database Schema Overview

The `tasks` table has the following structure:

| Column       | Type      | Description                                    |
|--------------|-----------|------------------------------------------------|
| id           | UUID      | Primary key, auto-generated                   |
| user_id      | UUID      | Foreign key to auth.users (who owns the task) |
| title        | TEXT      | Task title (required)                         |
| description  | TEXT      | Task description (optional)                   |
| priority     | TEXT      | low, medium, or high (default: medium)        |
| category     | TEXT      | personal, work, shopping, health, or other    |
| due_date     | DATE      | Optional due date                             |
| completed    | BOOLEAN   | Whether task is completed (default: false)    |
| created_at   | TIMESTAMP | When task was created                         |
| updated_at   | TIMESTAMP | When task was last updated                    |

## Security Features

- **Row Level Security (RLS)**: Enabled to ensure users can only access their own tasks
- **Policies**: Automatically filter tasks so users only see/modify their own data
- **Automatic timestamps**: `updated_at` is automatically updated on each modification

## Testing Your Setup

1. Start your app: `cd client && npm run dev`
2. Open http://localhost:5173 in your browser
3. Sign up with a new email and password
4. Try creating some tasks!

## Troubleshooting

### "Invalid API key" error
- Make sure you copied the **anon public** key, not the service role key
- Verify there are no extra spaces in your `.env` file

### "Relation 'tasks' does not exist" error
- Make sure you ran the SQL script in Step 3
- Check the SQL Editor for any error messages

### Authentication not working
- Make sure email authentication is enabled in Supabase
- For testing, disable email confirmations as mentioned in Step 6

### Can't see tasks after creating them
- Check the browser console for errors
- Make sure Row Level Security policies are properly set up
- Verify you're signed in with the same account that created the tasks

## Next Steps

Once your database is set up and working:
- Customize the categories and priorities to match your needs
- Add more fields to the tasks table if needed
- Explore Supabase features like real-time subscriptions
- Set up a custom domain for your deployed app

Need help? Check the [Supabase Documentation](https://supabase.com/docs) or their Discord community!
