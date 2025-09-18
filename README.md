<h1 align="center" style="position: relative;">
  <br>
    <img src="./assets/shoppy-x-ray.svg" alt="logo" width="200">
  <br>
  iStoore - Modern Shopify Theme
</h1>

A modern, performance-optimized Shopify theme built for the iStoore e-commerce platform. Built on the Shopify Skeleton foundation with custom enhancements, modularity, and modern best practices in mind.

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <a href="#"><img src="https://img.shields.io/badge/Shopify-Theme-96bf47.svg" alt="Shopify Theme"></a>
  <a href="#"><img src="https://img.shields.io/badge/Status-In%20Development-orange.svg" alt="Status"></a>
</p>

## 🎯 Project Overview

**iStoore Theme** is a custom Shopify theme designed specifically for modern e-commerce needs. Built on the latest Shopify theme architecture (2025), it provides a solid foundation for creating fast, responsive, and highly customizable online stores.

### ✨ Key Features

- 🚀 **Performance Optimized** - Critical CSS, font display swap, minimal bundle size
- 📱 **Mobile-First Design** - Responsive layouts that work on all devices
- 🎨 **Customizable** - Easy-to-use theme settings and CSS variables
- ♿ **Accessible** - Semantic HTML and ARIA compliance
- 🌍 **International Ready** - Multi-language support built-in
- 🔧 **Developer Friendly** - Modern tooling and best practices

## 🛠️ Development Status

This theme is currently in active development. Here's what's planned:

### ✅ Completed

- [x] Modern Shopify theme architecture
- [x] Performance-optimized foundation
- [x] Basic product and collection templates
- [x] Responsive header and navigation
- [x] CSS variables system
- [x] Internationalization setup

### 🚧 In Progress

- [ ] Enhanced product gallery and variants
- [ ] Advanced cart functionality
- [ ] Collection filtering and search
- [ ] Customer account pages
- [ ] Blog and content pages

### 📋 Planned

- [ ] Advanced SEO optimizations
- [ ] Marketing integrations
- [ ] Analytics setup
- [ ] Performance monitoring

## 🚀 Getting Started

### Prerequisites

Make sure you have the following tools installed:

- **[Shopify CLI](https://shopify.dev/docs/api/shopify-cli)** - Essential for theme development and deployment
- **[Node.js](https://nodejs.org/)** (v16+) - For running build tools and scripts
- **[Git](https://git-scm.com/)** - Version control

**Recommended VS Code Extensions:**

- [Shopify Liquid](https://marketplace.visualstudio.com/items?itemName=Shopify.theme-check-vscode) - Syntax highlighting and linting
- [Theme Check](https://marketplace.visualstudio.com/items?itemName=Shopify.theme-check-vscode) - Code quality and best practices

### 📥 Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/jp26198926/shopify-theme-istoore.git
   cd shopify-theme-istoore
   ```

2. **Connect to your Shopify store:**

   ```bash
   shopify theme dev
   ```

3. **Start development:**
   ```bash
   # This will start a local development server with hot reload
   shopify theme dev
   ```

### 🔧 Development Workflow

```bash
# Preview changes locally
shopify theme dev

# Push changes to a development theme
shopify theme push --unpublished

# Pull latest changes from live theme
shopify theme pull

# Deploy to live store (use with caution)
shopify theme push --live
```

## 🏗️ Theme Architecture

This theme follows Shopify's modern architecture patterns for maximum flexibility and performance:

```bash
📁 shopify-theme-istoore/
├── 📄 assets/          # Static files (CSS, JS, images, fonts)
│   ├── critical.css    # Above-the-fold styles
│   └── *.svg          # Icon assets
├── 🧩 blocks/          # Reusable UI components
│   ├── text.liquid     # Text content blocks
│   └── group.liquid    # Container blocks
├── ⚙️ config/          # Theme settings and configuration
│   ├── settings_schema.json  # Customization options
│   └── settings_data.json    # Current settings values
├── 📐 layout/          # Page layout templates
│   ├── theme.liquid    # Main site wrapper
│   └── password.liquid # Password page layout
├── 🌍 locales/         # Translation files
│   └── en.default.json # English translations
├── 📑 sections/        # Page building blocks
│   ├── header.liquid   # Site navigation
│   ├── footer.liquid   # Site footer
│   ├── product.liquid  # Product pages
│   └── *.liquid       # Other page sections
├── 🔧 snippets/        # Reusable code fragments
│   ├── css-variables.liquid  # Dynamic CSS variables
│   ├── meta-tags.liquid      # SEO meta tags
│   └── image.liquid          # Image rendering
└── 📋 templates/       # Page structure definitions
    ├── index.json      # Homepage layout
    ├── product.json    # Product page layout
    └── *.json         # Other page layouts
```

### 🎯 Key Concepts

- **JSON Templates**: Modern template system for flexible page layouts
- **Section Groups**: Organized header/footer management
- **Theme Blocks**: Modular, reusable components
- **CSS Variables**: Dynamic styling connected to theme settings
- **Performance First**: Optimized loading and minimal bundle sizes

## 🎨 Customization Guide

### Theme Settings

Access theme customization through your Shopify admin:
`Online Store > Themes > Customize`

**Available Settings:**

- 🎨 **Colors**: Background, foreground, and accent colors
- 📝 **Typography**: Primary font selection and styling
- 📐 **Layout**: Page width and margin controls
- 🔘 **Elements**: Border radius and form styling

### Custom CSS Variables

The theme uses CSS custom properties for easy customization:

```css
:root {
  --font-primary--family: /* Dynamic font family */
  --page-width: /* Max page width */
  --page-margin: /* Page margins */
  --color-background: /* Background color */
  --color-foreground: /* Text color */
  --style-border-radius-inputs: /* Input border radius */
}
```

### Adding Custom Styles

Use the `{% stylesheet %}` tag within sections for component-specific styles:

```liquid
{% stylesheet %}
.my-custom-component {
  background: var(--color-background);
  color: var(--color-foreground);
}
{% endstylesheet %}
```

## 📚 Development Guidelines

### Best Practices

1. **Performance First**

   - Use critical CSS for above-the-fold content
   - Minimize JavaScript usage
   - Optimize images and assets

2. **Accessibility**

   - Use semantic HTML elements
   - Include proper ARIA labels
   - Ensure keyboard navigation

3. **Mobile Responsive**

   - Design mobile-first
   - Test on various screen sizes
   - Use flexible layouts

4. **Code Organization**
   - Keep sections focused and modular
   - Use snippets for reusable code
   - Follow Shopify naming conventions

### Testing Checklist

- [ ] Mobile responsiveness
- [ ] Page load performance
- [ ] Accessibility compliance
- [ ] Cross-browser compatibility
- [ ] Theme settings functionality

## 🤝 Contributing

We welcome contributions to improve the iStoore theme! Whether it's bug fixes, new features, or documentation improvements, your help is appreciated.

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** and test thoroughly
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
5. **Push to the branch**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**

### Development Guidelines

- Follow Shopify's [theme development best practices](https://shopify.dev/docs/storefronts/themes/best-practices)
- Test on multiple devices and browsers
- Ensure accessibility compliance
- Document any new features or changes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.md](./LICENSE.md) file for details.

## 🔗 Useful Resources

- [Shopify Theme Development](https://shopify.dev/docs/storefronts/themes)
- [Liquid Template Language](https://shopify.dev/docs/api/liquid)
- [Theme Inspector Chrome Extension](https://chrome.google.com/webstore/detail/shopify-theme-inspector/fndnankcflemoafdeboboehphmiijkgp)
- [Shopify CLI Documentation](https://shopify.dev/docs/api/shopify-cli)

## 📞 Support

For questions or support regarding this theme:

- 📧 **Email**: [Your support email]
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/jp26198926/shopify-theme-istoore/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/jp26198926/shopify-theme-istoore/discussions)

---

<p align="center">
  Made with ❤️ for the iStoore platform<br>
  Built on Shopify's modern theme architecture
</p>
