# News App

A responsive news application built with HTML, CSS, and JavaScript that fetches real-time news articles using the NewsAPI.

## Features

- 🔍 **Search Functionality**: Search for news articles by keywords
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- 🏷️ **Category Navigation**: Browse news by categories (Cricket, India, Technology, Politics)
- 🖼️ **Rich Media**: Displays news articles with images and descriptions
- ⚡ **Real-time Data**: Fetches latest news from NewsAPI

## Technologies Used

- **HTML5**: Structure and semantic markup
- **CSS3**: Styling and responsive design
- **JavaScript (ES6+)**: Dynamic functionality and API integration
- **NewsAPI**: External API for fetching news data

## Getting Started

### Prerequisites

- A modern web browser
- Internet connection
- NewsAPI key (get one free at [newsapi.org](https://newsapi.org/))

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
   cd REPOSITORY_NAME
   ```

2. Set up your API key:
   - Create a `config.js` file in the project root
   - Add your NewsAPI key:
     ```javascript
     const API_KEY = "your_api_key_here";
     ```

3. Run the application:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Or using Node.js (if you have http-server installed)
   npx http-server -p 8000
   ```

4. Open your browser and navigate to `http://localhost:8000`

## Usage

- **Browse Categories**: Click on navigation items (Cricket, India, Technology, Politics) to view category-specific news
- **Search**: Use the search bar to find news articles about specific topics
- **Read Articles**: Click on any news card to view the full article (opens in new tab)

## Project Structure

```
news-app/
├── index.html          # Main HTML file
├── newsapp.css         # Stylesheet
├── newsapp.js          # JavaScript functionality
├── newsapplogo.jpg     # Application logo
├── config.js           # API configuration (not tracked by git)
└── README.md           # Project documentation
```

## API Reference

This application uses the [NewsAPI](https://newsapi.org/) to fetch news articles. The API provides:
- Real-time news data
- Multiple categories
- Search functionality
- Article metadata (title, description, image, source, etc.)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- [NewsAPI](https://newsapi.org/) for providing the news data
- Icons and images used in the application

## Contact

Your Name - your.email@example.com

Project Link: [https://github.com/YOUR_USERNAME/REPOSITORY_NAME](https://github.com/YOUR_USERNAME/REPOSITORY_NAME)
