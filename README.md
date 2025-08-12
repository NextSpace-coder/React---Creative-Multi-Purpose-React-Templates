# Creative Digital Agency - React Template

A professional creative digital agency React template featuring modern design and multiple page variations.

## Project Type

Creative Multi-Purpose Business Template - suitable for digital agencies, creative studios, portfolios, and business websites.

## Key Features

- **Multi-Home Variations**: 4 different homepage designs
- **Portfolio Showcase**: Multiple portfolio layout options (standard, full-width, masonry)
- **Service Pages**: Comprehensive service presentation layouts
- **Blog System**: Grid and list blog layouts with detailed post pages
- **Team Profiles**: Professional team showcase pages
- **Pricing Tables**: Multiple pricing layout variations
- **Contact Forms**: Contact pages with form integration
- **FAQ Section**: Expandable FAQ components
- **Testimonials**: Customer testimonial sections

## Technology Stack

- **Frontend Framework**: React 16.12.0
- **Routing**: React Router Dom 5.1.2
- **Styling**: Custom CSS with Bootstrap
- **Animations**: WOW.js for scroll animations
- **Carousel**: Owl Carousel for sliders
- **Build Tool**: Create React App
- **Additional Features**: Google Maps integration, HTML parser

## Project Structure

```
├── public/
│   ├── assets/           # Static assets (CSS, JS, images)
│   │   ├── css/         # Stylesheets
│   │   ├── js/          # JavaScript libraries
│   │   ├── images/      # Image assets
│   │   └── fonts/       # Font files
│   └── index.html       # Main HTML template
├── src/
│   ├── components/      # React components
│   │   ├── global-components/  # Header, footer, navigation
│   │   ├── section-components/ # Page sections
│   │   └── blog-components/    # Blog-specific components
│   ├── integrations/    # Third-party integrations
│   │   └── supabase/   # Supabase configuration (optional)
│   └── index.js        # Main application entry
```

## Page Functionality

### Home Pages
- **Home V1** (/): Main landing page with hero section, services, portfolio highlights
- **Home V2** (/home-v2): Alternative design with different layout structure  
- **Home V3** (/home-v3): Creative variation with unique animations
- **Home V4** (/home-v4): Business-focused layout

### Core Pages
- **About** (/about): Company information and team introduction
- **Services** (/service, /service-v2): Service offerings and details
- **Service Details** (/service-details): Individual service pages
- **Portfolio** (/portfolio-standard, /portfolio-full, /portfolio-masonary): Work showcase
- **Portfolio Details** (/portfolio-details): Project case studies
- **Pricing** (/pricing): Service pricing and packages
- **Team** (/team): Team member profiles
- **FAQ** (/faq): Frequently asked questions
- **Testimonials** (/testimonial): Client testimonials
- **Blog** (/blog-grid, /blog-list): Blog listing pages
- **Blog Details** (/blog-details): Individual blog posts
- **Contact** (/contact): Contact information and forms

## Installation & Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm start
   ```
   Opens http://localhost:3000 in your browser

3. **Build for Production**
   ```bash
   NODE_OPTIONS="--openssl-legacy-provider" npm run build
   ```

## Customization

### Content Customization
- Update text content in component files under `src/components/`
- Replace images in `public/assets/images/`
- Modify styling in `public/assets/css/style.css`

### Color Schemes
- Primary colors can be customized in CSS files
- Alternative color schemes available in `color-2.css` and `color-4.css`

### Integrations
- **Supabase**: Basic configuration available in `src/integrations/supabase/`
- **Google Maps**: Integration available for contact pages
- **Contact Forms**: Form handling setup included

## Browser Support

- Chrome (latest)
- Firefox (latest)  
- Safari (latest)
- Edge (latest)

## Notes

- Uses HashRouter for routing compatibility
- Includes comprehensive animation system
- Responsive design for all device sizes
- SEO-friendly structure
- Accessibility considerations implemented

## Support

For customization and development support, refer to the component documentation and React official guides.