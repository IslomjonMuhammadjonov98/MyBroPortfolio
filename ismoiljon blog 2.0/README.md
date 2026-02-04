# Muhammad Ismoil - Multilingual Portfolio Website

Professional portfolio website for Muhammad Ismoil - Sport Master, Future Politician & Diplomat

🌍 **NEW: Multilingual Support (Uzbek, English, Russian)**

## 📁 File Structure

```
portfolio/
├── index.html                 # Main HTML file (with multilingual support)
├── css/
│   └── style.css             # Main stylesheet (with language switcher styles)
├── js/
│   ├── translations.js       # Translation data for all languages
│   └── script.js             # Main JavaScript (with language switching)
├── img/                      # Images folder
│   ├── about.jpg             # About section photo
│   ├── portfolio-1.jpg       # Young Politicians League
│   ├── portfolio-2.jpg       # Bizning Loyiha
│   ├── portfolio-3.jpg       # Yoshlar Minbari
│   ├── activity-1.mp4        # Activity video 1
│   ├── activity-2.mp4        # Activity video 2
│   └── activity-3.mp4        # Activity video 3
└── pages/                    # Portfolio detail pages (optional)
    ├── yosh-siyosatchilar-ligasi.html
    ├── bizning-loyiha.html
    └── munozara-clubi.html
```

## 🌍 Multilingual Features

### Supported Languages:
- 🇺🇿 **O'zbekcha (Uzbek)** - Default language
- 🇬🇧 **English**
- 🇷🇺 **Русский (Russian)**

### How It Works:
1. **Language Switcher Widget**: Elegant dropdown in navigation bar
2. **Auto-Save**: Selected language is saved in browser's localStorage
3. **Instant Translation**: All content updates immediately without page reload
4. **Responsive Design**: Works perfectly on all devices
5. **No Backend Required**: Pure frontend solution using JavaScript

### Language Switcher Location:
Located in the navigation bar, between "Activities" and "Contact" links.

### Technical Implementation:
- **translations.js**: Contains all translations in JSON format
- **data-i18n attributes**: Mark translatable text elements
- **data-i18n-placeholder**: Mark translatable input placeholders
- **localStorage**: Saves user's language preference

## 🚀 Setup Instructions

### 1. File Organization
Make sure your files are organized exactly as shown in the structure above.

### 2. Image Requirements
Replace placeholder images with your actual photos:
- `about.jpg` - Your personal photo for About section
- `portfolio-1.jpg` - Young Politicians League project image
- `portfolio-2.jpg` - Bizning Loyiha project image
- `portfolio-3.jpg` - Yoshlar Minbari project image
- `activity-1.mp4` - Discussion video
- `activity-2.mp4` - Seminar video
- `activity-3.mp4` - Exercise video

### 3. Testing
1. Open index.html in your browser
2. Click on the language switcher (🇺🇿 UZ ▼)
3. Select different languages to see translations
4. Refresh page - language preference should be remembered

## 🎨 Features

### ✅ Core Features
- ✅ **Multilingual support (UZ, EN, RU)**
- ✅ **Language switcher dropdown widget**
- ✅ **Auto-save language preference**
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Smooth scrolling navigation
- ✅ Animated hero section
- ✅ Interactive portfolio grid
- ✅ Skill bars with animation
- ✅ Video carousel for activities
- ✅ Contact form
- ✅ Social media links
- ✅ Modal popup for portfolio details
- ✅ Scroll-to-top button
- ✅ Active navigation highlighting

### 📱 Responsive Breakpoints
- Desktop: > 992px
- Tablet: 768px - 992px
- Mobile: < 768px
- Small Mobile: < 480px

## 🔧 Customization

### Adding New Languages
To add a new language (e.g., Turkish):

1. **Edit js/translations.js**:
```javascript
const translations = {
    uz: { /* existing */ },
    en: { /* existing */ },
    ru: { /* existing */ },
    tr: {  // NEW LANGUAGE
        nav: {
            home: "Ana Sayfa",
            about: "Hakkımda",
            // ... add all translations
        }
    }
};

const languageData = {
    // ... existing
    tr: { flag: "🇹🇷", name: "Türkçe", code: "TR" }
};
```

2. **Edit index.html** (add to dropdown):
```html
<li><a href="#" data-lang="tr"><span class="flag-icon">🇹🇷</span> Türkçe</a></li>
```

### Modifying Translations
Edit `js/translations.js` and update the text in any language section.

### Changing Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
}
```

## 🎯 Key Implementation Details

### HTML Data Attributes:
```html
<!-- For text content -->
<h2 data-i18n="about.title">Men haqimda</h2>

<!-- For placeholders -->
<input placeholder="Ismingiz" data-i18n-placeholder="contact.form.name">
```

### Translation Structure:
```javascript
{
    nav: {
        home: "Bosh sahifa",
        about: "Men haqimda"
    },
    about: {
        title: "Men haqimda",
        timeline: {
            college: "2019 yilda..."
        }
    }
}
```

### Language Switching Flow:
1. User clicks language in dropdown
2. JavaScript updates `currentLang` variable
3. All `[data-i18n]` elements are updated
4. Language saved to localStorage
5. Page remembers preference on reload

## 🌐 Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Deployment

### Option 1: GitHub Pages
1. Create GitHub repository
2. Upload all files maintaining structure
3. Go to Settings → Pages
4. Select main branch
5. Your site will be live at `username.github.io/repository-name`

### Option 2: Netlify
1. Create account on Netlify
2. Drag and drop your portfolio folder
3. Site goes live instantly with custom domain support

### Option 3: Traditional Hosting
1. Upload files to your hosting via FTP/cPanel
2. Ensure file structure is maintained
3. Access via your domain

## 📞 Support
For questions or issues, contact:
- Email: MuhammadjonovIsmoil99@gmail.com
- Telegram: @mukhammadismoil01

## 🎉 What's New

### Version 2.0 - Multilingual Update
- ✨ Added full multilingual support
- 🌍 Three languages: Uzbek, English, Russian
- 🎨 Beautiful language switcher widget
- 💾 Auto-save language preference
- 📱 Mobile-responsive language selector
- ⚡ Instant translation without page reload

### Version 1.0 - Initial Release
- Portfolio website with all core features
- Responsive design
- Interactive elements
- Contact form

## 📄 License
© 2026 Muhammad Ismoil. All rights reserved.

---

**Perfect for:** Professionals, politicians, diplomats, and anyone wanting a multilingual portfolio website without backend complexity.

**Technology Stack:** Pure HTML5, CSS3, JavaScript (ES6+) - No frameworks, no dependencies!
