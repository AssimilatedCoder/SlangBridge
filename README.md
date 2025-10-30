# 🚀 SlangBridge - Gen-Z to Parent Translator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3.0-blue.svg)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

> **Bridge the generational language gap instantly**

SlangBridge is a sophisticated, real-time translator that converts between Gen-Z slang and standard language in both English and Dutch. Built with React, TypeScript, and powered by an advanced fuzzy-matching translation engine.

![SlangBridge Demo](https://via.placeholder.com/800x400/6366f1/ffffff?text=SlangBridge+Demo)

## ✨ Features

- 🔄 **Bi-directional Translation** - Convert slang to formal and vice versa
- 🌍 **Multi-language Support** - English and Dutch translations
- 🎯 **Confidence Scoring** - AI-powered accuracy indicators
- 📚 **100+ Slang Terms** - Comprehensive dictionary per language
- ⚡ **Real-time Translation** - Instant results as you type
- 💾 **Translation History** - Keep track of your translations
- ⌨️ **Keyboard Shortcuts** - Power-user friendly
- 📱 **Mobile Responsive** - Works on all devices
- 🔒 **Privacy First** - No data sent to external servers
- 🐳 **Docker Ready** - One-click deployment

## 🚀 Quick Start

### Option 1: One-Click Installation (Recommended)

**macOS/Linux:**
```bash
curl -sSL https://raw.githubusercontent.com/yourusername/slangbridge/main/scripts/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/yourusername/slangbridge/main/scripts/install.ps1 | iex
```

### Option 2: Manual Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/slangbridge.git
   cd slangbridge
   ```

2. **Run the installer:**
   ```bash
   # macOS/Linux
   ./scripts/install.sh
   
   # Windows
   scripts\install.bat
   ```

3. **Start the application:**
   ```bash
   # macOS/Linux
   ./scripts/start.sh
   
   # Windows
   scripts\start.bat
   ```

4. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🛠️ Development Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Docker (optional)

### Local Development
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Docker Development
```bash
# Build and run with Docker
docker-compose -f docker/docker-compose.yml up --build

# Or use the provided scripts
./scripts/start.sh
```

## 📖 Usage Examples

### English Examples

**Gen-Z to Standard:**
- Input: `"That's bussin no cap fr fr"`
- Output: `"That's really good, honestly, for real"`

**Standard to Gen-Z:**
- Input: `"That's really amazing"`
- Output: `"That's fire no cap"`

### Dutch Examples

**Straattaal to Standard:**
- Input: `"Dat is hayek lit bruh"`
- Output: `"Dat is heel geweldig, gast"`

**Standard to Straattaal:**
- Input: `"Dat is echt geweldig"`
- Output: `"Dat is lit periodt"`

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + K` | Toggle translation direction |
| `Ctrl + L` | Switch language (EN ↔ NL) |
| `Ctrl + Shift + C` | Clear input |
| `Ctrl + Enter` | Force translation |
| `Ctrl + H` | Show/hide history |

## 🏗️ Architecture

### Translation Engine
- **Fuzzy Matching** - Handles typos and variations
- **Context Analysis** - Understands sentiment and domain
- **Confidence Scoring** - Provides accuracy metrics
- **Grammar Correction** - Ensures natural output
- **Emoji Processing** - Converts emojis to text and vice versa

### Tech Stack
- **Frontend:** React 18, TypeScript, Tailwind CSS
- **Animation:** Framer Motion
- **Build Tool:** Vite
- **Containerization:** Docker + Nginx
- **State Management:** Zustand + Local Storage
- **Testing:** Vitest (coming soon)

### Project Structure
```
slangbridge/
├── src/
│   ├── components/     # React components
│   ├── hooks/         # Custom React hooks
│   ├── utils/         # Translation engine & utilities
│   ├── data/          # Slang dictionaries
│   ├── styles/        # CSS and themes
│   └── types/         # TypeScript definitions
├── docker/            # Docker configuration
├── scripts/           # Installation & deployment scripts
└── public/            # Static assets
```

## 🎨 Customization

### Adding New Slang Terms

Edit the dictionary files:
- `src/data/en-genz-slang.json` - English slang
- `src/data/nl-genz-slang.json` - Dutch slang

Example entry:
```json
{
  "new_slang_term": {
    "formal": ["standard translation", "alternative translation"],
    "variations": ["alt_spelling", "alt_form"],
    "intensity": 2,
    "context": ["category", "usage_context"],
    "examples": ["Example usage of the term"]
  }
}
```

### Theming

Modify `src/styles/themes.css` to customize:
- Color schemes
- Typography
- Spacing
- Animations

## 🚢 Deployment

### Docker Deployment
```bash
# Production build
docker-compose -f docker/docker-compose.yml up -d

# With custom domain
docker-compose -f docker/docker-compose.prod.yml up -d
```

### Static Hosting
```bash
# Build static files
npm run build

# Deploy dist/ folder to your hosting provider
# (Netlify, Vercel, GitHub Pages, etc.)
```

### Environment Variables
Create `.env` file:
```env
VITE_APP_TITLE=SlangBridge
VITE_APP_VERSION=1.0.0
VITE_API_URL=http://localhost:3000
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Add tests if applicable
5. Commit: `git commit -m 'Add amazing feature'`
6. Push: `git push origin feature/amazing-feature`
7. Open a Pull Request

### Reporting Issues
- Use the [GitHub Issues](https://github.com/yourusername/slangbridge/issues) page
- Include steps to reproduce
- Provide browser/OS information
- Add screenshots if helpful

## 📊 Slang Dictionary Stats

| Language | Terms | Variations | Coverage |
|----------|-------|------------|----------|
| English  | 50+   | 200+       | Gen-Z Core |
| Dutch    | 50+   | 150+       | Straattaal |

## 🔒 Privacy & Security

- **No External APIs** - All processing happens locally
- **No Data Collection** - Your translations stay on your device
- **Open Source** - Full transparency
- **Offline Capable** - Works without internet after initial load

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Gen-Z community for slang insights
- Dutch language contributors
- Open source libraries used
- Beta testers and feedback providers

## 📞 Support

- 📧 Email: support@slangbridge.com
- 💬 Discord: [SlangBridge Community](https://discord.gg/slangbridge)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/slangbridge/issues)
- 📖 Docs: [Documentation](https://docs.slangbridge.com)

## 🗺️ Roadmap

- [ ] **v1.1** - Spanish language support
- [ ] **v1.2** - Voice input/output
- [ ] **v1.3** - Browser extension
- [ ] **v1.4** - Mobile app (React Native)
- [ ] **v1.5** - API for developers
- [ ] **v2.0** - AI-powered learning

---

<div align="center">
  <p><strong>Made with ❤️ to connect generations</strong></p>
  <p>
    <a href="https://slangbridge.com">Website</a> •
    <a href="https://docs.slangbridge.com">Documentation</a> •
    <a href="https://github.com/yourusername/slangbridge/releases">Releases</a> •
    <a href="https://twitter.com/slangbridge">Twitter</a>
  </p>
</div>
# SlangBridge
