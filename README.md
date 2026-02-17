# 🚀 ClawDeploy - AI-Powered Deployment Platform

<div align="center">

![ClawDeploy](https://img.shields.io/badge/ClawDeploy-Production-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Node](https://img.shields.io/badge/Node-16+-339933?style=for-the-badge&logo=node.js)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)

**A complete SaaS platform for automated deployment of full-stack applications using AI assistance**

[Features](#-features) • [Quick Start](#-quick-start) • [Documentation](#-documentation) • [Architecture](#-architecture) • [Deployment](#-deployment)

</div>

---

## 📖 Overview

ClawDeploy is a powerful SaaS platform that enables developers to deploy their full-stack applications with a single click. Using AI-powered deployment automation (ClawdBot), it intelligently detects your application's technology stack, configures the environment, and deploys it to your server with automatic subdomain assignment, Nginx configuration, and SSL setup.

### 🎯 What Makes ClawDeploy Special?

- **🤖 AI-Powered**: ClawdBot AI automatically detects and configures your application
- **⚡ One-Click Deploy**: Deploy directly from GitHub repositories
- **🌐 Auto Subdomain**: Automatic subdomain generation and DNS configuration
- **📊 Real-time Monitoring**: Live deployment logs via WebSocket
- **💳 SaaS Ready**: Complete subscription and payment integration with Razorpay
- **🔐 Secure**: JWT authentication, SSH encryption, and secure environment management
- **📱 Modern UI**: Beautiful, responsive interface built with React and Tailwind CSS

## ✨ Features

### For Developers
- 🚀 **One-Click Deployments** - Deploy frontend and backend applications instantly
- 🔗 **GitHub Integration** - OAuth login and direct repository access
- 📝 **Live Logs** - Real-time deployment logs and monitoring
- ⚙️ **Environment Variables** - Secure configuration management
- 🔄 **Deployment Controls** - Start, stop, restart, and delete deployments
- 🎨 **Modern Dashboard** - Intuitive interface for managing all deployments

### For Business
- 💰 **Subscription Plans** - Free, Starter, Growth, Business, Enterprise
- 💳 **Payment Integration** - Razorpay payment gateway with automatic recurring billing
- 📈 **Usage Tracking** - Monitor deployments and resource usage
- ⚠️ **Smart Warnings** - Automatic alerts for subscription expiry and limits
- 🚫 **Plan Enforcement** - Free plan restrictions with upgrade prompts

### Technical Features
- 🤖 **AI Deployment** - ClawdBot AI for intelligent application setup
- 🔌 **Port Management** - Automatic port allocation and conflict resolution
- 🌐 **Nginx Auto-Config** - Automatic reverse proxy configuration
- 🔒 **SSH Management** - Secure remote server deployment
- 📊 **MongoDB Database** - Scalable NoSQL data storage
- 🔄 **WebSocket Support** - Real-time bidirectional communication
- 🛡️ **Security** - Rate limiting, JWT, bcrypt encryption

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User Browser                          │
│              (React + TypeScript + Tailwind)                 │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTPS
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Vite + React)                   │
│  • Authentication UI  • Dashboard  • Real-time Logs          │
│  • Payment Integration  • GitHub OAuth  • Deployment UI      │
└────────────────────────┬────────────────────────────────────┘
                         │ REST API + WebSocket
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Backend API (Node.js + Express)             │
│  • JWT Auth  • Razorpay  • GitHub API  • Socket.io          │
└────┬──────────────┬─────────────────┬──────────────────────┘
     │              │                  │
     ▼              ▼                  ▼
┌─────────┐  ┌──────────────┐  ┌────────────────────┐
│ MongoDB │  │ SSH Manager  │  │  Deployment Server │
│         │  │              │  │  • ClawdBot AI     │
│  Users  │  │  Connects    │  │  • PM2 Manager     │
│  Deploy │  │     to       │  │  • Nginx Proxy     │
│  Subscr │  │              │  │  • Git Clone       │
└─────────┘  └──────────────┘  └────────────────────┘
```

## 📦 Project Structure

```
Ai_Deployment_service/
├── backend/                    # Backend API (Node.js + Express)
│   ├── src/
│   │   ├── config/            # Database configuration
│   │   ├── middleware/        # Auth, validation, plan limits
│   │   ├── models/            # MongoDB models (User, Deployment, Subscription)
│   │   ├── routes/            # API routes (auth, deploy, payment, subscription)
│   │   ├── services/          # Business logic services
│   │   │   ├── ClawdBotService.js      # AI deployment integration
│   │   │   ├── DeploymentService.js    # Deployment orchestration
│   │   │   ├── GithubService.js        # GitHub API integration
│   │   │   ├── NginxManager.js         # Nginx configuration
│   │   │   ├── PortManager.js          # Port allocation
│   │   │   ├── RazorpayService.js      # Payment processing
│   │   │   ├── SSHManager.js           # SSH connection handling
│   │   │   └── SubscriptionMonitor.js  # Subscription tracking
│   │   ├── utils/             # Utility functions
│   │   └── app.js             # Express app entry point
│   ├── .env                   # Environment variables (not in git)
│   ├── .env.example           # Environment template
│   ├── package.json
│   └── README.md              # Backend documentation
│
├── deploy-ease/               # Frontend (React + TypeScript + Vite)
│   ├── src/
│   │   ├── components/        # React components
│   │   │   ├── ui/           # Shadcn UI components (30+)
│   │   │   ├── Features.tsx
│   │   │   ├── Hero.tsx
│   │   │   └── Pricing.tsx
│   │   ├── contexts/         # React contexts (Auth)
│   │   ├── hooks/            # Custom hooks
│   │   ├── lib/              # Utilities and API client
│   │   │   ├── api.ts        # API integration
│   │   │   └── utils.ts
│   │   ├── pages/            # Page components
│   │   │   ├── Dashboard.tsx        # Main dashboard
│   │   │   ├── Login.tsx
│   │   │   ├── Signup.tsx
│   │   │   ├── GithubCallback.tsx
│   │   │   └── PricingPage.tsx
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── .env                  # Environment variables (not in git)
│   ├── .env.example          # Environment template
│   ├── package.json
│   ├── tailwind.config.ts
│   ├── vite.config.ts
│   └── README.md             # Frontend documentation
│
└── README.md                 # This file (Project overview)
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** 16+ installed
- **MongoDB** 5.0+ (local or Atlas)
- **SSH Access** to deployment server
- **Git** installed
- **npm** or **bun** package manager

### 1️⃣ Clone Repository

```bash
git clone <repository-url>
cd Ai_Deployment_service
```

### 2️⃣ Setup Backend

```bash
cd backend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
nano .env  # Edit with your configuration

# Setup database
npm run setup-db

# Start development server
npm run dev
```

Backend will run on `http://localhost:4000`

**📖 [View Complete Backend Documentation](./backend/README.md)**

### 3️⃣ Setup Frontend

```bash
cd ../deploy-ease

# Install dependencies
npm install

# Configure environment
cp .env.example .env
nano .env  # Add your API URL

# Start development server
npm run dev
```

Frontend will run on `http://localhost:5173`

**📖 [View Complete Frontend Documentation](./deploy-ease/README.md)**

### 4️⃣ Access Application

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:4000/api
- **API Docs:** Check [backend/API_EXAMPLES.md](./backend/API_EXAMPLES.md)

## 🔧 Configuration

### Backend Environment Variables

Create `backend/.env` from the example:

```env
# Server
PORT=4000
NODE_ENV=development

# SSH Configuration (Deployment Server)
SSH_HOST=your.server.ip
SSH_USER=root
SSH_PASSWORD=your_password

# MongoDB
MONGODB_URI=mongodb://localhost:27017/clawdeploy

# JWT Secret
JWT_SECRET=your_super_secret_key

# Domain
BASE_DOMAIN=your-domain.com

# GitHub OAuth
GITHUB_CLIENT_ID=your_client_id
GITHUB_CLIENT_SECRET=your_client_secret
GITHUB_REDIRECT_URI=https://your-frontend.com/auth/github/callback

# Razorpay
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_secret
```

### Frontend Environment Variables

Create `deploy-ease/.env` from the example:

```env
# API URL
VITE_API_URL=http://localhost:4000/api

# Razorpay
VITE_RAZORPAY_KEY_ID=rzp_test_your_key
```

## 📚 Documentation

### Comprehensive Guides

- **[Backend Documentation](./backend/README.md)** - Complete API documentation, deployment guides, troubleshooting
- **[Frontend Documentation](./deploy-ease/README.md)** - UI components, routing, state management, deployment
- **[API Examples](./backend/API_EXAMPLES.md)** - Request/response examples for all endpoints
- **[MongoDB Schema](./backend/MONGODB_SCHEMA.md)** - Database structure and models
- **[Troubleshooting](./backend/TROUBLESHOOTING.md)** - Common issues and solutions
- **[Quick Start Guide](./backend/QUICKSTART.md)** - Get up and running quickly

### Key Technologies

**Backend:**
- Node.js + Express.js
- MongoDB + Mongoose
- JWT Authentication
- Socket.io (WebSocket)
- SSH Client (node-ssh)
- Razorpay SDK

**Frontend:**
- React 18 + TypeScript
- Vite (Build tool)
- Tailwind CSS + Shadcn UI
- React Router v6
- Socket.io Client
- Framer Motion

## 🌐 Deployment

### Production Deployment

#### Backend Deployment

```bash
# SSH to your server
ssh root@your-server-ip

# Clone and setup
git clone <repo-url> deploy-app
cd deploy-app/backend
npm install --production

# Configure environment
cp .env.example .env
nano .env  # Update with production values

# Start with PM2
npm install -g pm2
pm2 start src/app.js --name clawdeploy-api
pm2 save
pm2 startup
```

#### Frontend Deployment

```bash
# Build for production
cd deploy-ease
npm run build

# Deploy to Netlify/Vercel/Custom Server
# The 'dist' folder contains the production build
```

**Deployment Platforms:**
- **Netlify**: Connect GitHub repo, set build command: `npm run build`, publish dir: `dist`
- **Vercel**: `vercel --prod`
- **Custom Server**: Upload `dist/` to web server with Nginx configuration

### Environment Setup

Production checklist:
- ✅ Update API URLs to production domains
- ✅ Use production database (MongoDB Atlas recommended)
- ✅ Set strong JWT secrets
- ✅ Configure GitHub OAuth callback URLs
- ✅ Enable Razorpay live keys
- ✅ Setup SSL certificates (Let's Encrypt)
- ✅ Configure domain DNS records
- ✅ Enable firewall and security groups

## 🧪 Testing

### Backend Tests

```bash
cd backend
npm test
```

### Frontend Tests

```bash
cd deploy-ease
npm run test
```

## 🔐 Security

- **Authentication:** JWT with bcrypt password hashing
- **Authorization:** Role-based access control
- **Rate Limiting:** Prevents API abuse
- **CORS:** Configured for production domains
- **Environment Variables:** Sensitive data not in code
- **SSH:** Encrypted connections to deployment server
- **Input Validation:** Express-validator middleware
- **SQL Injection Prevention:** Mongoose ODM

## 📊 Subscription Plans

| Plan | Price | Frontend | Backend | Features |
|------|-------|----------|---------|----------|
| **Free** | ₹0/month | 0 | 0 | No deployments (paid plan required) |
| **Starter** | ₹499/month | 2 | 1 | Basic deployments, Email support |
| **Growth** | ₹999/month | 5 | 3 | Priority support, Custom domains |
| **Business** | ₹1,999/month | 10 | 7 | Team collaboration, API access |
| **Enterprise** | Custom | Unlimited | Unlimited | Dedicated support, SLA |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 🐛 Troubleshooting

### Common Issues

**SSH Connection Failed:**
- Verify SSH credentials in `.env`
- Check firewall rules
- Test SSH manually: `ssh user@host`

**Database Connection Error:**
- Ensure MongoDB is running: `systemctl status mongod`
- Verify connection string in `.env`
- Check network access (Atlas: whitelist IP)

**GitHub OAuth Redirect Mismatch:**
- Update `GITHUB_REDIRECT_URI` in backend `.env`
- Match exact URL in GitHub OAuth app settings
- Use production URL: `https://flowdeploy.cloud/auth/github/callback`

**API Connection Failed:**
- Check `VITE_API_URL` in frontend `.env`
- Verify backend is running
- Check CORS configuration

📖 **[View Full Troubleshooting Guide](./backend/TROUBLESHOOTING.md)**

## 📄 License

MIT License - see [LICENSE](LICENSE) for details

## 👨‍💻 Author

**monu564100**
- GitHub: [@monu564100](https://github.com/monu564100)

## 🌟 Acknowledgments

- **ClawdBot AI** - AI-powered deployment automation
- **Shadcn UI** - Beautiful component library
- **Tailwind CSS** - Utility-first CSS framework
- **MongoDB** - Flexible NoSQL database
- **Razorpay** - Payment gateway integration
- **GitHub** - Version control and OAuth

## 📞 Support

- 📧 Email: support@clawdeploy.com
- 🐛 Issues: [GitHub Issues](https://github.com/your-repo/issues)
- 📚 Documentation: See README files in backend/ and deploy-ease/
- 💬 Community: Join our Discord server

---

<div align="center">

**⭐ Star this repo if you find it helpful! ⭐**

Made with ❤️ by monu564100

</div>
