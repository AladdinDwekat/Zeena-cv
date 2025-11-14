# Smart Task Manager with Cloud Database

A modern, full-stack task management application built with React and Supabase cloud database. Manage your tasks efficiently with an intuitive interface, smart filtering, and real-time cloud synchronization.

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38B2AC?logo=tailwind-css)
![Supabase](https://img.shields.io/badge/Supabase-Cloud-3ECF8E?logo=supabase)

## Features

- **User Authentication**: Secure sign-up and login with Supabase Auth
- **Task CRUD Operations**: Create, read, update, and delete tasks
- **Smart Filtering**: Filter by all, pending, completed, or high priority
- **Categories**: Organize tasks by Personal, Work, Shopping, Health, or Other
- **Priority Levels**: Low, Medium, or High priority tasks
- **Due Dates**: Set optional deadlines with overdue warnings
- **Dashboard**: Real-time statistics and completion tracking
- **Responsive Design**: Works seamlessly on mobile, tablet, and desktop
- **Cloud Database**: All data stored securely in Supabase PostgreSQL
- **Real-time Updates**: Changes sync instantly across devices

## Tech Stack

### Frontend
- **React 18**: Modern UI library with hooks
- **Vite**: Next-generation frontend tooling
- **Tailwind CSS**: Utility-first CSS framework
- **Supabase Client**: JavaScript client for Supabase

### Backend (Serverless)
- **Supabase**: Open-source Firebase alternative
  - PostgreSQL database
  - Authentication
  - Row Level Security
  - Auto-generated REST API

## Prerequisites

Before you begin, ensure you have:
- Node.js 16+ installed
- npm or yarn package manager
- A Supabase account (free tier available)

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/task-manager.git
cd task-manager
```

### 2. Install Dependencies

```bash
cd client
npm install
```

### 3. Set Up Supabase Database

Follow the detailed instructions in [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) to:
1. Create a Supabase account and project
2. Set up the database schema
3. Get your API keys

### 4. Configure Environment Variables

1. In the `client` folder, create a `.env` file:

```bash
cp .env.example .env
```

2. Edit `.env` and add your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### 5. Start the Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

## Project Structure

```
task-manager/
├── client/                  # Frontend React application
│   ├── src/
│   │   ├── components/     # React components
│   │   │   ├── Auth.jsx            # Authentication component
│   │   │   ├── TaskForm.jsx        # Task creation form
│   │   │   ├── TaskList.jsx        # Task list display
│   │   │   └── Dashboard.jsx       # Statistics dashboard
│   │   ├── App.jsx         # Main app component
│   │   ├── main.jsx        # App entry point
│   │   ├── supabaseClient.js # Supabase configuration
│   │   └── index.css       # Global styles with Tailwind
│   ├── public/
│   ├── .env.example        # Environment variables template
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── SUPABASE_SETUP.md       # Database setup guide
├── FEATURES.md             # Detailed features list
└── README.md               # This file
```

## Usage

### Sign Up / Sign In
1. Open the app in your browser
2. Enter your email and password
3. Click "Sign Up" to create a new account
4. Or click "Sign In" if you already have an account

### Managing Tasks

**Create a Task:**
1. Fill in the task title (required)
2. Optionally add description, priority, category, and due date
3. Click "Add Task"

**Complete a Task:**
- Click the checkbox next to any task to mark it as complete

**Delete a Task:**
- Click the trash icon on the right side of any task

**Filter Tasks:**
- Use the filter buttons to view All, Pending, Completed, or High Priority tasks

## Database Schema

The app uses a single `tasks` table with the following columns:

| Column      | Type      | Description                    |
|-------------|-----------|--------------------------------|
| id          | UUID      | Primary key                    |
| user_id     | UUID      | Owner of the task             |
| title       | TEXT      | Task title                     |
| description | TEXT      | Task details                   |
| priority    | TEXT      | low, medium, or high          |
| category    | TEXT      | Task category                  |
| due_date    | DATE      | Optional deadline              |
| completed   | BOOLEAN   | Completion status              |
| created_at  | TIMESTAMP | Creation time                  |
| updated_at  | TIMESTAMP | Last update time               |

## Security

- **Row Level Security (RLS)**: Users can only access their own tasks
- **Authentication**: Secure email/password authentication via Supabase
- **Data Isolation**: Each user's data is completely separated
- **HTTPS**: All data transmitted over secure connections

## Building for Production

```bash
cd client
npm run build
```

The optimized production build will be in the `client/dist` folder.

## Deployment Options

You can deploy this app to various platforms:

### Vercel (Recommended)
1. Push your code to GitHub
2. Import the project in Vercel
3. Set the root directory to `client`
4. Add environment variables in Vercel dashboard
5. Deploy!

### Netlify
1. Connect your GitHub repository
2. Set build command: `npm run build`
3. Set publish directory: `client/dist`
4. Add environment variables
5. Deploy!

### Other Platforms
- GitHub Pages
- Cloudflare Pages
- AWS Amplify
- Railway
- Render

**Remember**: Always add your Supabase environment variables in your deployment platform's settings!

## Environment Variables

Required environment variables:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Troubleshooting

### Tasks not loading
- Check browser console for errors
- Verify Supabase credentials in `.env`
- Ensure database tables are created correctly
- Check that RLS policies are set up

### Can't sign in
- Verify email authentication is enabled in Supabase
- Check for typos in email/password
- Look for error messages in the UI

### Build errors
- Delete `node_modules` and `package-lock.json`
- Run `npm install` again
- Make sure you're using Node.js 16+

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Future Enhancements

See [FEATURES.md](./FEATURES.md) for a list of potential future features including:
- Task editing
- Subtasks
- Tags and advanced filtering
- Dark mode
- Real-time collaboration
- Mobile app version

## License

This project is open source and available under the MIT License.

## Support

If you encounter any issues or have questions:
1. Check the [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) guide
2. Review [FEATURES.md](./FEATURES.md) for feature details
3. Open an issue on GitHub
4. Check Supabase documentation at [supabase.com/docs](https://supabase.com/docs)

## Acknowledgments

- Built with [React](https://react.dev)
- Powered by [Supabase](https://supabase.com)
- Styled with [Tailwind CSS](https://tailwindcss.com)
- Bundled with [Vite](https://vitejs.dev)

---

Made with ❤️ using modern web technologies
