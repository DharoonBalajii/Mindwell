# MindWell 🧠💙

MindWell is an AI-powered student therapy platform built to support student mental wellbeing. It features an interactive AI therapist (Dr. Sarah) for students and an analytics dashboard for teachers to monitor student wellbeing.

## 🚀 Features

- **Student Chat**: A safe, confidential space for students to talk with an AI therapist powered by Gemini.
- **Teacher Dashboard**: An analytics overview of student wellbeing, categorizing concerns and highlighting severity.
- **Real-time Analytics**: Supabase edge functions analyze conversations to detect risk factors.
- **Secure Authentication**: Built with Supabase Auth for student and teacher roles.

## 🛠️ Tech Stack

- **Frontend**: React, Vite, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui
- **Backend & Auth**: Supabase (Database, Auth, Edge Functions)
- **AI Integration**: Google Gemini API

## 📋 Prerequisites

- Node.js 18+
- npm or yarn
- A Supabase Project
- A Google Gemini API Key

## ⚙️ Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/mindwell.git
   cd mindwell
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Variables:**
   Copy `.env.example` to `.env.local` and fill in your Supabase credentials for the frontend:
   ```bash
   cp .env.example .env.local
   ```
   *Note: Set your Gemini API key in your Supabase project's edge function secrets (see below).*

4. **Database Setup:**
   Run the SQL scripts located in your Supabase project to create the necessary tables (`profiles`, `conversations`, `messages`, and `reports`).

5. **Start the development server:**
   ```bash
   npm run dev
   ```

## 🔒 Environment Variables & Secrets

For the frontend, configure the following in your `.env.local`:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

For Supabase Edge Functions, set these secrets using the Supabase CLI:
```bash
supabase secrets set GEMINI_API_KEY=your_key
supabase secrets set GEMINI_MODEL=gemini-pro
supabase secrets set SUPABASE_URL=your_url
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your_service_key
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
