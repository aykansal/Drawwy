# Drawwy - Project Summary

## 🎯 Overview

**Drawwy** is a modern, web-based pixel art editor that empowers users to create, store, and share pixel art with permanent blockchain storage. Built with cutting-edge web technologies, Drawwy combines the nostalgic charm of pixel art creation with the permanence and decentralization of blockchain technology through **Arweave**.

## 🌟 Core Purpose

Drawwy serves as a simple yet powerful platform for:
- Creating retro-style pixel art
- Permanently storing digital artwork on the blockchain
- Sharing creations via simple, permanent links
- Providing a fun, accessible creative outlet for artists of all skill levels

## 🎨 Key Features

### Drawing Capabilities
- **Multiple Grid Sizes**: Support for 8x8, 16x16, 32x32, and 48x48 pixel grids
- **Rich Color Palette**: Extensive color selection with custom color picker
- **Undo/Redo**: Full edit history navigation
- **Export Options**: Multiple export formats for your creations

### Storage & Sharing
- **Permanent Storage**: Artwork stored permanently on Arweave blockchain
- **Shareable Links**: Each creation gets a unique, permanent link
- **Gallery Display**: Browse and view community creations
- **Export History**: Track your uploaded artworks

### User Experience
- **Intuitive Interface**: Clean, modern UI powered by Ardacity UI components
- **Responsive Design**: Works seamlessly across devices
- **Real-time Preview**: Instant visual feedback while drawing
- **No Account Required**: Start creating immediately

## 🏗️ Technology Stack

### Frontend Framework
- **Next.js 15.4.5**: React-based framework with App Router
- **React 19.1.0**: UI library with latest features
- **TypeScript 5**: Type-safe development

### Blockchain Integration
- **Arweave**: Permanent, decentralized data storage
- **Ardrive Turbo SDK**: Simplified Arweave uploads
- **AR.IO SDK**: Arweave gateway integration
- **Permaweb Libraries**: AO Connect and Permaweb utilities

### UI & Styling
- **Tailwind CSS 4**: Utility-first CSS framework
- **Ardacity UI**: Custom component library
- **Radix UI**: Accessible component primitives
- **Lucide React**: Icon library
- **Motion (Framer Motion)**: Animation library

### Additional Tools
- **HTML Canvas API**: Core drawing functionality
- **Next Themes**: Dark/light mode support
- **Sonner**: Toast notifications
- **React Tweet**: Social media integration

## 📐 Architecture

### Component Structure

```
drawwy/
├── app/                      # Next.js App Router
│   ├── page.tsx             # Main application page
│   ├── layout.tsx           # Root layout with metadata
│   └── globals.css          # Global styles
├── components/
│   ├── pixel-art/           # Core drawing components
│   │   ├── pixel-art-app.tsx      # Main app container
│   │   ├── pixel-grid.tsx         # Canvas grid component
│   │   ├── pixel-toolbar.tsx      # Tool controls
│   │   ├── color-palette.tsx      # Color selection
│   │   ├── export-dialog.tsx      # Export functionality
│   │   ├── save-load-dialog.tsx   # Storage integration
│   │   └── export-history.tsx     # Upload history
│   ├── bazar/               # Gallery/marketplace components
│   ├── testimonial.tsx      # User testimonials
│   └── ui/                  # Reusable UI components
├── lib/                     # Utility functions
└── public/                  # Static assets
```

### Data Flow

1. **Creation**: User draws on HTML Canvas grid
2. **Storage**: Pixel data converted to image format
3. **Upload**: Image uploaded to Arweave via Turbo SDK
4. **Sharing**: Unique transaction ID creates permanent link
5. **Retrieval**: Anyone can access via Arweave gateway

## 🎯 Use Cases

### For Artists
- Create retro game sprites and icons
- Design pixel art avatars
- Make animated pixel art frames
- Build NFT artwork
- Experiment with digital art

### For Developers
- Generate placeholder graphics
- Create game assets
- Design UI icons
- Prototype visual elements

### For Educators
- Teach digital art fundamentals
- Demonstrate blockchain technology
- Introduce pixel art history
- Create educational materials

### For Hobbyists
- Express creativity
- Share art with friends
- Collect and curate pixel art
- Participate in art challenges

## 📊 Social Impact

Drawwy has gained significant traction in the blockchain and digital art communities:

- **Launch Success**: Over 3,500 views, 50+ likes, and 14+ reposts on X (Twitter) within the first hour
- **Active Community**: Growing user base creating and sharing artwork
- **Educational Value**: Introducing users to blockchain technology through creative expression
- **Permanent Archive**: Building a lasting collection of digital art on Arweave

## 🌐 Deployment

- **Live Site**: [drawwy_arlink.ar.io](https://drawwy_arlink.ar.io)
- **Platform**: Deployed on Arweave's Permaweb
- **Accessibility**: Available globally without geographic restrictions

## 🔒 Blockchain Benefits

### Permanence
- Artwork stored indefinitely on Arweave
- No risk of data loss or service shutdown
- Survives platform changes

### Decentralization
- No single point of failure
- Censorship-resistant
- Community-owned infrastructure

### Ownership
- Creators maintain full control
- Transparent transaction history
- Verifiable authorship via blockchain

## 🚀 Development Workflow

### Setup
```bash
pnpm install          # Install dependencies
pnpm dev             # Start development server
pnpm build           # Build for production
pnpm lint            # Run linting
```

### Key Development Features
- Hot module replacement
- TypeScript type checking
- ESLint code quality
- Tailwind CSS optimization
- Next.js optimization

## 📝 License

**MIT License** - Copyright (c) 2025 Ayush Kansal

Drawwy is open source, allowing developers to:
- Use the code freely
- Modify and customize
- Distribute and share
- Create derivative works

## 👨‍💻 Author

Created with ❤️ by **Ayush Kansal** ([@aykansal](https://x.com/aykansal))

A passionate developer exploring the intersection of creative tools and blockchain technology, making digital art creation accessible and permanent for everyone.

## 🔮 Future Potential

Drawwy represents a bridge between traditional digital art tools and Web3 technologies, demonstrating how blockchain can enhance creative applications through:
- Permanent preservation of digital culture
- Decentralized art distribution
- Community-driven creative platforms
- Accessible blockchain technology education

---

**Version**: 2.0.2  
**Updated**: January 2025  
**Status**: Active Development
