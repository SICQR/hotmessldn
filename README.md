# Hot Mess London Website

A modern, responsive website for Hot Mess London - your ultimate destination for the hottest events and experiences in London.

## Features

- 🎨 Modern, responsive design
- 📱 Mobile-first approach
- ⚡ Fast loading with optimized assets
- 🚀 Automated deployment with GitHub Actions
- 🎯 SEO-friendly structure

## Development

### Prerequisites
- Node.js (version 18 or higher)
- npm

### Getting Started

1. Clone the repository:
```bash
git clone https://github.com/SICQR/hotmessldn.git
cd hotmessldn
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

The site will be available at `http://localhost:3000`

### Available Scripts

- `npm run dev` - Start development server with live reload
- `npm run build` - Build the project for production
- `npm run start` - Serve the built project locally
- `npm run deploy` - Build and prepare for deployment
- `npm run clean` - Clean the dist directory

## Deployment

### Automatic Deployment
The website is automatically deployed to GitHub Pages when changes are pushed to the `main` branch using GitHub Actions.

### Manual Deployment
1. Build the project:
```bash
npm run build
```

2. The built files will be in the `dist/` directory and are ready for deployment to any static hosting service.

## Project Structure

```
hotmessldn/
├── src/                 # Source files
│   ├── index.html      # Main HTML file
│   ├── styles.css      # Stylesheets
│   └── script.js       # JavaScript functionality
├── dist/               # Built files (generated)
├── .github/workflows/  # GitHub Actions workflows
├── package.json        # Project configuration
└── README.md          # This file
```

## Technologies Used

- HTML5
- CSS3 (with modern features like Grid and Flexbox)
- Vanilla JavaScript
- Node.js (for build tools)
- GitHub Actions (for CI/CD)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test the build process
5. Submit a pull request

## License

MIT License - feel free to use this project as a template for your own websites!
