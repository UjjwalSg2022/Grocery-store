# FreshMart - Online Grocery Store

A modern, responsive online grocery store website built with HTML, CSS, and JavaScript. Features a beautiful UI with cool animations and full e-commerce functionality.

## 🌟 Features

### 🎨 Design & UI
- **Modern & Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Smooth Animations** - Hover effects, transitions, and floating elements
- **Beautiful Color Scheme** - Green theme representing freshness and nature
- **Glass Morphism Effects** - Modern backdrop blur and transparency effects
- **Interactive Elements** - Animated buttons, cards, and navigation

### 🛒 E-commerce Features
- **Product Catalog** - Browse through various grocery categories
- **Shopping Cart** - Add, remove, and manage items
- **Category Filtering** - Filter products by category (fruits, vegetables, dairy, etc.)
- **Search Functionality** - Search products by name, description, or category
- **Real-time Cart Updates** - Cart persists across sessions using localStorage

### 👤 User Authentication
- **Login System** - User login with email and password
- **Signup System** - New user registration
- **Session Management** - User sessions persist across browser sessions
- **Profile Management** - Display user name when logged in

### 📱 Responsive Features
- **Mobile-First Design** - Optimized for all screen sizes
- **Hamburger Menu** - Collapsible navigation for mobile devices
- **Touch-Friendly** - Large buttons and touch targets
- **Flexible Layouts** - Grid systems that adapt to screen size

### 🎯 Interactive Elements
- **Floating Cards** - Animated hero section elements
- **Smooth Scrolling** - Navigation with smooth scroll effects
- **Modal Windows** - Login, signup, and search modals
- **Notification System** - Success and error messages
- **Loading Animations** - Page load and interaction feedback

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software required - runs entirely in the browser

### Installation
1. Download or clone the project files
2. Open `index.html` in your web browser
3. The website will load immediately with all features working

### File Structure
```
grocery-store/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🛍️ How to Use

### Browsing Products
1. **Homepage** - View featured products and categories
2. **Categories** - Click on category cards to filter products
3. **Search** - Use the search icon to find specific products
4. **Product Cards** - Hover over products to see animations

### Shopping Cart
1. **Add Items** - Click "Add to Cart" on any product
2. **View Cart** - Click the cart icon in the navigation
3. **Manage Items** - Use +/- buttons to adjust quantities
4. **Remove Items** - Click the × button to remove items
5. **Checkout** - Click "Checkout" button (demo only)

### User Account
1. **Sign Up** - Click "Login" then "Sign up" to create account
2. **Login** - Use your email and password to log in
3. **Profile** - Your name will display when logged in
4. **Logout** - Click your name to log out

## 🎨 Design Features

### Color Palette
- **Primary Green**: #2ecc71 (Fresh and natural)
- **Secondary Orange**: #f39c12 (Warm and inviting)
- **Dark Blue**: #2c3e50 (Professional and trustworthy)
- **Light Gray**: #f8f9fa (Clean and minimal)

### Typography
- **Font Family**: Poppins (Modern and readable)
- **Weights**: 300, 400, 500, 600, 700
- **Responsive**: Scales appropriately on all devices

### Animations
- **Fade In/Out** - Smooth opacity transitions
- **Slide Effects** - Cards and modals slide in/out
- **Hover Effects** - Interactive feedback on user actions
- **Floating Animation** - Hero section cards float continuously
- **Parallax Effect** - Mouse movement affects floating elements

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 Customization

### Adding Products
Edit the `products` array in `script.js`:
```javascript
const products = [
    {
        id: 13,
        name: "New Product",
        price: 9.99,
        category: "category-name",
        image: "image-url",
        description: "Product description"
    }
];
```

### Changing Colors
Modify CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2ecc71;
    --secondary-color: #f39c12;
    --dark-color: #2c3e50;
}
```

### Adding Categories
1. Add category card in HTML
2. Add category data attribute
3. Add products to that category

## 🎯 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 🚀 Performance Features

- **Optimized Images** - Using Unsplash CDN for fast loading
- **Minimal Dependencies** - Only Font Awesome for icons
- **Efficient CSS** - Optimized selectors and animations
- **Local Storage** - Fast data persistence
- **Lazy Loading** - Images load as needed

## 🔒 Security Notes

This is a frontend-only demo. In a production environment:
- Implement proper server-side authentication
- Use HTTPS for all communications
- Validate all user inputs
- Implement proper session management
- Use secure payment processing

## 🎉 Cool Effects Included

1. **Glass Morphism** - Backdrop blur effects on modals
2. **Floating Animation** - Hero section cards that float
3. **Parallax Mouse Effect** - Cards follow mouse movement
4. **Smooth Transitions** - All interactions are animated
5. **Hover Effects** - Interactive feedback on all clickable elements
6. **Loading Animations** - Page load and interaction feedback
7. **Notification System** - Toast messages for user feedback
8. **Scroll Animations** - Elements animate as they come into view

## 📞 Support

This is a demo project showcasing modern web development techniques. Feel free to modify and extend it for your own projects!

## 🎨 Credits

- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Poppins)
- **Images**: Unsplash (Free stock photos)
- **Design**: Custom modern grocery store theme

---

**Enjoy shopping at FreshMart! 🛒✨** 