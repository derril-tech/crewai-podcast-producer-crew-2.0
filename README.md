# 🎙️ Podcast Producer Crew
**Powered by CrewAI + OpenAI**

🌐 **[View Live Application](https://crewai-podcast-producer-crew.vercel.app)**

> **Transform a simple episode brief into a fully structured podcast script. Four AI agents collaborate to write, fact-check, add humor, and polish your content—all in one seamless workflow.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi_Agent-purple.svg)](https://www.crewai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

Podcast Producer Crew orchestrates a **sophisticated multi-agent AI workflow** to generate production-ready podcast scripts:

1. **Host Scriptwriter** — Crafts engaging, natural-sounding scripts with proper structure
2. **Fact-Checker** — Verifies claims and provides citations from reliable sources
3. **Humorist** — Injects appropriate humor, analogies, and engaging storytelling elements
4. **Editor** — Polishes the final script for clarity, flow, and production readiness

All agents collaborate in real-time, producing structured output with segments, timestamps, jokes, and fact-check notes—ready for immediate use.

---

## 🎯 Core Features

### 🤖 **AI-Powered Script Generation**
- **Multi-Agent Orchestration** — CrewAI coordinates four specialized agents working in harmony
- **Real-Time Agent Activity** — Visual feedback showing each agent's progress and contributions
- **Structured Output** — Complete scripts with segments, timestamps, jokes, and fact-checks
- **Optional External Fact-Checking** — Wikipedia/News API integration for claim verification
- **Smart Suggestions** — AI-powered recommendations for topics, tones, and segments

### 📊 **Rich Script Viewer**
- **Full Script** — Complete script with word count, duration, and formatting
- **Segment Breakdown** — Collapsible segments with precise timestamps
- **Jokes & Analogies** — Organized by type with contextual information
- **Fact-check Notes** — Verified, disputed, and needs-review claims with citations
- **Script Analytics** — Comprehensive metrics including reading time, segment distribution, and fact verification rates

### ✏️ **Interactive Editing**
- **Live Script Editor** — Full-featured editor with undo/redo and local persistence
- **AI-Powered Refinement** — Enhance scripts with tone adjustments, grammar fixes, and flow improvements
- **Voice Preview** — Text-to-speech preview to hear how the script sounds
- **Export Options** — Download scripts as PDF or Markdown with professional formatting

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions with no page reloads
- **Responsive Design** — Mobile-first approach with 44px+ touch targets and horizontal scrolling tabs
- **Dark/Light Mode** — Beautiful theme system with system preference support
- **Micro-Animations** — Framer Motion for delightful, polished interactions
- **Glassmorphic Effects** — Modern visual design with backdrop blur and transparency

### 📱 **Full Feature Set**

| Feature | Description |
|---------|-------------|
| 🎬 **Real-Time Agent Activity** | Visual display of agent progression with animations |
| 📄 **Script Export** | PDF and Markdown export with professional formatting |
| 🔗 **Script Sharing** | Generate shareable URLs for collaborative review |
| 📋 **Episode Templates** | Pre-configured templates for quick episode setup |
| 📊 **Script Analytics** | Comprehensive metrics and insights dashboard |
| ✏️ **Interactive Editor** | Full-featured editor with undo/redo and persistence |
| 📈 **Agent Timeline** | Visual timeline showing agent task progression |
| ⚡ **Quick Actions Toolbar** | Floating toolbar for copy, share, export, and edit |
| 💬 **AI Chat Assistant** | Contextual help and guidance throughout the process |
| 💡 **Smart Suggestions** | AI-powered recommendations for episode configuration |
| 🔧 **Script Refinement** | AI-powered script enhancement with multiple refinement types |
| 🔊 **Voice Preview** | Text-to-speech preview with adjustable speed and voice selection |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React framework with App Router and Server Components |
| **React 19.2** | Latest React with concurrent features and improved performance |
| **TypeScript** | Full type safety across the application |
| **Chakra UI** | Accessible component system with custom theme |
| **Framer Motion** | Smooth animations and transitions |
| **jsPDF & html2canvas** | Client-side PDF generation |
| **Web Speech API** | Browser-native text-to-speech |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API with async support |
| **CrewAI** | Multi-agent AI orchestration framework |
| **OpenAI GPT-4.1-mini** | Advanced language model for agents and features |
| **Pydantic v2** | Robust data validation and serialization |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL database with RPC functions for secure access |
| **Upstash Redis** | Job queue, caching, and rate limiting |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **OpenAI** | GPT-4.1-mini for chat, suggestions, and refinement |
| **Wikipedia** | Fact-checking integration (optional) |
| **News API** | News verification (optional) |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting with edge functions |
| **Railway** | Backend API with automatic scaling |

---

## 📖 User Guide

### Getting Started

1. **Describe Your Episode** — Enter the topic and brief description
2. **Configure Settings** — Choose length, tone, and segments
3. **Generate Script** — Watch the AI crew collaborate in real-time
4. **Review & Refine** — Explore all tabs, use AI refinement, and edit as needed
5. **Export & Share** — Download as PDF/Markdown or share with collaborators

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Full Script** | Complete script with word count and estimated duration |
| **Segment Breakdown** | Organized segments with timestamps for easy editing |
| **Jokes & Analogies** | Humor elements organized by type with context |
| **Fact-check Notes** | Verified, disputed, and needs-review claims with citations |
| **Analytics** | Comprehensive metrics including reading time and segment distribution |
| **Refinement** | AI-powered enhancements with detailed change summaries |

### Pro Tips

- **Use Templates** — Start with pre-configured episode templates for faster setup
- **Get Suggestions** — Let AI recommend topics, tones, and segments based on your input
- **Refine Strategically** — Use different refinement types (tone, grammar, flow) for targeted improvements
- **Preview with Voice** — Hear how your script sounds before recording
- **Export Regularly** — Save your work as PDF or Markdown for backup
- **Share for Feedback** — Generate shareable links for collaborative review

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes with glassmorphic effects
- 🖥️ **System** — Automatically follows OS preference

### Episode Configuration
- **Length** — 15, 30, 45, or 60 minutes
- **Tone** — Conversational, professional, storytelling, high-energy, or humorous
- **Segments** — Intro, interview, outro, ad spot, Q&A, bonus segment

### Refinement Types
- **General** — Overall quality improvement
- **Tone** — Adjust tone for target audience
- **Grammar** — Fix errors and improve clarity
- **Flow** — Enhance pacing and transitions

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Script Generation Time | ~30-60 seconds |
| Frontend Bundle | Optimized with Next.js 16 |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Fully responsive |
| API Response Time | < 1 second (cached) |

---

## 🛡️ Security

- ✅ **Secure Database Access** — RPC functions prevent schema exposure
- ✅ **API Rate Limiting** — Redis-based rate limiting (60s TTL)
- ✅ **CORS Protection** — Configured for specific origins
- ✅ **Environment Variables** — All secrets stored securely
- ✅ **Input Validation** — Pydantic models for all API inputs
- ✅ **Error Handling** — Graceful fallbacks without exposing internals

---


## 🏗️ Architecture Highlights

### Multi-Agent Orchestration
- **CrewAI Framework** — Sophisticated agent coordination with task dependencies
- **Agent Specialization** — Each agent has a distinct role and expertise
- **Real-Time Visualization** — Live feedback showing agent activity and progress

### State Management
- **React 19.2 Patterns** — Modern hooks and state-driven UI
- **No Page Reloads** — Smooth transitions between views
- **Optimistic Updates** — Immediate UI feedback with background persistence

### Data Persistence
- **Supabase Integration** — Secure RPC functions for database access
- **Redis Caching** — Fast job state retrieval with TTL management
- **Local Storage** — Client-side script editing persistence

### Error Resilience
- **Graceful Degradation** — Fallback mechanisms at every layer
- **User-Friendly Messages** — Clear, actionable error communication
- **Comprehensive Logging** — Detailed error tracking for debugging

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates advanced capabilities in:
- 🤖 **AI/ML Integration** — CrewAI multi-agent workflows, OpenAI GPT-4.1-mini integration
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await patterns, Pydantic v2 validation
- 🎨 **UI/UX Design** — Responsive design, accessibility, micro-animations, glassmorphism
- ☁️ **Cloud Architecture** — Supabase, Upstash Redis, Railway, Vercel deployment
- 🔧 **DevOps** — CI/CD, environment management, health monitoring, error handling
- 📱 **Mobile Optimization** — Touch-friendly interfaces, horizontal scrolling, keyboard handling
- 🔐 **Security** — RPC functions, rate limiting, CORS, input validation

---

## 🙏 Acknowledgments

- **[CrewAI](https://www.crewai.com/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API for intelligent features
- **[Supabase](https://supabase.com/)** — Database and authentication
- **[Upstash](https://upstash.com/)** — Redis caching and rate limiting
- **[Railway](https://railway.app/)** — Backend deployment platform
- **[Vercel](https://vercel.com/)** — Frontend hosting and edge functions
- **[Chakra UI](https://chakra-ui.com/)** — Accessible component system
- **[Framer Motion](https://www.framer.com/motion/)** — Animation library

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://crewai-podcast-producer-crew.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
