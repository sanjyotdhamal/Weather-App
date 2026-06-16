# 🌦️ Weather App

<div align="center">

![React](https://img.shields.io/badge/React-19.2.6-61DAFB?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite-8.0.12-646CFF?style=flat-square&logo=vite)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Get real-time weather updates for any city in the world** ⛅

A modern, fast, and beautiful weather application built with React and Vite. Get instant access to current weather conditions, humidity, wind speed, and more!

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Tech Stack](#tech-stack) • [Contributing](#contributing)

</div>

---

## ✨ Features

- 🌍 **Search Any City** - Find weather for cities worldwide
- 🌡️ **Real-Time Data** - Get accurate, up-to-date weather information from OpenWeatherMap API
- 📊 **Detailed Metrics** - View temperature, humidity, wind speed, and weather conditions
- 🎨 **Beautiful UI** - Modern, responsive design with intuitive interface
- ⚡ **Lightning Fast** - Built with Vite for instant HMR and fast builds
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- 🎯 **Weather Icons** - Dynamic weather icons based on current conditions

---

## 🛠️ Tech Stack

- **Frontend Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 8](https://vitejs.dev/)
- **Styling**: CSS3 with modern features
- **Weather API**: [OpenWeatherMap API](https://openweathermap.org/api)
- **Linting**: ESLint with React plugins

---

## 🚀 Quick Start

### Prerequisites

Make sure you have the following installed:
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/weather-app.git
   cd weather-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory with your OpenWeatherMap API key:
   ```env
   VITE_APP_IO=your_api_key_here
   ```
   
   Get your free API key from [OpenWeatherMap](https://openweathermap.org/api)

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   
   Navigate to `http://localhost:5173/` and start searching for weather! 🌤️

---

## 📖 Usage

1. **Search for a City**: Type any city name in the search box
2. **View Weather**: See real-time weather data including:
   - Current temperature
   - Weather condition with dynamic icon
   - Humidity percentage
   - Wind speed
3. **Instant Updates**: Results update as you search

---

## 🎮 Available Scripts

```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint to check code quality
npm run lint
```

---

## 📂 Project Structure

```
weather-app/
├── src/
│   ├── components/
│   │   ├── Weather.jsx          # Main weather component
│   │   └── Weather.css          # Component styles
│   ├── assets/                  # Weather icons (PNG images)
│   ├── App.jsx                  # Root App component
│   ├── index.css                # Global styles
│   └── main.jsx                 # React entry point
├── public/                      # Static files
├── index.html                   # HTML template
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint configuration
├── package.json                # Dependencies
└── README.md                   # This file
```

---

## 🌟 API Integration

This app uses the **OpenWeatherMap API** to fetch real-time weather data.

### Getting an API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Copy your API key
4. Add it to your `.env` file as `VITE_APP_IO`

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes and commit them (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style
- Use meaningful commit messages
- Test your changes before submitting
- Update documentation as needed

---

## 🐛 Issues & Support

Found a bug? Have a feature request? 

Please [open an issue](https://github.com/yourusername/weather-app/issues) with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Screenshots (if applicable)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for the weather API
- [React](https://react.dev/) for the awesome library
- [Vite](https://vitejs.dev/) for the blazing fast build tool
- All contributors and users of this project

---

<div align="center">

**Made with ❤️ by Sanjyot Dhamal**

⭐ If you found this project helpful, please consider giving it a star!

</div>

