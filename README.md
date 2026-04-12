# ZCL - Personal Portfolio Site

A modern personal portfolio website of Chenglong Zhang, a Senior Data Engineer & Software Architect. Built with Astro, deployed on GitHub Pages at https://joeyzhang1989.github.io/zcl/

## Features

- **Home Page**: Professional introduction with expertise in data architecture, cloud infrastructure, and big data systems
- **Work Section**: Comprehensive work experience (2017–Present) with detailed technical skills across 8 categories
- **Personal Section**: Non-work content including YouTube channel and personal interests
- **Blog Section**: Planned article categories (Gaming, Travel, AI, Startup)
- **Dark Mode**: Toggle between light and dark themes with persistent preference
- **Responsive Design**: Mobile-friendly layout
- **GitHub Pages Ready**: Automatically deployed with GitHub Actions

## About

**Chenglong Zhang** is a Senior Data Engineer & Software Architect based in Canada with 8+ years of experience designing and deploying large-scale data systems, cloud infrastructure, and enterprise software solutions.

### Current Role
**Senior Data Engineer at Aylo Business Solutions** (Nov 2021–Present)
- Leading GCP and Databricks cloud migration initiatives
- Architecting Kafka streaming data pipelines handling 20TB+ daily throughput
- Managing Kubernetes and Terraform infrastructure for data platform operations

### Professional Background
- **Aylo Business Solutions** (2018–Present): Senior Data Engineer leading cloud migration and infrastructure projects
- **McGill University** (2017–2018): Initial software engineering experience  
- **Experience**: 8+ years in distributed systems, data architecture, and cloud infrastructure

### Key Skills
- **Big Data & Cloud**: Databricks, Apache Spark, Google Cloud Platform (GCP), Hadoop, Apache Kafka
- **Streaming & Data Pipelines**: Kafka, Apache Flink, ETL/ELT design patterns, real-time data processing
- **Backend & Languages**: Java, Spring Framework, Python, Scala, TypeScript, REST API design
- **DevOps & Infrastructure**: Kubernetes (K8s), Docker, Terraform, CI/CD pipelines, Infrastructure as Code
- **Databases**: PostgreSQL, Google BigQuery, MongoDB, Redis, data warehousing concepts
- **Frontend & Tools**: Angular, React, Vue.js, web development frameworks
- **Monitoring & Observability**: Prometheus, Grafana, ELK Stack, distributed tracing
- **Education & Certifications**: Databricks certifications, continuous learning in data engineering

### Connect
- **GitHub**: [@joeyzhang1989](https://github.com/joeyzhang1989)
- **LinkedIn**: [Chenglong Zhang](https://linkedin.com/in/chenglongzhang)
- **YouTube**: [@HavingFun](https://youtube.com/@havingfun) (PS5 gaming walkthroughs)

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

## Dark Mode

The site includes a **dark mode toggle** in the header that allows users to switch between light and dark themes. Your theme preference is automatically saved to browser local storage and will persist across sessions.

- **Toggle Button**: Located in the header with moon/sun emoji icons
- **CSS Variables**: Dynamic color scheme definitions for both themes
- **Persistent Storage**: Theme preference saved using localStorage API
- **Smooth Transitions**: 300ms transitions when switching themes

## Future Enhancements

- [ ] Add blog post collection with MDX support for individual post pages
- [ ] Implement Tailwind CSS for enhanced UI components
- [ ] Add search functionality for blog posts
- [ ] Embed YouTube videos in personal section
- [ ] Create project case studies with technical breakdowns
- [ ] Add RSS feed for blog subscriptions
- [ ] Implement project showcase gallery
- [ ] Add contact form with email integration

## License

MIT License - see LICENSE file for details

## Author

**Chenglong Zhang**
- [GitHub](https://github.com/joeyzhang1989)
- [LinkedIn](https://www.linkedin.com/in/chenglongzhang/)
- [YouTube](https://www.youtube.com/@HavingFun)
