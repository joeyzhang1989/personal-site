# ZCL - Personal Portfolio Site

A modern personal portfolio website built with Astro, deployed on GitHub Pages at https://joeyzhang1989.github.io/zcl/

## Features

- **Home Page**: Introduction with skills and projects overview
- **Work Section**: Professional experience and technical skills
- **Personal Section**: Non-work content including YouTube channel
- **Blog Section**: Planned article categories (Gaming, Travel, AI, Startup)
- **Responsive Design**: Mobile-friendly layout
- **GitHub Pages Ready**: Automatically deployed with GitHub Actions

## Project Structure

```
├── src/
│   ├── pages/
│   │   ├── index.astro (home page)
│   │   ├── work/index.astro (work section)
│   │   ├── personal/index.astro (personal section)
│   │   └── blog/index.astro (blog section)
│   ├── components/
│   │   ├── Header.astro
│   │   └── Footer.astro
│   └── content/
│       └── blog/ (future blog posts)
├── astro.config.mjs (Astro configuration)
├── package.json
└── tsconfig.json
```

## Getting Started

### Prerequisites

- Node.js >= 22.12.0
- npm or yarn

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/joeyzhang1989/zcl.git
   cd zcl
   ```

2. Install dependencies
   ```bash
   npm install
   ```

### Development

Run the development server:

```bash
npm run dev
```

The site will be available at `http://localhost:3000`

### Build

Build the project for production:

```bash
npm run build
```

The built files will be in the `dist/` directory.

### Preview

Preview the production build locally:

```bash
npm run preview
```

## Deployment

The site is automatically deployed to GitHub Pages whenever you push to the `main` branch. The GitHub Actions workflow handles the build and deployment process.

### Configuration

- **Base URL**: `/zcl/`
- **Site URL**: `https://joeyzhang1989.github.io`
- **Repository**: `joeyzhang1989/zcl`

## Content

### Home Page
- Personal introduction
- Skills overview (Frontend and Backend)
- Links to Work, Personal, and Blog sections

### Work Section
- Professional experience summary
- Technical skills breakdown
- Link to LinkedIn profile

### Personal Section
- YouTube channel information (@HavingFun)
- Personal interests
- Social media links

### Blog Section
- Placeholder for future articles
- Planned categories:
  - 🎮 Gaming
  - ✈️ Travel
  - 🤖 AI & Tech
  - 🚀 Startup

## Technologies Used

- **Astro 6.1.5** - Static site generator
- **TypeScript** - Type-safe development
- **CSS** - Custom styling
- **GitHub Pages** - Hosting
- **GitHub Actions** - CI/CD

## Future Enhancements

- [ ] Add blog post collection and individual post pages
- [ ] Implement Tailwind CSS for enhanced styling
- [ ] Add dark/light theme toggle
- [ ] Add search functionality
- [ ] Add RSS feed for blog
- [ ] Embed YouTube videos and content
- [ ] Add project showcase
- [ ] Add contact form

## License

MIT License - see LICENSE file for details

## Author

**Chenglong Zhang**
- [GitHub](https://github.com/joeyzhang1989)
- [LinkedIn](https://www.linkedin.com/in/chenglongzhang/)
- [YouTube](https://www.youtube.com/@HavingFun)
