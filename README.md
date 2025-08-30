# Eduardbodak Animated Cards Component

A sophisticated scroll-triggered animated cards component built with vanilla JavaScript, GSAP animations, and smooth scrolling effects. This component showcases a modern web development workflow with advanced CSS animations and JavaScript interactions.

## 🎯 Overview

This application demonstrates a portfolio-style service showcase with three main sections:
- **Hero Section**: Animated cards that transform during scroll
- **Services Section**: Interactive flip cards revealing detailed content
- **Responsive Design**: Optimized layouts for both desktop and mobile devices

## ✨ Features

### Core Functionality
- **Scroll-triggered animations** using GSAP ScrollTrigger
- **Smooth scrolling** enhanced with Lenis
- **Card flip animations** with 3D transforms
- **Staggered animations** with sequential timing
- **Responsive design** with mobile-specific layouts
- **Performance optimized** animations with hardware acceleration

### Animation System
- **Hero cards**: Transform, scale, and rotate based on scroll progress
- **Service cards**: Flip animations revealing detailed content
- **Smooth transitions**: Interpolated animations with easing functions
- **Scroll-based triggers**: Animations tied to scroll position

### Design Features
- **Modern color palette**: Dark theme with accent colors
- **Typography**: DM Sans for body text, DM Mono for labels
- **Full-viewport sections**: Immersive scrolling experience
- **Fixed navigation**: Always-accessible header

## 🛠️ Technology Stack

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **Vanilla JavaScript**: ES6+ modules and modern syntax
- **GSAP (GreenSock)**: Professional animation library
- **Lenis**: Smooth scrolling library
- **Vite**: Fast build tool and development server

## 📦 Dependencies

### Production Dependencies
```json
{
  "gsap": "^3.13.0",        // Animation library
  "lenis": "^1.3.4",        // Smooth scrolling
  "vite": "^6.3.5"          // Build tool and dev server
}
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** (version 16 or higher)
- **npm** or **yarn** package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-07
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

## 🏗️ Project Structure

```
component-07/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles and animations
├── script.js           # JavaScript logic and GSAP animations
├── package.json        # Project configuration and dependencies
├── package-lock.json   # Locked dependency versions
└── README.md          # This file
```

## 📁 File Descriptions

### `index.html`
- Semantic HTML structure
- Three main sections: hero, services, and outro
- Responsive card layouts for desktop and mobile
- Navigation header with logo and menu

### `styles.css`
- CSS custom properties for consistent theming
- Responsive design with mobile-first approach
- 3D transforms and perspective for flip animations
- Smooth transitions and hover effects
- Floating animations for cards

### `script.js`
- GSAP ScrollTrigger configurations
- Lenis smooth scrolling setup
- Complex animation sequences
- Responsive behavior handling
- Performance optimizations

## 🎨 Design System

### Color Palette
```css
--dark: #000;           /* Primary dark color */
--light: #f9f4eb;       /* Primary light color */
--light2: #f0ece5;      /* Secondary light color */
--accent-1: #e5d9f6;    /* Purple accent */
--accent-2: #ffd2f3;    /* Pink accent */
--accent-3: #fcdca6;    /* Yellow accent */
```

### Typography
- **DM Sans**: Body text and headings
- **DM Mono**: Labels, numbers, and technical text
- **Font weights**: 300, 400, 500
- **Responsive sizing**: Fluid typography scales

## 🔧 Development

### Available Scripts
```bash
npm run dev    # Start development server with hot reload
```

### Development Server Features
- **Hot Module Replacement (HMR)**: Instant updates during development
- **Fast refresh**: Quick rebuilds and updates
- **Error overlay**: Clear error messages in browser
- **Source maps**: Easy debugging

### Code Organization
- **Modular CSS**: Organized with custom properties
- **ES6 Modules**: Clean import/export structure
- **Event-driven**: Scroll-based animation triggers
- **Performance-focused**: Optimized animations and rendering

## 🚀 Deployment

### Static Site Deployment

#### Option 1: Vercel (Recommended)
1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Build the project**
   ```bash
   npm run build
   ```

3. **Deploy to Vercel**
   ```bash
   vercel
   ```

#### Option 2: Netlify
1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Drag and drop the `dist` folder to Netlify
   - Or use Netlify CLI: `netlify deploy --prod`

#### Option 3: GitHub Pages
1. **Add build script to package.json**
   ```json
   {
     "scripts": {
       "build": "vite build",
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

2. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

### Traditional Server Deployment

#### Apache Server
1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload files**
   - Upload contents of `dist` folder to your server's `public_html` directory

3. **Configure .htaccess** (if needed)
   ```apache
   RewriteEngine On
   RewriteBase /
   RewriteRule ^index\.html$ - [L]
   RewriteCond %{REQUEST_FILENAME} !-f
   RewriteCond %{REQUEST_FILENAME} !-d
   RewriteRule . /index.html [L]
   ```

#### Nginx Server
1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload files**
   - Upload contents of `dist` folder to your server

3. **Configure Nginx**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       root /path/to/your/dist;
       index index.html;

       location / {
           try_files $uri $uri/ /index.html;
       }

       # Cache static assets
       location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
           expires 1y;
           add_header Cache-Control "public, immutable";
       }
   }
   ```

### Docker Deployment

#### Create Dockerfile
```dockerfile
# Build stage
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### Create nginx.conf
```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

#### Build and run Docker container
```bash
docker build -t animated-cards .
docker run -p 80:80 animated-cards
```

## 🔍 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

### Polyfills
The application uses modern JavaScript features. For older browsers, consider adding:
- **Babel polyfills** for ES6+ features
- **CSS custom properties polyfill** for older browsers

## 📱 Responsive Design

### Breakpoints
- **Desktop**: > 1000px (full animations)
- **Mobile**: ≤ 1000px (simplified animations)

### Mobile Optimizations
- **Simplified animations** for better performance
- **Touch-friendly interactions**
- **Optimized layout** for smaller screens
- **Reduced motion** for accessibility

## ♿ Accessibility

- **Keyboard navigation** support
- **Screen reader** compatibility
- **Reduced motion** support
- **High contrast** color scheme
- **Semantic HTML** structure

## 🚀 Performance Optimizations

- **Hardware acceleration** for animations
- **Efficient scroll listeners** with throttling
- **Optimized CSS** with minimal repaints
- **Lazy loading** for non-critical resources
- **Compressed assets** for faster loading

## 🐛 Troubleshooting

### Common Issues

#### Animations not working
- Check if GSAP is properly loaded
- Verify ScrollTrigger plugin is registered
- Ensure elements exist in DOM before animation

#### Smooth scrolling issues
- Verify Lenis is properly initialized
- Check for conflicting scroll libraries
- Ensure proper CSS overflow settings

#### Build errors
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version compatibility
- Verify all dependencies are installed

### Debug Mode
Enable GSAP debug mode for development:
```javascript
gsap.config({ nullTargetWarn: false });
```

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -am 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review GSAP and Lenis documentation

## 🔗 Resources

- [GSAP Documentation](https://greensock.com/docs/)
- [Lenis Documentation](https://github.com/studio-freight/lenis)
- [Vite Documentation](https://vitejs.dev/)
- [CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

---

**Built with ❤️ using modern web technologies**
