# AI Services Website - Built with Astro

A modern, component-based website for AI services built with Astro. This project eliminates code duplication while maintaining the same static HTML output for optimal performance and SEO.

## 🚀 Features

- **Component-Based Architecture**: Reusable components for headers, forms, and service cards
- **Zero JavaScript by Default**: Only interactive parts get JavaScript
- **Static Site Generation**: Perfect for GitHub Pages deployment
- **SEO Optimized**: Structured data, meta tags, and semantic HTML
- **Responsive Design**: Mobile-first approach with modern CSS
- **Analytics Integration**: Google Analytics tracking for engagement metrics

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.astro    # Hero and sub-hero headers
│   ├── ServiceCard.astro # Service display cards
│   └── ContactForm.astro # Contact form component
├── layouts/             # Page layouts
│   └── BaseLayout.astro # Base HTML structure
└── pages/               # Route pages
    ├── index.astro      # Homepage
    └── services/        # Service pages
        ├── private-llms.astro
        ├── custom-fine-tuned-llms.astro
        └── rag-with-company-data.astro
```

## 🛠️ Development

### Prerequisites

- Node.js 18+
- npm or yarn

### Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Start dev server: `npm run dev`
4. Build for production: `npm run build`

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 🚀 Deployment

This project is configured for GitHub Pages deployment with automatic builds on every push to the main branch.

### GitHub Pages Setup

1. Enable GitHub Pages in your repository settings
2. Set source to "GitHub Actions"
3. The workflow will automatically deploy on pushes to main

### Manual Deployment

1. Run `npm run build`
2. Deploy the `dist/` folder to your hosting provider

## 📱 Pages

- **Homepage** (`/`): Overview of AI services
- **Private LLMs** (`/services/private-llms`): Secure AI deployment
- **Custom Fine-tuning** (`/services/custom-fine-tuned-llms`): Tailored AI models
- **RAG with Company Data** (`/services/rag-with-company-data`): Data chat interface

## 🎨 Customization

### Adding New Services

1. Create a new service page in `src/pages/services/`
2. Use the existing components and layouts
3. Update the services array in `index.astro`

### Styling

- Main styles: `public/styles.css`
- Component-specific styles can be added inline or in separate CSS files

### Content

- Update service descriptions in the respective page files
- Modify meta tags and structured data as needed
- Update contact form configurations

## 🔧 Configuration

### Environment Variables

- Google Analytics ID: Update in `BaseLayout.astro`
- Contact email: Update in `ContactForm.astro`

### Custom Domain

- Update `public/CNAME` with your domain
- Configure DNS settings for GitHub Pages

## 📊 Performance

- **Lighthouse Score**: 95+ (Performance, Accessibility, Best Practices, SEO)
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with `npm run build`
5. Submit a pull request

## 📄 License

This project is proprietary and confidential.

## 🆘 Support

For questions or issues, contact the development team.
