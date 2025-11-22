# Snoz.online 🎨👗🎵

[![GitHub stars](https://img.shields.io/github/stars/elijahsnoz/snoz.online?style=social&logo=ApacheSpark&label=Stars)](https://github.com/elijahsnoz/snoz.online)&nbsp;&nbsp;
[![GitHub forks](https://img.shields.io/github/forks/elijahsnoz/snoz.online?style=social&logo=KashFlow)](https://github.com/elijahsnoz/snoz.online)&nbsp;&nbsp;
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Your Creative Trends Hub** - Discover the intersection of Art, Fashion, and Music powered by AI

[Live Demo](https://snoz.online) | [Report Bug](https://github.com/elijahsnoz/snoz.online/issues) | [Request Feature](https://github.com/elijahsnoz/snoz.online/issues)

---

## 🌟 Overview

**Snoz.online** is a cutting-edge creative trends platform that aggregates and curates content from the worlds of art, fashion, and music. Built with modern web technologies and powered by AI, it delivers real-time live streams, trending content, and curated news feeds to keep you at the forefront of creative culture.

### ✨ Key Features

- 🎥 **Live Video Streams**: Watch real-time live streams from YouTube and Twitch
- 🔥 **Trending Content**: Auto-rotating slider featuring viral memes, trending photos, and famous moments
- 📺 **Featured Videos**: Curated video content from art exhibitions, fashion shows, and music festivals
- 🎨 **Category Focus**: Dedicated sections for Art, Fashion, and Music
- 🌓 **Dark Mode**: Beautiful high-contrast design with seamless theme switching
- 📱 **Fully Responsive**: Optimized for all devices from mobile to desktop
- ⚡ **Auto-Refresh**: Content automatically updates every 5 minutes to keep feeds fresh
- 🤖 **AI-Powered**: Smart content curation and trend detection

---

## 🏗️ Architecture & Tech Stack

### Core Technologies

\`\`\`
Next.js 15         → App Router, Server Components, React 19
Tailwind CSS       → Custom high-contrast design system
Velite.js          → MDX content processing
Supabase           → Database and real-time features
React Hooks        → useState, useEffect for state management
\`\`\`

### Project Structure

\`\`\`
snoz.online/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── page.js            # Homepage with welcome & categories
│   │   ├── layout.js          # Root layout with theme
│   │   ├── globals.css        # Global styles & filters
│   │   ├── (about)/           # About & Contact pages
│   │   ├── admin/             # Admin dashboard
│   │   ├── api/               # API routes
│   │   │   ├── news/          # News aggregation endpoints
│   │   │   └── trends/        # Trends data endpoints
│   │   ├── blogs/             # Blog posts
│   │   └── categories/        # Category pages (Art, Fashion, Music)
│   │
│   ├── components/
│   │   ├── Header/            # Navigation with social icons
│   │   │   ├── index.js       # Main header component
│   │   │   └── Logo.js        # Brand logo
│   │   ├── Footer/            # Footer with newsletter
│   │   ├── Home/              # Homepage components
│   │   │   ├── HomeCoverSection.js    # Hero section
│   │   │   ├── VideoFeed.js           # Live streams & videos
│   │   │   ├── TrendsFeed.js          # Trending news
│   │   │   ├── FeaturedPosts.js       # Featured content
│   │   │   └── RecentPosts.js         # Recent posts
│   │   ├── Blog/              # Blog-related components
│   │   ├── About/             # About page components
│   │   └── Contact/           # Contact form
│   │
│   ├── lib/
│   │   └── supabase.js        # Supabase client config
│   │
│   └── utils/
│       ├── index.js           # Utility functions
│       └── siteMetaData.js    # SEO & social links
│
├── content/                    # MDX blog content
│   └── blogs/                 # Blog posts
│
├── public/                     # Static assets
│   ├── blogs/                 # Blog images
│   └── svgs/                  # SVG icons
│
└── Configuration Files
    ├── velite.config.js       # Content processing
    ├── tailwind.config.js     # Design system
    ├── next.config.js         # Next.js config
    └── next-sitemap.config.js # SEO sitemap
\`\`\`

### Design System

**High-Contrast Color Palette:**
\`\`\`css
Colors:
  - Black:     #0a0a0a (dark backgrounds)
  - White:     #ffffff (light backgrounds)
  - Accent:    #7B00D3 (purple highlights)
  - Dark Gray: #1a1a1a (cards)
  - Light Gray:#f9fafb (subtle backgrounds)

Borders:      4px thick black/white for maximum visibility
Typography:   Inter (headings), Manrope (body)
Spacing:      Mobile-first responsive (px-5 → sxl:px-32)
\`\`\`

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Supabase account (free tier available)

### Installation

1. **Clone the repository**

\`\`\`bash
git clone https://github.com/elijahsnoz/snoz.online.git
cd snoz.online
\`\`\`

2. **Install dependencies**

\`\`\`bash
npm install
\`\`\`

3. **Set up Supabase**

- Create a new project at [supabase.com](https://supabase.com)
- Follow the instructions in [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) to create database tables
- Copy your project URL and anon key

4. **Configure environment variables**

Create a \`.env.local\` file in the root directory:

\`\`\`env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
\`\`\`

5. **Process content**

\`\`\`bash
npm run content
\`\`\`

6. **Run development server**

\`\`\`bash
npm run dev
\`\`\`

Visit [http://localhost:3000](http://localhost:3000) to see your site!

---

## 📝 Available Scripts

\`\`\`bash
npm run dev          # Start development server
npm run content      # Process MDX content with Velite
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
\`\`\`

---

## 🎨 Customization

### Adding Your Live Streams

Edit \`src/components/Home/VideoFeed.js\`:

\`\`\`javascript
const LIVE_FEEDS = [
  {
    id: 1,
    title: "🔴 LIVE: Your Stream Title",
    // For YouTube:
    embedUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID",
    // For Twitch:
    embedUrl: "https://player.twitch.tv/?channel=YOUR_CHANNEL&parent=YOUR_DOMAIN",
    platform: "YouTube" // or "Twitch"
  },
  // Add more streams...
];
\`\`\`

### Updating Social Media Links

Edit \`src/utils/siteMetaData.js\`:

\`\`\`javascript
const siteMetadata = {
  siteUrl: 'https://snoz.online',
  twitter: 'https://twitter.com/elijahsnoz',
  instagram: 'https://instagram.com/elijahsnoz',
  // ... other links
};
\`\`\`

### Modifying Colors

Edit \`tailwind.config.js\`:

\`\`\`javascript
colors: {
  dark: "#0a0a0a",
  light: "#ffffff",
  accent: "#7B00D3",
  // Add your custom colors
}
\`\`\`

---

## 📚 Content Management

### Adding Blog Posts

1. Create a new folder in \`content/blogs/your-post-slug/\`
2. Add an \`index.mdx\` file with frontmatter:

\`\`\`mdx
---
title: "Your Post Title"
description: "Your post description"
image: "../../public/blogs/your-image.jpg"
publishedAt: "2025-01-09"
updatedAt: "2025-01-09"
author: "Elijah Snoz"
isPublished: true
tags:
  - art
  - fashion
  - music
---

Your content here...
\`\`\`

3. Run \`npm run content\` to process the new post

---

## 🔧 Features in Detail

### Live Video Streams
- Real embedded YouTube and Twitch players
- Animated "LIVE" badges
- Viewer count display
- Auto-play with mute option

### Trending Slider
- Auto-rotates every 5 seconds
- Auto-refreshes content every 5 minutes
- Manual slide navigation
- Smooth fade transitions
- Engagement metrics display

### Dark Mode
- System preference detection
- Manual toggle in header
- Persistent across sessions
- Smooth transitions

### SEO Optimization
- Dynamic meta tags
- OpenGraph support
- Twitter Cards
- Automatic sitemap generation
- Structured data

---

## 📱 Responsive Design

Breakpoints:
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: 1024px - 1536px
- Extra Large: > 1536px (sxl)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (\`git checkout -b feature/AmazingFeature\`)
3. Commit your changes (\`git commit -m 'Add some AmazingFeature'\`)
4. Push to the branch (\`git push origin feature/AmazingFeature\`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Copyright © 2025 Elijah Snoz**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## 🙏 Acknowledgments

- **Fonts**: [Google Fonts](https://fonts.google.com/)
- **Icons**: [Iconify](https://iconify.design/)
- **Images**: [Unsplash](https://unsplash.com/)
- **Animations**: [LottieFiles](https://lottiefiles.com/)
- **Built with**: Next.js, Tailwind CSS, Supabase

---

## 📞 Contact

**Elijah Snoz**

- Website: [snoz.online](https://snoz.online)
- Twitter: [@elijahsnoz](https://twitter.com/elijahsnoz)
- Instagram: [@elijahsnoz](https://instagram.com/elijahsnoz)
- GitHub: [@elijahsnoz](https://github.com/elijahsnoz)

---

## ⭐ Show Your Support

If you find this project useful, please consider giving it a star on GitHub!

[![GitHub stars](https://img.shields.io/github/stars/elijahsnoz/snoz.online?style=social)](https://github.com/elijahsnoz/snoz.online)

---

**Made with 💜 by Elijah Snoz**
# ainews
# ainews
