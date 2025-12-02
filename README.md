# Vue.js Calendar with i18n

> **Note:** this is definitely new

A beautiful, responsive calendar UI built with Vue.js 3 and vue-i18n for internationalization support.

## Features

- 📅 **Interactive Calendar** - Navigate through months and select dates
- 🌍 **Multi-language Support** - Supports 5 languages (English, Spanish, French, German, Japanese)
- 🎨 **Modern Design** - Beautiful gradient UI with smooth animations
- 📱 **Responsive** - Works on all screen sizes
- ⚡ **Fast** - Built with Vite for optimal performance

## Languages Supported

- English (en)
- Spanish (es)
- French (fr)
- German (de)
- Japanese (ja)

## Installation

1. Install dependencies:

```bash
npm install
```

## Running the Application

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## Building for Production

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## Project Structure

```
languages/
├── index.html              # Main HTML file
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── src/
│   ├── main.js            # Application entry point
│   ├── App.vue            # Root component with language selector
│   ├── components/
│   │   └── Calendar.vue   # Calendar component
│   └── i18n/
│       ├── index.js       # i18n configuration
│       └── locales/       # Translation files
│           ├── en.json    # English translations
│           ├── es.json    # Spanish translations
│           ├── fr.json    # French translations
│           ├── de.json    # German translations
│           └── ja.json    # Japanese translations
└── README.md
```

## Features Details

### Calendar Component

- Navigate between months using arrow buttons
- Click on any date to select it
- "Today" button to quickly return to current date
- Visual indicators for:
  - Current day (purple gradient)
  - Selected day (darker purple)
  - Days from previous/next months (gray)

### Internationalization

The calendar automatically translates:
- Month names
- Weekday abbreviations
- UI labels (Today, Select Language, etc.)

To add a new language:

1. Create a new JSON file in `src/i18n/locales/` (e.g., `it.json`)
2. Add translations following the existing structure
3. Import and add it to `src/i18n/index.js`
4. Add the language option in `src/App.vue`

## Technologies Used

- **Vue.js 3** - Progressive JavaScript framework
- **vue-i18n** - Internationalization plugin
- **Vite** - Next generation frontend tooling
- **Composition API** - Modern Vue.js API

## License

MIT

