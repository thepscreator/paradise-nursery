# Paradise Nursery 🌱

A modern React-based e-commerce application for purchasing houseplants. Paradise Nursery helps you find the perfect plants for your home with categorized browsing, shopping cart functionality, and a beautiful user interface.

## 🌿 Features

- **Plant Categories**: Browse plants by specific categories:
  - Air Purifying Plants
  - Low Maintenance Plants
  - Medicinal Plants
  - Pet Friendly Plants
- **Shopping Cart**: Add plants to cart, manage quantities, and view total cost
- **Responsive Design**: Clean, modern UI that works on all devices
- **Product Details**: View plant images, prices, and features
- **Easy Navigation**: Intuitive routing between pages

## 🚀 Live Demo

Visit the live application: [Paradise Nursery](https://pshah-lab.github.io/paradise-nursery)

## 🛠️ Tech Stack

- **Frontend**: React 19.0.0
- **Routing**: React Router DOM 7.4.0
- **Build Tool**: Vite 6.2.0
- **Styling**: CSS3
- **Deployment**: GitHub Pages

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/pshah-lab/paradise-nursery.git
cd paradise-nursery
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 🏗️ Build & Deploy

Build the project for production:
```bash
npm run build
```

Deploy to GitHub Pages:
```bash
npm run deploy
```

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── CartItem.jsx    # Individual cart item component
│   ├── Header.jsx      # Navigation header
│   └── ProductCard.jsx # Plant product card
├── pages/              # Main application pages
│   ├── CartPage.jsx    # Shopping cart page
│   ├── LandingPage.jsx # Home page
│   └── ProductPage.jsx # Product catalog page
├── data.js             # Plant data and categories
├── App.jsx             # Main application component
├── main.jsx            # Application entry point
└── style.css           # Global styles
```

## 🌱 Available Plants

The application features a curated collection of houseplants including:

- **Snake Plant** - Air purifying, low maintenance
- **Peace Lily** - Air purifying, flowering
- **Aloe Vera** - Medicinal, succulent
- **Spider Plant** - Air purifying, pet friendly
- **Pothos** - Air purifying, trailing
- **ZZ Plant** - Low maintenance, low light
- **Chinese Evergreen** - Low maintenance, low light
- **Lavender** - Medicinal, aromatic
- **Eucalyptus** - Medicinal, aromatic
- **Boston Fern** - Pet friendly, humidity loving
- **African Violet** - Pet friendly, flowering

## 🎨 Features in Detail

### Category Filtering
Browse plants by specific categories or view all plants at once. Each category highlights plants with particular benefits.

### Shopping Cart
- Add multiple quantities of the same plant
- Remove items from cart
- Update quantities with +/- buttons
- View total cost calculation
- Proceed to checkout (demo functionality)

### Responsive Design
The application is fully responsive and provides an optimal experience across desktop, tablet, and mobile devices.

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run deploy` - Deploy to GitHub Pages

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Support

If you have any questions or suggestions, please open an issue on GitHub or contact the development team.

---

**Happy Plant Shopping! 🌿✨**
