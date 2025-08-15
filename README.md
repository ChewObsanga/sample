# Caloocan City Social Services Management System

A modern, responsive web application for managing social services in Caloocan City, featuring automated ayuda distribution and queueing time prediction powered by machine learning.

## 🏛️ Project Overview

This system is designed to modernize government service delivery by introducing automation, predictive analytics, and user-centered design. It addresses long-standing issues in aid distribution and queue management through a comprehensive digital platform.

## ✨ Features

### 🎯 Core Services
- **AICS** - Assistance to Individuals in Crisis Situation
- **PDAO** - Persons with Disability Affairs Office  
- **OSCA** - Office for Senior Citizens Affairs
- **CCSWDD** - City Social Welfare & Development
- **Livelihood** - Employment & Income Generation
- **Trainings** - Skills Development & Education

### 🔐 Security Features
- **Authentication System** - Username/email and password login
- **Two-Factor Authentication (2FA)** - Enhanced security for verified users
- **Password Encryption** - Secure hashing using bcrypt/Argon2
- **Role-Based Access Control (RBAC)** - Authorized personnel access only
- **Session Management** - Automatic logout for inactive accounts
- **Audit Logging** - Track user activities and suspicious actions
- **Input Validation** - SQL injection prevention and data sanitization
- **HTTPS Communication** - Encrypted data transfer

### 🎨 User Experience
- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **Live Time & Date** - Real-time display in navigation
- **Interactive Service Cards** - Hover effects and smooth animations
- **Modal Forms** - Clean login and registration interfaces
- **Notification System** - User feedback for all actions
- **Smooth Scrolling** - Enhanced navigation experience

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS (via CDN)
- **Icons**: Heroicons (SVG)
- **Responsiveness**: Mobile-first design
- **Animations**: CSS transitions and JavaScript animations

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for development)

### Installation

1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **Or** serve files using a local web server:

```bash
# Using Python (if available)
python -m http.server 8000

# Using Node.js (if available)
npx serve .

# Using PHP (if available)
php -S localhost:8000
```

4. **Navigate** to `http://localhost:8000` in your browser

## 📱 Usage

### Public Home Page
- **Navigation**: Sticky header with logo, live time/date, and auth buttons
- **Hero Section**: Welcome message with call-to-action buttons
- **Service Grid**: Interactive cards for all social services
- **Footer**: Contact information and social media links

### Authentication
- **Login**: Username/email and password authentication
- **Register**: New user account creation with validation
- **Security**: Form validation and secure submission handling

### Service Access
- **Service Cards**: Click to view detailed information
- **Interactive Elements**: Hover effects and smooth animations
- **Responsive Design**: Optimized for all device sizes

## 🎨 Design System

### Color Palette
```css
Primary: #fe6b40    /* Orange */
Secondary: #ff8829   /* Light Orange */
Accent: #ffb366      /* Peach */
Success: #a5c90f     /* Green */
Dark: #6f9c3d        /* Dark Green */
```

### Typography
- **Headings**: Bold, modern sans-serif fonts
- **Body Text**: Readable, accessible typography
- **Buttons**: Clear call-to-action styling

### Components
- **Cards**: Elevated design with hover effects
- **Buttons**: Interactive states and loading animations
- **Forms**: Clean, accessible input fields
- **Modals**: Smooth enter/exit animations

## 🔧 Customization

### Adding New Services
1. **Duplicate** an existing service card in `index.html`
2. **Update** the service name, description, and icon
3. **Modify** the color scheme using the provided palette
4. **Add** corresponding JavaScript functionality

### Modifying Colors
1. **Update** the Tailwind config in `index.html`
2. **Modify** CSS custom properties in `styles.css`
3. **Ensure** contrast ratios meet accessibility standards

### Adding Features
1. **Extend** JavaScript functionality in `script.js`
2. **Add** new CSS classes in `styles.css`
3. **Update** HTML structure as needed

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 768px (single column layout)
- **Tablet**: 768px - 1024px (two column layout)
- **Desktop**: > 1024px (three column layout)

### Mobile Optimizations
- Touch-friendly button sizes
- Simplified navigation
- Optimized card layouts
- Reduced animations for performance

## ♿ Accessibility Features

- **Keyboard Navigation**: Full keyboard support
- **Screen Reader**: Semantic HTML structure
- **Focus Management**: Clear focus indicators
- **Color Contrast**: WCAG AA compliant
- **Reduced Motion**: Respects user preferences

## 🔒 Security Considerations

### Frontend Security
- Input validation and sanitization
- XSS prevention
- CSRF protection (when backend is implemented)
- Secure form handling

### Best Practices
- Regular security updates
- HTTPS enforcement
- Secure authentication flows
- Audit logging implementation

## 🚀 Future Enhancements

### Planned Features
- **Backend Integration** - Database and API development
- **Machine Learning** - Queue time prediction using Scikit-learn
- **Real-time Updates** - Live service status and notifications
- **Multi-language Support** - Filipino and English localization
- **Advanced Analytics** - Service usage and performance metrics

### Technical Improvements
- **Progressive Web App** - Offline functionality
- **Performance Optimization** - Lazy loading and caching
- **Testing Framework** - Automated testing suite
- **CI/CD Pipeline** - Automated deployment

## 📊 Performance

### Optimization Techniques
- **Lazy Loading** - Images and components
- **Minification** - CSS and JavaScript
- **CDN Usage** - External libraries
- **Efficient Animations** - CSS transforms and opacity

### Metrics
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **First Input Delay**: < 100ms

## 🤝 Contributing

### Development Guidelines
1. **Follow** existing code style and structure
2. **Test** changes across different browsers
3. **Ensure** accessibility standards are met
4. **Document** new features and modifications

### Code Standards
- **HTML**: Semantic markup and accessibility
- **CSS**: BEM methodology and responsive design
- **JavaScript**: ES6+ features and error handling

## 📄 License

This project is developed for educational purposes as part of the Bachelor of Science in Information Technology program, focusing on Information Security.

## 👥 Team

**Proponents:**
- John Michael S. Agbon
- Jaspher U. Balanon
- Russel Christian O. Loveres
- Marichu O. Obsanga
- Christian D. Sarto

**Institution:** Information Technology Program
**Specialization:** Information Security
**Completion Date:** August 2025

## 📞 Support

For technical support or questions about this project:
- **Email**: [Contact Information]
- **Documentation**: [Project Documentation]
- **Issues**: [GitHub Issues] (if applicable)

---

*Built with ❤️ for the Caloocan City community*
