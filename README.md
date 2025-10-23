# AI Learning Platform

A modern, full-stack learning management system (LMS) featuring AI-powered voice agents for interactive tutoring sessions. Built with Next.js, Supabase, and integrated with cutting-edge AI technologies.

## 🚀 Features

### Core Functionality
- **AI Voice Agents**: Interactive tutoring sessions with specialized AI tutors
- **User Authentication**: Secure authentication with Clerk
- **Subscription Management**: Built-in billing and subscription handling
- **Session Management**: Bookmark tutors and access session history
- **Search & Filtering**: Advanced search and subject filtering capabilities
- **Responsive Design**: Cross-device compatibility with modern UI/UX

### Technical Features
- **Real-time Communication**: Voice-based AI interactions
- **Database Integration**: Supabase for real-time data handling
- **Error Monitoring**: Sentry integration for production monitoring
- **Type Safety**: Full TypeScript implementation
- **Modern UI**: Built with Tailwind CSS and shadcn/ui components

## 🛠️ Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Modern component library
- **React Hook Form** - Form handling with validation

### Backend & Services
- **Supabase** - Backend-as-a-Service with PostgreSQL
- **Clerk** - Authentication and user management
- **Vapi** - AI voice agent platform
- **Sentry** - Error tracking and monitoring

### AI & Voice
- **Vapi AI** - Voice agent creation and management
- **OpenAI GPT-4** - AI model integration
- **Deepgram** - Speech-to-text transcription
- **11Labs** - Text-to-speech synthesis

## 📋 Prerequisites

Before running this project, ensure you have:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Git**

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd ai-learning-platform
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env.local` file in the root directory with the following variables:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Vapi AI
NEXT_PUBLIC_VAPI_WEB_TOKEN=your_vapi_web_token

# Sentry (Optional)
SENTRY_AUTH_TOKEN=your_sentry_auth_token
```

### 4. Service Setup

#### Clerk Setup
1. Create an account at [Clerk](https://clerk.com/)
2. Create a new application
3. Copy your publishable and secret keys

#### Supabase Setup
1. Create a project at [Supabase](https://supabase.com/)
2. Get your project URL and anon key from Settings > API

#### Vapi Setup
1. Sign up at [Vapi](https://vapi.ai/)
2. Generate a web token from your dashboard

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
├── app/                    # Next.js App Router pages
│   ├── api/               # API routes
│   ├── companions/        # Companion/tutor pages
│   ├── sign-in/           # Authentication pages
│   └── subscription/      # Subscription management
├── components/            # Reusable React components
│   ├── ui/               # shadcn/ui components
│   └── ...               # Custom components
├── lib/                  # Utility functions and configurations
│   ├── actions/         # Server actions
│   ├── supabase.ts      # Supabase client
│   └── utils.ts         # Utility functions
├── types/               # TypeScript type definitions
└── constants/           # Application constants
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🎯 Key Components

### AI Voice Agents
- Create custom AI tutors with specific subjects and teaching styles
- Real-time voice interactions with low latency
- Multilingual support and customizable voices

### User Management
- Secure authentication with multiple providers
- User profiles and session management
- Subscription-based access control

### Learning Management
- Subject-based tutor categorization
- Session history and bookmarking
- Search and filtering capabilities

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Other Platforms
The application can be deployed to any platform that supports Next.js:
- Netlify
- AWS Amplify
- Railway
- DigitalOcean App Platform

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Check the documentation for each service:
  - [Clerk Documentation](https://clerk.com/docs)
  - [Supabase Documentation](https://supabase.com/docs)
  - [Vapi Documentation](https://docs.vapi.ai/)

## 🔮 Roadmap

- [ ] Mobile app development
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Group learning sessions
- [ ] Integration with more AI models
- [ ] Advanced customization options

---

Built with ❤️ using Next.js, Supabase, and modern web technologies.