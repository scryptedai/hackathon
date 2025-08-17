# ETH Global Hackathon - Coinbase CDP Integration

A React TypeScript frontend application built for ETH Global hackathon, demonstrating Coinbase CDP (Coinbase Developer Platform) integration concepts for dynamic OAuth authentication and onramp functionality.

## 🏆 Hackathon Submission

This project showcases modern web3 integration patterns using Coinbase's developer tools, built during the ETH Global hackathon with a focus on user experience and developer-friendly implementation.

## ✨ Features

- **🔐 Dynamic OAuth Integration** - Seamless Coinbase wallet connection and authentication
- **💳 CDP Onramp Functionality** - Cryptocurrency payment processing with Coinbase Developer Platform
- **⚡ Modern React Frontend** - TypeScript, Vite, Tailwind CSS, shadcn/ui components
- **🎨 Responsive Design** - Mobile-first design with modern UI patterns
- **🔒 TypeScript Safety** - Full type safety throughout the application
- **⚡ Fast Development** - Hot module replacement with Vite

## 🚀 Quick Start

### Prerequisites
- Node.js 22.12+ (use `nvm use 22.12` if you have nvm)
- npm 10+

### Installation & Setup

```bash
# Clone the repository
git clone https://github.com/scryptedai/hackathon-eth-global.git
cd hackathon-eth-global

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:5173`

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run start    # Serve production build
```

## 🏗️ Tech Stack

- **Frontend Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Routing**: Wouter (lightweight React router)
- **Icons**: Lucide React
- **Integration**: Coinbase CDP concepts

## 📱 Key Pages & Features

### Alpha Demo (`/alpha`)
- Clean interface showcasing Coinbase CDP integration concepts
- Credit counter and payment UI demonstrations
- Modern card-based layout highlighting key features

### Dashboard (`/dashboard`)
- Wallet connection status
- Transaction overview
- Integration settings panel
- Activity feed

### Credits System (`/alpha/credits`)
- Interactive pricing tiers
- Coinbase payment modal integration
- Real-time credit balance updates

## 🔧 Project Structure

```
├── client/src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/             # shadcn/ui components
│   │   ├── alpha-header.tsx
│   │   ├── coinbase-payment-modal.tsx
│   │   └── credit-counter.tsx
│   ├── pages/              # Application pages
│   │   ├── alpha-home.tsx
│   │   ├── alpha-credits.tsx
│   │   ├── dashboard.tsx
│   │   └── landing.tsx
│   ├── lib/                # Utility functions
│   └── assets/             # Static assets
├── shared/                 # Shared TypeScript definitions
└── public/                 # Public assets
```

## 💡 Hackathon Highlights

### What We Built
- **Frontend-focused demonstration** of Coinbase CDP integration patterns
- **Modern UI/UX** showcasing crypto payment flows
- **TypeScript-first approach** ensuring type safety and developer experience
- **Responsive design** working across all device sizes

### Key Innovations
- Clean separation of concerns with reusable component architecture
- Intuitive credit system with visual feedback
- Modern payment modal designs
- Comprehensive TypeScript integration

### Technical Achievements
- Zero build errors with full TypeScript coverage
- Optimized bundle with Vite for fast loading
- Accessible UI components following modern standards
- Mobile-responsive design patterns

## 🌐 Deployment

The application is configured for easy deployment to platforms like Vercel, Netlify, or any static hosting service:

```bash
npm run build
# Deploy the 'dist' folder to your hosting platform
```

## 🤝 Contributing

This is a hackathon submission, but we welcome feedback and suggestions! Feel free to:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🏅 Hackathon Team

Built with ❤️ during ETH Global hackathon, focusing on creating intuitive web3 user experiences with Coinbase's developer platform.

---

**Live Demo**: Visit the application to see Coinbase CDP integration concepts in action!